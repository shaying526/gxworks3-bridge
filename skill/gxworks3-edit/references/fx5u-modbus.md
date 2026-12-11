# FX5U AOI Modbus 台架程序文件导入

适用 build37、GX Works3 1.128J、FX5U、`native128/6bfa4931ccdd0505`。命令支持已审查的 V0.2 候选文件集合及已证 CPU 参数指纹。它一次提交结构、全局声明和扫描程序，返回新工程 SHA、备份、日志及对象身份。GX 转换由调用端另行执行。

以下 PowerShell 直接使用业务侧已经登记的 AOI 工程副本。先保存关闭工程，并确认本次已获业务写入授权。传入本机现有控制器 DLL 和同包 CLI 的绝对路径。

```powershell
$gx3 = Read-Host '与本 Skill 同包的 gx3.exe 绝对路径'
$controller = Read-Host '本机 GX Works3 原生控制器 DLL 绝对路径'
$work = Read-Host '工作区绝对路径'
$project = Read-Host '已登记测试工程副本绝对路径'
$candidate = Read-Host '已审查候选目录的绝对路径'
$base = @('--workspace',$work,'--project',$project,'--gx-controller',$controller)

function GX([string[]]$arguments) {
    $raw = & $gx3 @arguments --json
    $exitCode = $LASTEXITCODE
    $value = $raw | ConvertFrom-Json
    if ($exitCode -ne 0 -or -not $value.success) { throw ($raw -join [Environment]::NewLine) }
    $value.data
}

$status = GX (@('file','registered','status') + $base)
if (-not $status.registrationSha256) { throw '未取得现有登记 SHA，停止。' }
$registered = $base + @('--expected-registration-sha256',$status.registrationSha256)
$before = GX (@('file','registered','catalog','list') + $registered)
$aoi = @($before.objects | Where-Object { $_.kind -eq 'PRG' -and $_.name -ceq 'PRG_AOI' })
if ($aoi.Count -ne 1 -or $before.nativeIdentity -ne 'native128/6bfa4931ccdd0505' -or
    $aoi[0].execution.category -ne 'ScanProgram' -or $aoi[0].execution.targetName -ne 'MAIN') {
    throw '工程谱系或 MAIN 目标未确认。'
}
$mainId = $aoi[0].execution.targetId
$aoiId = @('--kind','PRG','--name','PRG_AOI','--object-id',$aoi[0].objectId)
$oldSt = GX (@('file','registered','st','read') + $registered + $aoiId)
$oldLabels = GX (@('file','registered','catalog','labels') + $registered + $aoiId)
$oldChinese = @($oldLabels.declaration.rows | Where-Object {
    $_.cells | Where-Object { $_.columnId -eq '16' -and $_.text }
})
if ($oldSt.projectSha256 -ne $before.projectSha256 -or $oldLabels.projectSha256 -ne $before.projectSha256 -or
    $oldLabels.declaration.rows.Count -ne 42 -or $oldChinese.Count -ne 42) {
    throw 'PRG_AOI 的保存指纹、声明或简体中文注释与验收基线不符。'
}

$written = GX (@('file','registered','fx5u','import-modbus','--candidate-dir',$candidate,
    '--execution-target-id',$mainId,'--expected-project-sha256',$before.projectSha256,
    '--project-closed','true') + $registered)
$written | ConvertTo-Json -Depth 15
```

写入后立即运行下方回读。用目录结果中的身份定位新结构、原 Global 表、两只 PRG。逐项比较候选的结构、全局、本地声明和完整正文，并保留原生数组上下界及列 16 的注释证据。

```powershell
function Read-ModbusImport {
    $catalog = GX (@('file','registered','catalog','list') + $registered)
    $tables = [ordered]@{}
    $bodies = [ordered]@{}
    foreach ($name in @('ST_AOI_COMM','Global','PRG_AoiModbus','PRG_AOI')) {
        $owner = @($catalog.labelOwners | Where-Object name -ceq $name)
        if ($owner.Count -ne 1) { throw "对象缺失或不唯一：$name" }
        $id = @('--kind',$owner[0].kind,'--name',$name,'--object-id',$owner[0].objectId)
        $table = GX (@('file','registered','catalog','labels') + $registered + $id)
        if ($table.projectSha256 -ne $catalog.projectSha256) { throw '回读期间工程变化。' }
        $tables[$name] = $table
        if ($owner[0].kind -eq 'PRG') {
            $st = GX (@('file','registered','st','read') + $registered + $id)
            if ($st.projectSha256 -ne $catalog.projectSha256) { throw '回读期间工程变化。' }
            $bodies[$name] = $st
        }
    }
    [pscustomobject]@{catalog=$catalog;tables=$tables;bodies=$bodies}
}
$immediate = Read-ModbusImport
if ($immediate.catalog.projectSha256 -ne $written.projectSha256) { throw '写入指纹与立即回读不符。' }
```

