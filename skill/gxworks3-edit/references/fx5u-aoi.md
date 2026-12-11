# FX5U 两轴谱系的文件直改

适用 build36 和 build37，GX Works3 1.128J，工程身份 `native128/6bfa4931ccdd0505`。按同包 `VALIDATION.json` 核对各阶段。文件模式目标使用有登记的已保存关闭副本。源工程作为只读来源。独立 Modbus 台架见 [build37 导入顺序](fx5u-modbus.md)。

## 准备参数

以下使用 PowerShell。输入目录和文件均由调用端准备，定义和完整 ST 正文采用 UTF-8。工作区内应预先建立空的 `projects/file-direct/` 目录。

```powershell
$gx3 = Read-Host '同包 gx3.exe 的绝对路径'
$workspace = Read-Host '业务工作区绝对路径'
$source = Read-Host '关闭且保留不变的两轴来源快照'
$cylinder = Read-Host '关闭的气缸来源 pcb_V1.00.gx3'
$controller = Read-Host '本机 GX Works3 原生控制器 DLL 绝对路径'
$project = Join-Path $workspace 'projects/file-direct/Trial.gx3'
$definition = Read-Host '工作区内完整声明 JSON 绝对路径'
$code = Read-Host '工作区内完整 ST 正文绝对路径'
$program = 'PRG_AOI'

function Invoke-Bridge([string[]]$arguments) {
    $out = & $gx3 @arguments --json
    $exit = $LASTEXITCODE
    $result = $out | ConvertFrom-Json
    if ($exit -ne 0 -or -not $result.success) { throw ($out -join [Environment]::NewLine) }
    $result.data
}
function Get-BridgeHash([string]$file) {
    (Get-FileHash -LiteralPath $file -Algorithm SHA256).Hash.ToLowerInvariant()
}
$target = @('--workspace',$workspace,'--project',$project,'--gx-controller',$controller)
$originHash = Get-BridgeHash $source

Invoke-Bridge (@('daily','project','copy','--workspace',$workspace,'--source',$source,'--out',$project))
$inspection = Invoke-Bridge (@('file','project','inspect') + $target)
if (-not $inspection.compatibility.recognized) { throw '当前工程没有通过兼容预检。' }
Invoke-Bridge (@('file','project','register','--source-project',$source,'--expected-source-sha256',$originHash,
    '--expected-project-sha256',$inspection.projectSha256,'--project-closed','true') + $target)
$status = Invoke-Bridge (@('file','registered','status') + $target)
$registered = $target + @('--expected-registration-sha256',$status.registrationSha256)
$catalog = Invoke-Bridge (@('file','registered','catalog','list') + $registered)
$scan = @($catalog.objects | Where-Object { $_.kind -eq 'PRG' -and $_.name -eq 'ProgPou' -and $_.execution.category -eq 'ScanProgram' })
if ($scan.Count -ne 1 -or $catalog.nativeIdentity -ne 'native128/6bfa4931ccdd0505') { throw 'FX5U 扫描目标未确认。' }
$executionTarget = $scan[0].execution.targetId

function Get-BridgeWrite([string]$sha) {
    $registered + @('--expected-project-sha256',$sha,'--project-closed','true')
}
$import = Invoke-Bridge (@('file','registered','fx5u','import-cylinder','--source-project',$cylinder,
    '--expected-source-sha256',(Get-BridgeHash $cylinder)) + (Get-BridgeWrite $catalog.projectSha256))

$created = Invoke-Bridge (@('file','registered','fx5u','prg','add','--name',$program,'--execution-target-id',$executionTarget,
    '--definition-file',$definition,'--code-file',$code) + (Get-BridgeWrite $import.projectSha256))
$identity = @('--kind','PRG','--name',$program,'--object-id',$created.target.objectId)
Invoke-Bridge (@('file','registered','st','read') + $identity + $registered)
Invoke-Bridge (@('file','registered','catalog','labels') + $identity + $registered)
Invoke-Bridge (@('file','registered','catalog','list') + $registered)
```

## 气缸迁入

build135 起，在调用 `import-cylinder` 前可用相同身份参数执行只读预检。

```powershell
$review = Invoke-Bridge (@('file','registered','fx5u','import-cylinder-preflight',
    '--source-project',$cylinder,'--expected-source-sha256',(Get-BridgeHash $cylinder)) +
    (Get-BridgeWrite $catalog.projectSha256))
if ($review.result -ne 'preflight_ok' -or $review.projectChanged) { throw '气缸依赖预检未通过。' }
$review.dependencyOrder
```

用编辑器保留 `FB_TON` 宏型时，将 build217 的预检输出 `editorInputs.structureXml`、`editorInputs.timerMacroFbXml` 和 `editorInputs.cylinderFbXml` 各自保存为独立副本工作区内的 XML。打开该副本后，顺序执行 `daily structure create --name ST_CC --definition <结构XML>`、`daily fb create --name FB_TON --definition <宏型计时器XML>`、`daily fb create --name FB_CC --fb-file FBFILE_AXIS --gx-controller <DLL> --definition <气缸XML>`。照常传入准确工程、工作区和 GX PID。计时器候选声明 `FBFILE_CYL_TIMER`，出现同名时退出。GX 实际解析 `TIMER_1_FB_M`。保存关闭后用 `catalog fb` 核对 `executionProfile` 中计时器及父文件的宏标志均为 1。

文件模式从 build218 起，可在上述预检及提交同时加 `--preserve-timer-macro true`。预检应返回 `timerParentName=FBFILE_CYL_TIMER`，且 `timerExecution` 的两个宏标志为 1。该选项限已核验的初始 CPU 与 GX 程序设置，提交一并登记两份参数。用准确工程和登记 SHA 提交，核对备份和日志。GX 重新分配、保存关闭后再次用 `catalog fb` 核对。旧 `timerFbXml` 或省略宏型选项的文件入口沿用 `FBFILE_AXIS`，保存后得到子程序型。

导入格式为本机已有的 GX Works3 原生 `.gx3` 来源，SHA-256 须为 `e892f97a37dde5e31de18bcf9a21a12f22b8e48b08b656e8ee62b422e7347c51`。命令一次提交 `TIMER_1_FB_M → ST_CC → FB_TON → FB_CC` 的选定依赖闭包。开启宏型选项时，仅 `FB_CC` 追加到已有 `FBFILE_AXIS`，`FB_TON` 使用新宏型文件。原有 `FB_AxisBasic` 保留。导入拒绝同名对象、ID 碰撞和不同来源。原生工程和厂商组件由本机提供。

