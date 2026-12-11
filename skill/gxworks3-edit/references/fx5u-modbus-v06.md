# FX5U Modbus 台架 V0.6 文件升级

适用 `gx3-file-direct-preview-20261112-39`、GX Works3 1.128J、FX5U 和已登记 `native128/6bfa4931ccdd0505` AOI 副本。命令核对已验旧正文、83 个原成员、现有 stComm 单一实例及其关系、Z1 保持量、32 项局部声明、原生 FB_TON 关系、MAIN 位置、CPU 指纹和 5 份候选文件。一次事务追加 18 成员和两个 Z2 保持量并替换现有 ST 正文。输入 TSV 用于绑定版本，设备映射由现场人员另行设置。

以下 PowerShell 用于业务侧已获授权的现有登记工程。先保存关闭，解压校验便携包并读取同包 `VALIDATION.json`。传入 GX 本机原生控制器 DLL 和同包 CLI 的绝对路径。

```powershell
$gx3 = Read-Host '与本 Skill 同包的 gx3.exe 绝对路径'
$controller = Read-Host '本机 GX Works3 原生控制器 DLL 绝对路径'
$work = Read-Host '工作区绝对路径'
$project = Read-Host '已登记测试工程副本绝对路径'
$candidate = Read-Host '已审查候选目录的绝对路径'
$base = @('--workspace',$work,'--project',$project,'--gx-controller',$controller)

function Invoke-Gx([string[]]$arguments) {
    $raw = & $gx3 @arguments --json
    $exit = $LASTEXITCODE
    $result = $raw | ConvertFrom-Json
    if ($exit -ne 0 -or -not $result.success) { throw ($raw -join [Environment]::NewLine) }
    $result.data
}

$status = Invoke-Gx (@('file','registered','status') + $base)
if (-not $status.registrationSha256) { throw '现有登记缺失。' }
$registered = $base + @('--expected-registration-sha256',$status.registrationSha256)

function Read-V06 {
    $catalog = Invoke-Gx (@('file','registered','catalog','list') + $registered)
    if ($catalog.nativeIdentity -ne 'native128/6bfa4931ccdd0505') { throw '工程谱系不符。' }
    $tables = @{}
    $bodies = @{}
    foreach ($name in @('ST_AOI_COMM','Global','PRG_AoiModbus','PRG_AOI')) {
        $owner = @($catalog.labelOwners | Where-Object name -ceq $name)
        if ($owner.Count -ne 1) { throw "无法唯一绑定对象 $name" }
        $id = @('--kind',$owner[0].kind,'--name',$name,'--object-id',$owner[0].objectId)
        $table = Invoke-Gx (@('file','registered','catalog','labels') + $registered + $id)
        if ($table.projectSha256 -ne $catalog.projectSha256) { throw '回读期间工程已变化。' }
        $tables[$name] = $table
        if ($owner[0].kind -eq 'PRG') {
            $st = Invoke-Gx (@('file','registered','st','read') + $registered + $id)
            if ($st.projectSha256 -ne $catalog.projectSha256) { throw '回读期间工程已变化。' }
            $bodies[$name] = $st
        }
    }
    [pscustomobject]@{catalog=$catalog; tables=$tables; bodies=$bodies}
}

$before = Read-V06
$write = Invoke-Gx (@('file','registered','fx5u','upgrade-modbus-v06',
    '--candidate-dir',$candidate,'--structure-id',$before.tables['ST_AOI_COMM'].owner.objectId,
    '--global-id',$before.tables['Global'].owner.objectId,
    '--program-id',$before.tables['PRG_AoiModbus'].owner.objectId,
    '--expected-project-sha256',$before.catalog.projectSha256,'--project-closed','true') + $registered)
$immediate = Read-V06
if ($immediate.catalog.projectSha256 -ne $write.projectSha256) { throw '写入指纹与立即回读不符。' }
```

在 GX 对同一工程执行「全部转换（重新分配）」，记录错误与警告，通过后保存关闭，再执行 `$saved = Read-V06`。保留三阶段工程 SHA、写入返回的备份和日志。对照候选及基线核对以下内容。

- 101 项结构体成员的顺序、类型和列 16 注释，原 stComm 全局实例及引用保持一致。
- 新增 `diAoiCommSavedZ2Um : DINT`、`bAoiCommSavedZ2Valid : BOOL`，原生类码 3，均为 `VAR_GLOBAL_RETAIN`。既有 Z1 保持量及手工绑定保持一致。GX 自动地址单独记录。
- 完整 V0.6 正文与候选一致，局部 32 项、5 个 `[0..7]` 数组、两个 FB_TON 关系和 MAIN 顺序保持一致。核对非目标正文和 CPU／Modbus 参数。

名称冲突、未知旧版本、候选修改、指纹或布局不符时，停止并核对磁盘 SHA、实际对象和事务日志。现场映射、在线操作、Modbus Poll 和掉电保持属于独立验收。

## 关闭态预检

build132 增加 `file registered fx5u upgrade-modbus-v06-preflight`。在同一登记副本关闭时，传入与升级命令相同的候选目录、三个对象 ID、工程 SHA 和登记 SHA。正常返回 `preflight_ok`、拟议的 101 个结构成员、两项新增保持量、32 个局部声明、候选 ST 与 MAIN 顺序。工程 SHA 保持一致，预检没有发布事务。

编辑器可使用该预检确认起点。打开工程后通过 `daily structure update` 提交单结构 IEC XML，经原生 XML 核对完整成员与简中注释。新增保持量使用 `daily label add --scope global`，候选类为 `VAR_GLOBAL_RETAIN`，再通过 `daily label update` 写入简中注释。每个编辑器阶段独立提交和回读。当前长 ST 的免剪贴板整段写入仍待验收。

## 编辑器标签阶段后的 PRG 替换预检

在结构和 Global 保持量阶段保存并关闭后，重新读取工程 SHA。使用 `file registered fx5u upgrade-modbus-v06-editor-preflight`，其余参数与 V0.6 升级相同。该命令核对完整标签阶段和旧正文，返回 `editor_preflight_ok`、`programXml`、`programXmlSha256`、旧正文 SHA 和 MAIN 顺序。

将 `programXml` 按 UTF-8 无 BOM 原样保存可复现随结果返回的文件 SHA。候选用于后续同名 ST 程序原生替换取证。当前已验证候选生成，GX 提交、保存重开与执行位置保留仍待验收。