在 GX 打开准确工程，执行「全部转换（重新分配）」并记录错误和警告。转换成功后保存关闭，再运行 `$saved = Read-ModbusImport`。用 `$saved.catalog.projectSha256` 记录保存后的工程 SHA，并逐项确认：

- `ST_AOI_COMM` 的 83 项成员名称、类型、顺序、中文注释均与 JSON、TSV 和 XML 一致。结构候选的 `group` 是台架分组，保留在候选和映射表中。
- `Global` 有普通 `stComm : ST_AOI_COMM`，两项保持声明的 `declarationClass` 为 `VAR_GLOBAL_RETAIN`，原生类码为 3。
- `PRG_AoiModbus` 完整 ST 与候选相同，局部声明和中文注释共 32 项，五个数组各有一个维度、下界 0、长度 8。两处 `FB_TON` 实例指向工程原有定义。
- MAIN 顺序为 `ProgPou → PRG_AOI → PRG_AoiModbus`。对照 `$oldSt`、`$oldLabels` 核对原 PRG_AOI 正文及 42 项声明、42 条中文注释。

同名对象或标签、不同候选、不同 CPU 参数、打开中的工程或指纹冲突会拒绝导入。结果不明时先核对项目 SHA、登记日志和实际对象。导入没有 M/D、X/Y 或 Modbus 映射步骤，GX 自动分配的 GV/LV 地址不等同于台架手工映射。

## 关闭态预检和编辑器候选

使用 `file registered fx5u import-modbus-preflight` 和文件导入相同的参数。预检返回工程与登记 SHA、`bodySha256`、拟议声明、MAIN 前后顺序及 `editorInputs`。工程保持相同 SHA。预检里的新对象身份来自暂存，后续以实际打开或保存的工程重新核对。

`editorInputs.structureXml` 是带原生简中注释的完整单结构 XML。`editorInputs.programXml` 是带 32 条局部声明、简中注释和完整正文的单程序 XML。局部声明和注释也可分别从 `localDeclarations` 和 `localComments` 写成 UTF-8 JSON，作为 `daily st create` 输入。Global 项目使用 `globals` 的名称、类型、声明类与简中注释。build140 已验证同版 CLI 分阶段新建。先用 `daily structure create` 导入结构，再用 `daily label add` 依次添加普通 stComm 和两个保持量。逐项 `daily label update` 写入 `Chinese Simplified/简体中文`。在恢复条件明确时暂时关闭 ST 粘贴格式化，运行 `daily st create --kind PRG --name PRG_AoiModbus --execution-target MAIN --execution-order 3 --definition-file <JSON> --comments-file <JSON> --code-file <ST> --clipboard-policy preserve`。完整回读后恢复原设置，再离线转换、保存和重开。

## V0.6 编辑器精确正文验收

build139 在已登记的独立 GX 工程验证了标签阶段后保留同一 PRG 并精确更新正文。先运行关闭态 `upgrade-modbus-v06-editor-preflight`。打开副本后使用明确 PID，依次调用 `editor validation-step --action tools-menu`、`editor-options`、`editor-st-options` 并记录选项现值。若启用「粘贴时自动执行格式化」，在同一 ST 选项对话框使用 `disable-st-paste-format`。随后用 `daily st write --kind PRG --name PRG_AoiModbus --execution-target MAIN --code-file <UTF-8 ST> --st-format-policy exact --clipboard-policy preserve` 更新并核对完整 SHA。按原值重新进入选项恢复设置，再做重新分配、保存关闭、重开及磁盘回读。首次返回结果不明时先核对真实正文和窗口，避免重复提交。