导入返回每个对象的完整声明。另用 `catalog list` 读取身份，以 `catalog labels --kind STRUCT|FB|GLOBAL|PRG --name <名称> --object-id <ID>` 回读原生声明、数组、关系和分配记录。用 `st read --kind FB --name <FB名称> --object-id <ID>` 回读两只 FB 正文。校对 `ST_CC` 19 个成员含 `STRING[40]`、`FB_CC` 的 `VAR_IN_OUT stCC` 与六个 `FB_TON`、`FB_TON` 的原生 1 ms 计时依赖。

## PRG 声明与正文

build664 的 `file registered fx5u prg add` 与 `daily st create` 的有序声明文件可使用同一常量格式，例如 `[{"name":"bReady","dataType":"BOOL"},{"name":"cDelay","dataType":"TIME","declarationClass":"VAR_CONSTANT","value":"T#250ms"}]`。常量支持 BOOL、WORD、DWORD、INT、DINT、REAL、TIME、STRING[n] 和 WSTRING[n]。普通 VAR 可省略类别。沿用正文、简中注释和一基执行位置参数，验收范围为现有 MAIN。关闭档通过 `file registered catalog labels` 与 `file registered st read` 回读。

定义文件为有序本地 `VAR` 声明，例如下方 JSON。正文单独提供完整 ST 文本。设备编号和业务互锁由应用侧决定。

```json
[
  {"name":"bDebug","dataType":"BOOL"},
  {"name":"iStep","dataType":"INT"},
  {"name":"diDelayMs","dataType":"DINT"},
  {"name":"stCylinderA","dataType":"ST_CC"},
  {"name":"stCylinderB","dataType":"ST_CC"},
  {"name":"fbCylinderA","dataType":"FB_CC"},
  {"name":"fbCylinderB","dataType":"FB_CC"},
  {"name":"fbDelay","dataType":"FB_TON"}
]
```

- `fx5u prg add` 按目录返回的程序文件 ID 追加到 MAIN 扫描文件或已验证的现有初始文件。回读 `execution` 中的文件 ID、顺序、间隔和相位。保留已有 PRG 相对顺序。
- `file registered fx5u prg declarations --name <名称> --object-id <ID> --definition-file <完整JSON>` 维护本命令创建的程序声明。完整名称和类型前缀一致时，可保留原生记录并追加 BOOL。替换分支仍受 32 项及已验自动分配布局约束。
- `file registered fx5u prg order --name <名称> --object-id <ID> --execution-target-id <MAIN文件ID> --execution-order <位置>` 在同一个已验证 MAIN 中移动由本命令创建的 PRG。其他程序保持相对顺序。位置从 1 开始。
- `file registered st write --kind PRG --name <名称> --object-id <ID> --code-file <完整ST>` 写完整正文。每次写前重新绑定登记和最新工程 SHA，串行执行后分别读取正文、声明和顺序。
- 写完并完整回读后，在 GX Works3 打开准确副本，全部转换，记录错误和警告，保存关闭后重新读文件。仿真、下载和设备操作不属于此流程。

## 局部标签批量维护

先用 `catalog labels` 获取准确 PRG 身份和 32 项原始顺序。声明 JSON 保留全部原有名称和类型，后面追加所需 BOOL，追加路径最多 64 项。可选 `--comments-file` 为 UTF-8 JSON 对象，键是声明的准确名称，值为最多 32 个 UTF-16 单元的单行注释。已有非空中文注释保留。随声明一次写回，响应列出保留行、新增行和已写注释。以下沿用前文 PowerShell 参数。

```powershell
$comments = Read-Host '工作区内中文注释 JSON 绝对路径'
$objectId = Read-Host 'catalog list 返回的 PRG 对象 ID'
$label = Read-Host '需单独回读的标签名'
$identity = @('--kind','PRG','--name',$program,'--object-id',$objectId)
$before = Invoke-Bridge (@('file','registered','catalog','labels') + $identity + $registered)
$change = Invoke-Bridge (@('file','registered','fx5u','prg','declarations','--name',$program,
    '--object-id',$objectId,'--definition-file',$definition,'--comments-file',$comments) +
    (Get-BridgeWrite $before.projectSha256))
Invoke-Bridge (@('file','registered','catalog','labels') + $identity + $registered)
Invoke-Bridge (@('file','registered','comment','read','--language','zh-CN','--member',$label) + $identity + $registered)
```

`catalog labels` 的原生单元 `columnId=16` 为简体中文注释。保留已知非空内容。GX 全部转换、保存关闭后重复上面的两条读取命令，逐项对比类型、顺序和注释。

编辑器模式需要目标副本已在准确 GX 进程中打开，并占用前台。先原生导出，从 `data.files.csvPath` 取得 CSV，从 `data.table.sha256` 取得基线 SHA。保留原生编码、项目标题及完整表头，按原顺序保留所有现有行和字段，只补空白 `Chinese Simplified/简体中文`，并在末尾追加 `VAR` BOOL。候选 CSV 放在工作区的 `experiments/daily-cli/` 下。

```powershell
$gxProcessId = Read-Host '打开准确副本的 GX Works3 进程 PID'
$editor = @('--workspace',$workspace,'--project',$project,'--pid',$gxProcessId,'--scope','local',
    '--owner',$program,'--clipboard-policy','preserve')
$review = Invoke-Bridge (@('daily','label','list') + $editor)
# 从 $review.files.csvPath 生成并审查完整的 $candidateCsv。
$candidateCsv = Read-Host '工作区 experiments/daily-cli 下候选 CSV 的绝对路径'
Invoke-Bridge (@('daily','label','import','--definition',$candidateCsv,
    '--expected-table-sha256',$review.table.sha256) + $editor)
```

导入会先重新导出并核对基线，再提交原生文件并回读完整表。若返回 partial 或回读不符，保留现场并核对，避免重复导入。

## 新建程序同时提交注释与位置

`file registered fx5u prg add` 可附带 `--comments-file <名称到简中注释的 JSON>` 和 `--execution-order <从 1 开始的位置>`，与正文、声明和 `--execution-target-id` 一起提交。省略位置时追加到末尾。使用 `catalog list` 回读 MAIN 顺序，再用 `catalog labels` 和 `st read` 按新对象 ID 回读。

build151 的新建声明可混合普通 VAR 标量、已存在且名称唯一的用户结构及普通 ST FB，以及一维 INT 数组。类型名按工程目录精确匹配，文件模式在同一事务生成对应原生实例关系。数组格式为 `ARRAY [下界..上界] OF INT`，界限为 0–32767，长度最多 1024。实测包含两个同型结构实例、两个同型 FB 实例以及 `[1..3]` 和 `[5..5]` 两个 INT 数组。两轮均经 GX 重新分配、保存重开及完整回读。既有程序的混合声明更新继续使用相应的编辑入口。

build153 已扩展新建入口的数组元素为 BOOL、WORD、DWORD、INT、DINT、REAL，允许一至三维。用逗号指定各维，例如 `ARRAY [0..1,2..3,5..6] OF REAL`。界限为 0–32767，同一数组的各维长度乘积最多 1024。按原生每一维和元素码回读，既有局部表维护继续使用对应入口。

build155 的文件模式 MAIN 新建还可使用已有用户结构作为一至三维数组的元素，例如 `ARRAY [0..1,3..4] OF BridgeMultiArrayShape`。类型按当前工程目录准确匹配。含内部数组的结构作为元素已实测，建议用 `catalog labels` 回读每一维及元素标签关系。build156 已验 `file registered fx5u local patch` 对已有 MAIN 结构元素数组按轴改界。候选的 `expectedType` 使用工程目录中的准确结构名。按现有数组变长候选格式指定一基 `dimension` 和新 `lowerBound`、`upperBound`，在 `local patch-preflight` 核对其他维及原生元素关联。如涉及 ST 下标变更，使用 `--code-file` 将正文一并提交。已验二维第二维扩界和三维第三维缩界。

GX 1.128J／FX5U 的普通 INT 局部变量实测三维通过。四维原生 CSV 可导入和保存，但 GX 带引用及仅声明时均报 0x11021008。该布局在文件模式写前拒绝。按 GX 重新分配与保存重开的结果判定可用。

build157 已验同一 `local patch` 在已有 MAIN 局部表追加和删除结构元素数组。追加候选使用 `dataType: "ARRAY [2..3,4..5] OF BridgeMultiArrayShape"`、准确标签名和可选 `commentZhCn`。删除候选使用 `operation: "delete"`、准确标签名和底层结构名 `expectedType`。先以 `local patch-preflight` 提交相同候选与 `--code-file` 预检，再用 `local patch` 一次写入。有待删名称仍出现在目标 ST 时，文件模式拒绝提交。编辑器使用 `daily label patch` 和 `daily st write` 分步维护，保存后按标签名回读，GX 原生删行会重编号。

build158 在已有 MAIN 局部结构元素数组上验收 `local patch` 换型。用 `operation: "update"`、准确标签名、`expectedType: "BridgeDepAlias"` 和 `dataType: "BridgeMultiArrayShape"` 指定原结构及目标结构，沿用全部维界限。先传入准确的登记、工程和对象身份进行 `local patch-preflight`，如需修改索引后的成员访问，带 `--code-file` 一并预检和提交。保存重开后完整比对类型关联、维记录和 ST。编辑器用原生标签类型更新及 ST 写入，按标签名回读，GX 可能重新编号。

build160 的 `file registered catalog list` 在 `data.programFiles` 返回实际程序文件、ID、原生执行类别和有序程序块。程序项含对象 ID、原生语言码、执行顺序、周期和相位。已验 `ScanProgram` 的 `MAIN` 与 `InitialProgram` 的 `MAIN1`。对已存在的初始 ST，可以用 `data.objects` 内同名对象的 `objectId` 及 `execution.targetId` 核对身份，继续走 `file registered st read/write`。build161 已验在同一现有初始文件新建 ST 程序、调整执行序号及更新已存在程序的局部声明。build162 验收已转换初始程序删除，以及编辑器模式对现有初始文件的新建与排序。

现有初始程序文件的 `programFiles[].category` 为 `InitialProgram` 时，build161 已验 `file registered fx5u prg add --execution-target-id <初始文件 ID> --execution-order <序号> --definition-file <声明> --comments-file <简中> --code-file <正文>`，以及 `fx5u prg order --name <程序> --object-id <程序 ID> --execution-target-id <同一初始文件 ID> --execution-order <序号>`。返回 `executionOrderBefore/After`。同时传入工作区、准确工程、控制器、登记 SHA、当前工程 SHA 及关闭状态。初始程序的局部表可用 `local patch-preflight` 后执行 `local patch`，包括向已存在的空表首批追加。编辑器需先定位初始程序，再使用现有 `daily label patch` 和 `daily st write`。

build162 使用 `file registered fx5u prg delete-preflight/delete` 按初始文件 ID 和程序对象 ID 删除。已转换样本经重新分配和保存重开，未转换样本已实测预检。错误文件 ID 在写前拒绝。build794 支持已核验的已转换初始 MAIN1 末程序，删除结果的 `executionOrderAfter` 可为空。父文件重新分配并保存后可以用原 ID 创建第 1 位。

build163 在已核验的 FX5U CPU 与程序设置配置上可用 `file registered fx5u prg add --new-initial-file MAIN1 --execution-order 1` 一次创建新初始文件及首个 ST。同样传入工程与登记 SHA、关闭状态、控制器、正文及声明。可附简中注释。`--new-initial-file` 与已有文件的 `--execution-target-id` 分别用于创建和追加，CLI 会拒绝同时传入。该入口会同步更新 `CPU.PRM` 和程序设置成员中的执行注册记录。当前只覆盖第一个 `MAIN1` 和本次验收参数配置。

build522／523 对已核验的恒定周期 MAIN1 布局增加初始 MAIN2。已有 GX 保存的空文件时，取 `catalog list` 中对应 `InitialProgram` 的 ID，用 `file registered fx5u prg add --execution-target-id <ID> --execution-order 1`；从单一附加恒定周期 MAIN1 开始时，改用 `--new-initial-file MAIN2`。两种方式均传正文和完整局部声明。已验与既有宏文件共存，并可单独预检和添加宏。用 `catalog list`、`catalog labels` 和 `st read` 回读，再单独做 GX 重新分配、保存重开和磁盘对照。

已有未登记 ST 时，build524 可在同布局对已转换且保存的空初始 MAIN2 执行 `file registered fx5u draft register-existing-preflight/register-existing`。同时传草稿名称和 ID、目标文件 ID、位置 1、当前工程 SHA 和登记 SHA。提交后以原草稿 ID 回读正文和局部表，另行保存并重开核对。

build164 在 `programFiles[].category=FixedScanProgram` 的已存在执行文件中验证上述文件工作流。先用 `catalog list` 获取该类别的文件 ID、程序对象 ID 和当前 SHA，再用 `fx5u prg add`、`fx5u prg order` 或 `fx5u prg delete-preflight/delete` 指定同一文件 ID。既有 ST 程序的声明及全文可用 `fx5u local patch-preflight/patch` 按对象 ID 同笔维护。按原有登记、关闭状态和指纹检查执行，文件内操作保持原生恒定周期配置。首个恒定周期文件的新建见下一段。

build165 可通过 `file registered fx5u prg add --new-periodic-file MAIN1 --execution-order 1` 在通过参数指纹门禁的 FX5U 副本中创建首个恒定周期文件。与 `--execution-target-id`、`--new-initial-file` 互斥。传入登记和关闭校验参数以及正文、声明、可选简中注释。事务中含 I31 执行登记及首个程序，继承 CPU 定时器原有周期；本次 GX 回读值为 10 ms。程序和文件身份、局部标签及 ST 全文分别用 `catalog list`、`catalog labels` 和 `st read` 回读。

### 恒定周期 I31 时间

build166 支持已登记、保存关闭的 FX5U 副本上读取与调整现有恒定周期 `MAIN1` 对应的 I31 时长。先以 `catalog list` 取得 `FixedScanProgram` 的对象 ID 和当前 SHA。以下三条均需 `--workspace`、`--project`、`--gx-controller`、`--execution-target-id <恒定周期文件ID>`、`--expected-project-sha256`、`--expected-registration-sha256`、`--project-closed true`。

- `file registered fx5u periodic read` 返回 `interruptPointer`、`currentPeriodMs` 和关联程序文件。
- `file registered fx5u periodic preflight --expected-period-ms 300 --period-ms 513` 核对两个原生字段、当前参数配置和旧值，返回拟改成员。
- `file registered fx5u periodic set --expected-period-ms 300 --period-ms 513` 原子写入两个成员，回报新 SHA、备份及事务日志。相同值无变化。

写入完成后以新工程指纹再次 `read`。GX 重新分配、保存并关闭后以新指纹回读，同时对照 CPU 参数的原生周期。时长为 1–60000 整数毫秒。build166 的原始验收覆盖 I31。

build167 的编辑器模式入口见[编辑器 I31 时长](commands.md#编辑器模式的恒定周期-i31-时长)。在 GX 保存关闭后可用本节 `read` 对照两处磁盘编码。

### 事件执行程序文件

build168 支持在已核验的 FX5U 项目参数配置内，通过 `file registered fx5u prg add --new-event-file MAIN1 --execution-order 1` 一次创建首个事件执行文件。要求关闭并核对工程与登记 SHA、给出正文及声明，可同时传简中注释。执行条件为 GX 原生默认的 `SM401` 位数据 ON。以 `catalog list` 获取 `EventProgram` 的实际执行文件 ID，再用 `fx5u prg add/order/delete-preflight/delete` 在同一文件内维护。可对已有 ST 按对象 ID 使用 `fx5u local patch-preflight/patch` 同时更新局部声明及全文。自定义位触发设备维护见下一节。


#### 第二个事件文件 MAIN2（build331）

文件模式在已登记、保存关闭且仅含原生默认 SM401 位 ON 的 `MAIN1` 事件调度时，可在同笔事务创建第二个事件文件和首个 ST。先用 `catalog list` 确认 `EventProgram`、工程 SHA 和准确登记，文件名已有或调度哈希不是已验布局时停止。

```powershell
& $gx3 file registered fx5u prg add --workspace $workspace --project $project --gx-controller $controller `
  --project-closed true --expected-project-sha256 $projectSha --expected-registration-sha256 $registrationSha `
  --name BridgeEventFile2 --new-event-file MAIN2 --execution-order 1 `
  --definition-file $definition --comments-file $comments --code-file $st --json
```

按回执 `target.execution.targetId` 和 `catalog list` 核对新目标。后续文件模式使用实际目标 ID；程序回读使用准确程序 ID。GX 重新分配、保存关闭后重读完整局部表、正文和两文件内的执行顺序。此入口不修改自定义触发条件，不用于第二个文件的调度设置；各触发设置命令仍按自己的支持范围使用。

### 事件位 ON 触发设备

build333 支持已登记且只有 `MAIN1`、`MAIN2` 的已验证双事件布局，设备限 M／SM 位 ON。build334 可通过 `--expected-clear-output-and-timer false --clear-output-and-timer true` 只切换目标策略（设备前后传同一值），或同时改设备。省略两项保持策略；读回也核对 `siblingClearOutputAndTimer`。用 `catalog list` 获取两个事件文件各自的实际 ID。分别对目标执行 `event read`、`event preflight --expected-device SM401 --device M2171`、`event set`；三条命令均携带当前工程 SHA、登记 SHA 和目标 ID，写后一律更新 SHA，再读两个目标及 `siblingDevice`。GX 转换与保存重开仍是独立步骤。下面的单事件入口和更宽设备类型保留各自限制。

build169 支持保存关闭且已有唯一事件 `MAIN1` 的已登记 FX5U 副本。用 `catalog list` 取得 `EventProgram` 的文件 ID 和当前工程 SHA。以下命令均传 `--workspace`、`--project`、`--gx-controller`、`--execution-target-id`、`--project-closed true`、`--expected-project-sha256` 及 `--expected-registration-sha256`。

- `file registered fx5u event read` 回读两处原生条件和当前设备。
- `file registered fx5u event preflight --expected-device SM401 --device M2048` 仅检查目标、旧值和拟改成员。
- `file registered fx5u event set --expected-device SM401 --device M2048` 一次提交两处原生数据，返回新工程 SHA、备份及事务日志。

已核验配置在 build245 支持 `M0–M7679`、`SM0–SM9999`、`L0–L7679`、`F0–F127`、八进制 `X0–X1777`／`Y0–Y1777`（build250 增加 `DX0–DX1777`）、十六进制 `B0–BFF`／`SB0–SB1FF`。build246 增加 `D0.0` 至 `D7999.F`，build247 增加 `SD0.0` 至 `SD11999.F`。用 `event preflight` 核对后，再执行 `event set --expected-device SM401 --device D100.F`（同样传入登记和工程指纹）。D、SD 和 R 的字地址为十进制。build249 增加 `R0.0–R32767.F`。build248 增加十六进制字地址 `W0.0–W1FF.F`、`SW0.0–SW1FF.F`；位号均为一位大写十六进制。GX 保存的前导零形式可读回，CLI 写入请传规范值，例如 `WFF.F`。CLI 使用规范地址。若 GX 文件以 `B0FF` 保存同一地址，CLI 仍回读 `BFF`。build174 起默认保留原清除策略，可[显式修改](commands.md#事件的输出及定时器清除策略)。写后及 GX 保存关闭后都用最新 SHA 执行 `read`，并核对 GX 程序设置中的实际条件。

编辑器入口见[编辑器事件位触发设备](commands.md#编辑器模式的事件位-on-触发设备)。在 GX 保存关闭后可用本节的 `read` 复核两处磁盘编码。


#### 双事件 MAIN2 的毫秒超时（build335）

必须是已经登记并保存关闭的已证 FX5U `MAIN1`／`MAIN2`。保持 MAIN1 位 ON，按目录中的 MAIN2 执行文件 ID 选目标。`event switch-preflight` 与 `event switch` 使用同一套参数，例如 `--expected-type bit-on --expected-device M93 --expected-clear-output-and-timer false --type elapsed-time --unit ms --duration 1139 --clear-output-and-timer true`。用 `event elapsed read --unit ms` 核对，再用 `event elapsed preflight/set --unit ms --expected-milliseconds 1139 --milliseconds 2197` 修改；每笔携带最新工程／登记 SHA。另按 MAIN1 ID 用 `event read` 核对兄弟。保存重开后重复两条读取。build336 已实测秒与毫秒互切。使用 `event elapsed preflight/set --expected-unit ms --unit s --expected-milliseconds 2197 --seconds 19`；反向显式使用 `--expected-unit s --unit ms --expected-seconds 19 --milliseconds 2197`。读回按实际单位传 `--unit s` 或 `--unit ms`。其他双事件类型先查对应实测范围。


#### 双事件 MAIN1 的毫秒超时（build337）

先核对 MAIN2 是位 ON，其设备和清除设置会保留。传 MAIN1 执行文件 ID、最新工程及登记 SHA，使用 `event switch-preflight/switch --expected-type bit-on --expected-device M72 --expected-clear-output-and-timer true --type elapsed-time --unit ms --duration 1741 --clear-output-and-timer true`；此后用 `event elapsed read/preflight/set --unit ms`。验证后分别回读 MAIN1 毫秒和 MAIN2 位 ON。build337 仅验毫秒；进一步的双事件超时见下节。


#### 两个事件同时毫秒超时（build338）

在已证明的 FX5U 双事件档中，可以保持第一事件的毫秒条件，用 `event switch-preflight/switch` 将另一事件从位 ON 切到毫秒。按两个文件各自的执行 ID，用 `event elapsed read/preflight/set --unit ms` 分别回读或修改。每次传最新工程和登记 SHA；另一事件必须保持完整。build338 两个同时超时时限定毫秒。build339 的扩展见下节。

#### 双事件秒与毫秒混用（build339）

在已登记并保存关闭的 FX5U 双事件副本中，两个执行文件可各自选秒或毫秒。以 MAIN1 毫秒改秒为例，`file registered fx5u event elapsed preflight` 和 `set` 使用相同参数 `--expected-unit ms --unit s --expected-milliseconds 2879 --seconds 17`。每次传入准确的 MAIN1 执行文件 ID、最新工程和登记 SHA。返回后按 MAIN1 ID 执行 `event elapsed read --unit s`，再按 MAIN2 ID 和它当前的实际单位独立核对；GX 重新分配、保存关闭及重开后再读。秒与位 ON 互切时先切换位 ON 与毫秒，再单独变更单位。

#### 双事件中断指针（build340）

用目录返回的 MAIN1 或 MAIN2 对象 ID、当前工程 SHA 和登记 SHA 选择准确目标。在已登记关闭的副本中，用 `file registered fx5u event interrupt read` 读取中断指针，用 `preflight/set --expected-pointer I23 --pointer I177` 核对并修改。切换触发类型时使用 `event switch-preflight/switch` 和完整的旧、新条件。例如 `--expected-type elapsed-time --expected-unit ms --expected-duration 1023 --expected-clear-output-and-timer false --type interrupt --pointer I23`。中断条件没有清除参数。每笔之后回读两个文件，GX 重新分配、保存关闭及重开后复核。

#### 第三个事件文件 MAIN3（build341）

关闭已登记的 FX5U 副本，确认现有 MAIN1、MAIN2 均为已核验的 M／SM 位 ON 触发，核对最新工程 SHA 和登记 SHA。使用 `file registered fx5u prg add --new-event-file MAIN3 --execution-order 1`，并携带新程序名、ST、声明和注释候选。CLI 一笔创建 MAIN3 和首条 ST，原生默认条件为 SM401。用 `catalog list` 核对各文件及顺序，按新的对象 ID 完整回读正文和局部标签。GX 重新分配、保存关闭后再读。该构建已验三文件的创建和回读，三文件条件编辑仍待验。

#### 三事件 M／SM 位触发（build343）

三文件均为已核验的 M／SM 位 ON 时，用 `file registered fx5u event read/preflight/set` 和准确的 `--execution-target-id` 单独维护。写入传 `--expected-device`、`--device`；修改清除策略时同时传 `--expected-clear-output-and-timer` 和 `--clear-output-and-timer`。响应 `otherConditions` 返回其余两文件的 ID 和条件，写后及 GX 保存关闭后按三文件 ID 分别回读。

#### 三事件位触发和混合超时（build344）

用准确的 `--execution-target-id` 维护一个事件文件，携带最新保存 SHA 和登记 SHA。位触发与毫秒切换用 `event switch-preflight/switch`，传完整的旧设备和清除状态，以及新时长与清除状态。用 `event elapsed preflight/set --expected-unit ms --unit s --expected-milliseconds 812 --seconds 2` 改现有超时的单位和数值。先完整回读三文件，GX 重新分配并保存关闭后再读。各文件可以分别设置位触发、毫秒或秒。

#### 三事件中断（build345）

先读取 `catalog` 的三个事件文件 ID。已关闭的登记副本用 `event interrupt read` 读取原指针，再用 `event interrupt preflight/set --expected-pointer I17 --pointer I177` 改指针，继续提供准确文件 ID、当前工程 SHA 和登记 SHA。触发类型改为中断或从中断改为位 ON、毫秒，使用 `event switch-preflight/switch`。秒值与毫秒往返使用 `event elapsed preflight/set`。每次回读目标及另外两条条件，GX 重新分配并保存关闭以后复查。

#### MAIN3 首次链接前撤销（build347）

从 `catalog list` 确认已登记副本的 MAIN3 与第二条 ST 的准确 ID。关档后以现行指纹执行 `file registered fx5u prg delete-preflight`，核对 `cacheProfile=not_yet_linked` 及保留的首条 ST，再以同样参数执行 `delete`。最后完整回读，GX 重新分配、保存重开再复核。编辑器在这份原生布局可按 `daily st delete --execution-target event:MAIN3` 删除第二条 ST。

build814 也接受已重新分配的原生空 MAIN3 中随后新增多条 ST 的已验空缓存签名。从 `catalog list` 取当前两条程序的 ID、位置和工程 SHA。用 `prg order` 排序后，按最新 SHA 预检并删除其中一条，留存 `not_yet_linked` 回执。提交后回读剩余正文、完整局部表、执行顺序及三事件参数。唯一未转换程序及未知缓存写前拒绝。该候选的文件事务和磁盘回读已验，GX 重新分配及保存重开属于随后的验收阶段。

#### 恒定周期 I28–I31（build348）

单一固定周期 MAIN1 仍使用实际执行文件 ID 和闭合登记副本的最新 SHA。先用 `periodic read` 读回关联指针与时长。改绑以 `file registered fx5u periodic assign-preflight --expected-pointer I31 --pointer I28` 预检，核对拟变更成员后用同样参数执行 `assign`。各计时器时长保持。改时长使用现有 `periodic preflight/set`，目标为当前关联的计时器。分别回读和保存证据。

build528 在已核验的初始 MAIN2 与恒定周期 MAIN1 共存档可用相同命令。每次提交后先取得最新工程 SHA，核对初始和宏的登记仍在，再做 GX 重新分配及保存重开。

#### 已实例化扁平结构的未绑定标量改型（build349）

先用 `catalog labels --kind STRUCT` 核对行、完整表、对象和最新 SHA。关闭登记副本后，用 `file registered fx5u struct patch-member-preflight` 预检 JSON `{"operation":"retype","name":"bRetainAndLocalTail","expectedType":"DINT","dataType":"REAL"}`。核对原行和使用方后用同一组参数执行 `patch-member`。GX 重新分配、保存重开后按同一对象身份回读定义、注释和自动分配。

#### 已实例化扁平结构的宽标量改名及删除（build350）

已登记、保存关闭的 FX5U 副本按结构与成员身份、最新 SHA 运行 `file registered fx5u struct patch-member-preflight/patch-member`。JSON 提供 `operation`、`name` 和 `expectedType`，改名另提供 `newName`。WORD、INT、DWORD、REAL 已分别通过同一四使用方布局的改名、删除和 GX 重新分配。变更前核对目标的保存引用及手工绑定。

#### 扁平结构追加宽标量（build351）

在已登记、保存关闭的 FX5U 副本使用 `file registered fx5u struct append-local-preflight/append-local`。候选 JSON 传入 `name`、`dataType` 和可选 `commentZhCn`。WORD、INT、DWORD、REAL 已在同一扁平结构由普通 Global、保持 Global 与 PRG 局部共同使用的布局验收。按最新 SHA、结构名与对象 ID 提交，写后用 `catalog labels` 回读，再由 GX 重新分配并保存重开。

### 已验证四层局部使用图的成员维护

build356 已验扁平结构 BridgeDepAlias 经两个 PRG 局部调用实例分别进入外层 FB，再传递到内部 FB 的 IN_OUT。先核对关闭副本中 `catalog labels --kind STRUCT` 返回的对象 ID、工程 SHA 和已有成员。文件追加使用 `file registered fx5u struct append-local-preflight/append-local`，候选为 `{"name":"wDeepMatrixProbe","dataType":"WORD"}`。更名、改为 DINT 或删除，用 `patch-member-preflight/patch-member` 并给出已有名称和类型。使用方说明包含直接和嵌套位置。目标实例不能已有手工绑定。

编辑器模式使用 `daily structure append/rename-member/retype-member/delete-member`，核对已保存的同一工程与完整使用图。本样本的候选不带可选注释。每个阶段核对回读，GX 重新分配后保存，最终重开再从磁盘读取。

build357 另验同一四层 BridgeDepAlias 的成员重排。文件模式使用 `file registered fx5u struct order --order-file <TSV>`，完整列出当前GX行、目标结构体行、标签名和数据类型。核对返回的直接及嵌套使用位置、RowID、提交或无变化状态。编辑器使用 `daily structure update --definition <完整 IEC XML>`，GX 可能重建结构内部定义编号。两种模式均需核对真实使用方身份，重新分配、保存重开后回读。

build358 支持已登记、保存关闭的 FX5U 扁平结构既有标量成员的简中注释维护，使用方为已验证的无手工地址局部 PRG／FB 结构实例。用 `file registered comment read --kind STRUCT --name <名称> --object-id <目录 ID> --member <精确成员名> --language zh-CN` 取得工程和注释指纹，用同一身份调用 `set` 或 `clear`。写入使用 `--expected-project-sha256`、`--expected-comment-sha256`（原生无记录用 `absent`）以及登记 SHA，`set` 提供单行 UTF-8 文本文件，`clear` 去除列 16 的目标记录。编辑器用完整 IEC 定义，通过原生 TC6 导出检查编号 8 的简中注释。两种模式均用 `catalog labels` 核对保存关闭后原生列。

build359 的 `daily structure append --gx-controller <控制器 DLL> --definition <JSON>` 可在已验证的无手工地址扁平局部结构上一次追加首个带简中注释的成员，候选的 `commentZhCn` 取单行文本。整列为空时核对保存档的可见列配置和原生编辑控件。列配置不明时写前退出。用 GX 原生导出确认草稿，再在重新分配、保存关闭后用 `catalog labels` 核对列 16 及成员 ID。文件模式沿用同一候选的 `append-local-preflight/append-local`。

build360 另验六层结构数组嵌套中的 WORD 尾追加。供体为单一三维宿主结构数组，内层为扁平结构，所有已验证使用方无手工绑定。文件沿用 `append-local-preflight/append-local`，检查输出的 `arrayHostLabelId`、直接使用数及嵌套位置数。编辑器沿用 `daily structure append --gx-controller <DLL> --definition <JSON>`。两种模式先读完整声明，追加后在 GX 重新分配，保存重开核对内层成员及宿主数组边界。其他成员操作仍以对应矩阵证据为准。

build361 文件模式和 build362 编辑器模式支持同一三维宿主结构数组的已验六层布局中，对无手工分配、保存正文未引用的标量成员更名、改型及删除。文件模式沿用 `patch-member-preflight/patch-member`，候选传 `operation`、成员原名及 `expectedType`，更名提供 `newName`，改型提供 `dataType`。编辑器使用对应 `daily structure` 成员命令。改型、删除会移除目标已核对的自动 LV，重新分配后再核对实际宽度、完整宿主数组及执行位置。

build362 验收同一六层宿主结构数组元素的成员重排。文件使用完整当前行与目标行 TSV 的 `file registered fx5u struct order`，编辑器以完整 IEC 定义调用 `daily structure update`。核对原三维边界、实际实例身份和重新分配后的自动地址，保存重开后再回读。

#### 三维宿主结构数组的内层 DINT 更名

build706 支持已转换普通 `ARRAY [1..2] OF BridgeThreeAxisShape` 中 `BridgeDepAlias` 第 2 行 DINT 的仅 D 和仅 M 更名，原有 D/M 双组能力继续可用。文件先用 `file registered fx5u struct patch-member-preflight`，再用 `patch-member`。提供最新工程和登记 SHA、结构体对象 ID 与候选 `{"operation":"rename","name":"SampleCount","expectedType":"DINT","newName":"BridgeBoundSampleProbe"}`。编辑器用 `daily structure rename-member --name BridgeDepAlias --definition <JSON> --gx-controller <控制器DLL> --pid <PID> --clipboard-policy preserve`，JSON 去掉 `operation`。写后逐项核对所有 102 个路径，只有目标 24 个路径的末端名称变化。GX 重新分配、保存重开后比对原手工地址、自动地址和投影身份。build707 补齐同一布局在全自动分配下的更名，沿用上述命令，核对全部 102 条自动分配及原投影身份。

build709 在同一全自动四行内层使用 `file registered fx5u struct append-local-preflight`、`append-local` 或 `daily structure append --clipboard-policy preserve` 尾追加 BOOL。候选示例 `{"name":"BridgeAutoBitTail","dataType":"BOOL","commentZhCn":"内层自动位","preserveBindings":true}`。文件提供最新工程和登记 SHA、`--name BridgeDepAlias` 及对象 ID；编辑器提供准确工程和 PID。写后 `array-device-read` 应保留 102 个旧地址，24 个新位待分配。GX 重新分配、保存重开后应读回 126 个唯一地址。带手工 M 的布局继续在写前拒绝。

编辑器返回 StructuredExportUnverified 时，检查回执的恢复阶段和 partial。build708 会尝试关闭本次精确识别的 100% 导出进度窗，并在上下文一致时确认中止通知。恢复结果只说明导出窗口状态。先核对保存档和目标对象；任何写入状态不明的操作都先回读，避免重新提交。

#### 三维宿主结构数组的内层同宽改型

build373 验证 DINT→REAL，build374 验证 REAL→DINT。 build700 扩展 DINT↔DWORD，使用同一封闭布局及四行内层定义。 build701 另验 REAL↔DWORD 直接改型。 build703 同一四行布局在仅 D 手工分配时支持三种同宽类型两两改型。使用相同命令和 `preserveBindings: true`。原 M 位组为空时应保留 26 条自动位路径，GX 重新分配后逐项核对。 build704 在普通四行布局仅有 M 手工组时，沿用同一候选对 `SampleCount` 的 DINT、DWORD、REAL 做同宽互改。改型期间保留 26 条手工 M 路径及 52 条非目标自动字地址。仅目标 24 条字路径标为待重新分配。保存重开后，从 `array-device-read` 核对全 102 条路径及原投影 ID。 build705 的全自动布局保留同一命令和候选字段，待转换时保留 78 条非目标自动分配及根寄存器，目标 24 条路径待重新分配。编辑器在同一会话完成原位改型、完整原生回读和剪贴板保护。候选只需提供准确的原类型、目标类型及 `preserveBindings: true`。适用于已转换的普通 `ARRAY [1..2] OF BridgeThreeAxisShape`、内层 `BridgeDepAlias` 的第 2 个成员和已核对的双手工组、仅 D、仅 M 或全自动布局。先用 `file registered catalog labels --kind STRUCT` 核对结构 ID、成员名、原类型和工程 SHA，再用 `file registered fx5u global array-device-read` 记录两组和成员占用。

文件模式在保存关闭后用 `file registered fx5u struct patch-member-preflight` 和 `patch-member`，沿用登记、关闭确认、当前 SHA 和结构对象 ID。定义例如 `{"operation":"retype","name":"SampleCount","expectedType":"REAL","dataType":"DINT","preserveBindings":true}`。同一事务包含新类型及原手工组。输出保留备份与事务日志。

编辑器模式用 `daily structure retype-member --name BridgeDepAlias --definition <JSON> --gx-controller <控制器DLL> --pid <PID> --clipboard-policy preserve`，JSON 去掉 `operation`。在同一未保存会话执行原生改型并恢复已有手工组，输出回读结果。若提示 `partial=true`，先核对实际工程和保存档。

写后用原生声明与地址回读核对目标类型、手工组和自动路径。 DWORD 候选示例为 `{"operation":"retype","name":"SampleCount","expectedType":"DINT","dataType":"DWORD","preserveBindings":true}`。反向时交换原类型和目标类型。再执行 GX 全部转换（重新分配），保存、关闭、重开并回读。写前拒绝保存正文里可能引用目标成员、整个实例或受影响双字任一字的样本。

#### 仅手工 D 组时给三维宿主内层追加 BOOL

build375 在已登记、已转换的普通两元素 `BridgeThreeAxisShape` 且仅有手工 D 组的四行内层样本上验证。保存关闭后，用 `file registered fx5u struct append-local-preflight` 核对准确结构对象 ID、工程 SHA 和登记 SHA。候选为 `{"name":"BridgeBoundAppendProbe","dataType":"BOOL","preserveBindings":true}`。同样参数调用 `append-local`。完整回读五行声明及 `array-device-read`，此时新 24 个位路径尚未分配。GX 全部转换（重新分配）、保存关闭、重开后再次回读，核对原 D 和自动位完整路径。五行布局的组编辑及对应该布局的编辑器追加另行验收。

### 扫描 PRG 局部字符串数组跨族改型

对于普通 VAR 的一至三维数组，提交完整的旧、新类型，保留每一轴的上下界。文件模式用 `file registered fx5u local patch-preflight/patch --kind PRG`，提交准确名称、对象 ID、工程与登记 SHA、控制器及关闭标记。候选示例 `[{"operation":"update","name":"aNames","expectedType":"ARRAY [0..2] OF STRING[15]","dataType":"ARRAY [0..2] OF WSTRING[7]"}]`。同一批次只做已核对的原位数组编辑。

编辑器先用 `daily label list --scope local --owner-kind PRG --owner <PRG> --execution-target MAIN` 导出完整标签表。以同一项目、PID、目标和表 SHA 调用 `daily label patch-preflight/patch --local-write-route native-type --expected-table-sha256 <SHA> --clipboard-policy preserve`。候选只给数据类型，例如 `[{"operation":"update","name":"aNames","fields":{"数据类型":"ARRAY [0..2] OF WSTRING[7]"}}]`。

写后重新分配、保存关闭并用 `file registered catalog labels` 和 `file registered st read` 核对目标和全文。字宽变化可能移动其他自动 LV，实际地址以 GX 保存档为准。

### 扫描 PRG 大型标量局部数组

普通扫描 ST PRG 的一至三维局部标量数组使用完整 `ARRAY [...] OF <TYPE>`。元素乘积上限 32,768，每轴下标为 0 至 32767。大型批量追加使用显式普通 VAR 数组。原位改型保持所有轴，变长保持同类型、秩和每轴下界。可分配容量以 GX 重新分配为准。

文件用 `file registered fx5u local patch-preflight/patch --kind PRG`，核对名称、对象 ID、工程及登记 SHA、控制器和关闭状态。候选示例 `[{"operation":"update","name":"aSamples","expectedType":"ARRAY [0..1024] OF WORD","dataType":"ARRAY [0..1024] OF DWORD"}]`。若需要修改引用，提交调用方提供的完整 ST。

编辑器先用 `daily label list --scope local --owner-kind PRG --owner <PRG> --execution-target MAIN` 导出整表。原位修改用 `daily label patch-preflight/patch --local-write-route native-type`，传准确工程、PID、执行目标、`--expected-table-sha256`、`--expected-project-sha256`、`--object-id`、`--gx-controller` 和 `--clipboard-policy preserve`。候选示例 `[{"operation":"update","name":"aSamples","fields":{"数据类型":"ARRAY [0..1024] OF DWORD"}}]`。保存关闭并重开后用 `file registered catalog labels` 和 `file registered st read` 核对全部轴、原生分配和正文。

### 扫描 PRG 大型数组的混合追加与删除

扫描 PRG 用 `file registered fx5u local patch-preflight/patch --kind PRG` 提交完整数组声明。可同批添加普通标量、已验证结构体、结构体数组和 ST FB 实例，使用工程已有定义。需要配套 ST 时同笔传 `--code-file`，使用调用方提供的完整正文。

删除单独提交一批 `delete`，每项给出含全部轴的 `expectedType`。例如 `[{"operation":"delete","name":"aSamples","expectedType":"ARRAY [0..1024] OF WORD"}]`。先核对最终正文并移除相应引用，再通过文件事务提交。工程未关闭、指纹不符、旧类型或轴不符、仍提及目标名或分配重叠时处理完差异再提交。

编辑器用 `daily label list` 取得完整局部表 SHA，用 `daily label patch-preflight/patch` 指定 `--scope local --owner-kind PRG --owner <PRG> --execution-target MAIN`，提交简中列、原生类型和 `--expected-table-sha256`。默认保护剪贴板。删除大型数组前，先用 `daily st write --clipboard-policy native` 写入解除引用后的完整正文，再删除局部声明。单项和批量删除都会核对实时正文。两种模式用 GX 重新分配并保存重开，按最新 SHA 回读完整声明和正文。

### 扫描 PRG 局部标签的原生行级增删

在已保存且已有局部声明的扫描 ST PRG 中维护普通 VAR，可用 `daily label patch-preflight/patch --scope local --owner-kind PRG --execution-target MAIN --local-write-route native-row`。指定准确工程、PID、PRG 名称、GX 控制器、PRG 对象 ID、保存档 SHA 和完整原生导出表 SHA，保留默认剪贴板策略。

批量尾部追加可包括普通标量、大型数组、结构体、结构体数组和已有 ST FB 类型。使用原生导出的类型拼写。简体中文注释录入按已验证的 192 DPI 列布局校验原生表头。删除输入列出准确现有数组名，独立提交删除批次。若需调整 ST 引用，先写入完整正文并保存，重新获取工程和局部表 SHA。原生行级提交只改 GX 当前会话，最终执行全部转换（重新分配）、保存关闭、重开和磁盘回读。使用文件模式时继续用 `file registered fx5u local patch-preflight/patch`。

### 扫描 PRG 大型局部数组更名

对于普通扫描 ST PRG 的既有局部标量数组，文件模式用 `file registered fx5u local patch-preflight/patch --kind PRG`，传准确工程与登记 SHA、PRG 名称及 ID、控制器和关闭状态。候选例如 `[{"operation":"update","name":"aSamples","expectedType":"ARRAY [0..1024] OF WORD","newName":"aCaptureSamples"}]`。同一批只更名，完整旧类型须含所有轴，最终正文用 `--code-file` 同笔提交。

编辑器先保存已更新引用的完整 ST，再重新取得工程 SHA 和原生局部表 SHA。用 `daily label patch-preflight/patch` 指定准确 PID、`--scope local --owner-kind PRG --execution-target MAIN --local-write-route native-row`，传原对象 ID、控制器、`--expected-project-sha256`、`--expected-table-sha256` 和 `--clipboard-policy preserve`。候选例如 `[{"operation":"update","name":"aSamples","fields":{"标签名":"aCaptureSamples"}}]`。原生行级命令只写名称格。完成后用 GX 重新分配、保存关闭并重开，按最新 SHA 回读正文和原生表。

### 事件 ST 程序的局部标签原位维护

对已登记关闭的独立副本，先用 `file registered catalog list` 确认目标为事件 PRG，再用 `file registered catalog labels` 读取准确对象 ID、最新工程 SHA、登记 SHA 和完整局部表。以 `file registered fx5u local patch-preflight/patch --kind PRG --name BridgeEventProbe` 传对象 ID、两个指纹、控制器、`--project-closed true` 和 `--definition-file`。完整正文通过 `--code-file` 和声明同笔提交。

以下是文件模式的单项示例。按操作拆成独立批次，类型和旧边界取自当前原生表。

```json
[{"operation":"update","name":"iSamples","expectedType":"ARRAY [2..3] OF INT","newName":"iEventSamples"}]
```

编辑器使用 `daily label list --scope local --owner-kind PRG --owner BridgeEventProbe --execution-target event:MAIN1` 取得当前表 SHA。更名或删除前更新并保存同一事件程序的 ST，再取得新的工程 SHA 和原生表 SHA。用 `daily label patch-preflight/patch` 传相同执行目标及对象 ID、准确 PID、`--gx-controller`、`--expected-project-sha256`、`--expected-table-sha256`、`--local-write-route native-row`、`--clipboard-policy preserve` 和 `--definition`。名称候选为 `[{"operation":"update","name":"iSamples","fields":{"标签名":"iEventSamples"}}]`。使用 `add` 时提供 `类=VAR`、`数据类型`、可选 `Chinese Simplified/简体中文`。使用 `delete` 时提供现有数组名。

确认完整表回读，再用 GX 重新分配、保存关闭并重开。最后执行 `file registered catalog labels` 和 `file registered st read` 核对。当前实机范围为 event:MAIN1 的同文件双 ST；大于普通数组范围的扫描专用入口见上节。
