# FX5U Global 批量追加普通 BOOL

build60 候选另有 `file registered fx5u global append-scalar`，使用下方相同参数和 JSON 形状。支持 `VAR_GLOBAL` 的 BOOL、WORD、DWORD、INT、DINT、REAL 混批，每批最多 32 条。原命令 `append-bool` 保留既有输入范围。

已有普通或保持标量可用 `file registered comment read|set|clear --kind GLOBAL --name Global --object-id <目录ID> --member <准确标签名> --language zh-CN` 维护简中注释。写入提供最新工程 SHA、登记 SHA、旧注释 SHA 或 `absent`、`--project-closed true`，设置时另传 `--comment-file <UTF-8文本>`。

适用 build38、GX Works3 1.128J、FX5U、`native128/6bfa4931ccdd0505` 的已登记副本。命令按 JSON 顺序向现有 Global 表尾一次追加 1–32 个 `VAR_GLOBAL BOOL`，每条必须提供一行、最多 32 个 UTF-16 代码单元的简体中文注释，写入原生列 16。行只接受 `name`、`dataType`、`declarationClass`、`commentZhCN`，按工程中全局名称做不区分大小写的冲突检查。新增行无初值和设备绑定，原保持项和绑定保留。旧固定谱系的 `file registered label` 入口仍受原门禁约束。

以下命令适用于已获写入授权的已登记 AOI 副本。先保存并关闭 GX 中的该工程，提供同包 CLI 和本机 GX 控制器 DLL 的绝对路径。逐次操作时刷新目录和指纹。

```powershell
$gx3 = Read-Host '与本 Skill 同包的 gx3.exe 绝对路径'
$controller = Read-Host '本机 GX Works3 原生控制器 DLL 绝对路径'
$work = Read-Host '工作区绝对路径'
$project = Read-Host '已登记测试工程副本绝对路径'
$inputFile = Read-Host '候选 JSON 的绝对路径'
$base = @('--workspace',$work,'--project',$project,'--gx-controller',$controller)

function Invoke-GxFile([string[]]$arguments) {
    $raw = & $gx3 @arguments --json
    $exit = $LASTEXITCODE
    $result = $raw | ConvertFrom-Json
    if ($exit -ne 0 -or -not $result.success) { throw ($raw -join [Environment]::NewLine) }
    $result.data
}

$status = Invoke-GxFile (@('file','registered','status') + $base)
if (-not $status.registrationSha256) { throw '未找到现有登记。' }
$registered = $base + @('--expected-registration-sha256',$status.registrationSha256)
$catalog = Invoke-GxFile (@('file','registered','catalog','list') + $registered)
$owner = @($catalog.labelOwners | Where-Object { $_.kind -eq 'GLOBAL' -and $_.name -ceq 'Global' })
if ($catalog.nativeIdentity -ne 'native128/6bfa4931ccdd0505' -or $owner.Count -ne 1) {
    throw 'FX5U 工程谱系或 Global 目录身份不符。'
}
$ownerArgs = @('--kind','GLOBAL','--name','Global','--object-id',$owner[0].objectId)
$readArgs = @('file','registered','catalog','labels') + $registered + $ownerArgs
$before = Invoke-GxFile $readArgs
if ($before.projectSha256 -ne $catalog.projectSha256) { throw '预检期间工程已变化。' }

$writeArgs = @('file','registered','fx5u','global','append-bool','--definition-file',$inputFile,
    '--object-id',$owner[0].objectId,'--expected-project-sha256',$before.projectSha256,
    '--project-closed','true') + $registered
$written = Invoke-GxFile $writeArgs
$immediate = Invoke-GxFile $readArgs
if ($immediate.projectSha256 -ne $written.projectSha256) { throw '写入指纹与立即回读不符。' }
$written | ConvertTo-Json -Depth 15
$immediate | ConvertTo-Json -Depth 30
```

核对 `$immediate.declaration.rows` 的原有行、候选顺序、普通声明类、类型、列 16 和无手工绑定。用 GX 打开同一副本，执行「全部转换（重新分配）」，记录错误和警告，保存关闭后执行 `$saved = Invoke-GxFile $readArgs`。再核对完整表、GX 自动地址、原手工绑定、程序正文和 MAIN 顺序。保留命令退出码、工程 SHA、备份和事务日志。

拒绝或结果不明时，用登记状态和目录回读核对工程 SHA 与实际行，再判断剩余操作。避免重放写入和覆盖同名标签。

### FX5U Global 普通标量的文件批量维护

先用 `file registered status` 和 `file registered catalog labels --kind GLOBAL --name Global --object-id <目录ID>` 取得登记、准确行名和类型。命令用于无手工地址的普通 `VAR_GLOBAL` 标量。改名、改型及删除还核对保存的 ST 和梯形图引用。新增继续使用 `append-scalar`。

```powershell
$patch = @(
  '--workspace',$workspace,'--project',$project,'--gx-controller',$controller,
  '--object-id',$globalId,'--expected-project-sha256',$projectSha,
  '--expected-registration-sha256',$registrationSha,'--project-closed','true',
  '--definition-file',$candidate,'--json'
)
& $gx3 file registered fx5u global patch-preflight @patch
& $gx3 file registered fx5u global patch @patch
```

候选示例为 `[{"operation":"update","name":"CurrentCount","expectedType":"INT","newName":"CycleCount","commentZhCn":"当前循环计数"},{"operation":"delete","name":"OldFlag","expectedType":"BOOL"}]`。用 `dataType` 设置新标量类型，`commentZhCn` 传空字符串可清空简中。每项使用写前的名称和类型。提交后检查备份、事务、最新 SHA 和完整回读，再执行 GX 全部转换（重新分配）、保存关闭和重读。

### FX5U Global 新增标量字符串

文件模式用 `append-scalar` 新增普通标量，用 `append-retain-preflight` 和 `append-retain` 新增保持标量。候选例如 `[{"name":"sSavedStation","dataType":"STRING[16]","declarationClass":"VAR_GLOBAL_RETAIN","commentZhCN":"工位名称"}]`。也可传 `WSTRING[15]`。显式容量为 1 至 255。首批保持量仍须通过 CPU 配置和零保持表核验。已有保持字符串标量时，用当前 SHA 做后续预检。

编辑器使用 `daily label add --scope global --owner Global --name <标签名> --definition <JSON> --clipboard-policy preserve`，定义填写 `数据类型` 的完整类型和 `类`。简中注释用 `daily label update` 写入原生注释列，并核对完整表。转换后复核原生列 3 的容量、列 16 的简中及自动字数。普通与保持的标量字符串新增样本为 15 和 16，其他容量的实际分配请以 GX 为准。

### FX5U Global 标量字符串容量维护

同族容量更新适用于无手工绑定的普通或保持 `STRING[n]`、`WSTRING[n]` 标量。容量必须为 1 至 255，保持项显式给出 `expectedClass`。使用上面的 `patch-preflight` 和 `patch` 参数，将 `--definition-file` 指向容量候选。每条给出最新回读中的完整旧类型。候选仅维护容量。

```json
[
  {"operation":"update","name":"sStationText","expectedType":"STRING[15]","dataType":"STRING[22]"},
  {"operation":"update","name":"wsSavedStation","expectedType":"WSTRING[15]","dataType":"WSTRING[24]","expectedClass":"VAR_GLOBAL_RETAIN"}
]
```

文件预检核对旧类型、类别及保存的引用。整批提交后核对 `changes`、备份、事务和完整表。待转换档仍可保留原占用字数记录，新的自动地址及字数以 GX 全部转换（重新分配）、保存关档后的磁盘回读为准。

编辑器模式用 `daily label update --scope global --owner Global --name <标签名> --definition <JSON> --clipboard-policy preserve`，候选为 `{"数据类型":"WSTRING[24]"}`。调用方先核对旧类型、类别、手工地址和程序引用。使用原生数据类型单元格并核对完整表。保存重开后比较名称、类别、类型、简中及实例身份。

### FX5U Global 数组 STRING 与 WSTRING 互改

用 `file registered fx5u global array-preflight/array`，候选操作填 `retype-string-array`。按本次回读提供准确 RowID、类别、完整旧类型和目标类型。已绑定行必须提供保存档里的 D 首址，无手工绑定的行省略 `expectedAddress`。所有维度的上下界需相同。同一模式中如果需要改界，单独提交已验证的同族改界流程。

```json
[
  {"operation":"retype-string-array","name":"aBridgeOrdText","expectedType":"ARRAY [0..1,1..3] OF STRING[12]","dataType":"ARRAY [0..1,1..3] OF WSTRING[8]","expectedRowId":41,"declarationClass":"VAR_GLOBAL","expectedAddress":"D420"}
]
```

```powershell
$selected = @('--workspace', $workspace, '--project', $project, '--gx-controller', $controller,
  '--object-id', $globalId, '--expected-project-sha256', $projectSha, '--expected-registration-sha256', $registrationSha)
& $gx3 file registered fx5u global array-preflight @selected --project-closed true --definition-file $candidate --json
& $gx3 file registered fx5u global array @selected --project-closed true --definition-file $candidate --json
```

仅在预检成功且工程指纹仍相同后提交。文件入口可整批提交，GX 转换前同时保护手工地址的新旧完整占用。普通与保持各按 CPU 锁存区检查。编辑器对应 `daily label string-array-retype-preflight` 和 `daily label string-array-retype`，每次处理一个候选，使用 `@selected --pid $gxPid --clipboard-policy preserve --definition $candidate`。改完核对回读，单独执行 GX 重新分配、保存关闭和重开回读。需要处理下一项时先取得最新保存指纹。

### FX5U Global 标量 STRING 与 WSTRING 互改

使用 `file registered fx5u global patch-preflight/patch`，候选的 `operation` 为 `retype-string`。普通和保持都要有准确旧 RowID、旧完整类型和新完整类型。保持项显式提供 `expectedClass`。手工绑定项提供实际的 `expectedAddress`；无手工绑定的目标省略该字段。以本次目录及整表回读为准。

```json
[
  {"operation":"retype-string","name":"sStationText","expectedType":"STRING[15]","dataType":"WSTRING[15]","expectedRowId":6,"expectedAddress":"D48"},
  {"operation":"retype-string","name":"wsStationText","expectedType":"WSTRING[16]","dataType":"STRING[16]","expectedRowId":7}
]
```

该入口用于两种有界字符串互改，容量、名称、类别及现有绑定由准确候选说明。手工地址按改型前后的完整字范围核对占用、锁存区和保存引用。无手工地址的项目由 GX 重新分配。带初值的标签需要另行处理。此入口验证的是声明格式和离线 GX 读取。

编辑器用 `daily label string-retype-preflight`、`daily label string-retype`，每次处理一个目标的 JSON 数组。参数与下文保址容量的 `$review` 相同。预检读同一份已登记保存档，提交核对原生类型单元格与全表，默认保护剪贴板。用 GX 全部转换（重新分配）、保存关闭，重开并再次完整回读。下一次原生修改使用最新保存指纹。

### FX5U 已绑定 Global 标量字符串容量

使用 `file registered fx5u global patch-preflight/patch`。每条给出完整旧、新类型、最新保存档的真实 RowID 和旧 D 首址。保持变量显式给出 `expectedClass`。同次只改容量，保留字符串类型族、首址、声明类别和实例身份。

```json
[
  {"operation":"update","name":"sStationText","expectedType":"STRING[15]","dataType":"STRING[22]","expectedRowId":6,"expectedAddress":"D48"},
  {"operation":"update","name":"wsSavedStation","expectedType":"WSTRING[15]","dataType":"WSTRING[24]","expectedRowId":9,"expectedClass":"VAR_GLOBAL_RETAIN","expectedAddress":"D1120"}
]
```

预检与提交回执的 `previousAddress`、`preservedAddress` 分别给出原占用和变更后的占用。CLI 检查扩缩范围、现有绑定、锁存边界及保存引用。GX 待转换档可保留旧占用字宽，缩回的尾端在重新分配前仍视为占用。转换保存关闭后重新读取全表和工程 SHA。

编辑器选择 `daily label bound-string-resize-preflight` 和 `daily label bound-string-resize`，各传同一个仅含一条目标的 JSON 数组。用准确的 GX PID、保存和登记 SHA、Global ID 和本机控制器。示例使用下列已准备的绝对路径及最新身份。

```powershell
$review = @(
  '--workspace',$workspace,'--project',$project,'--pid',"$gxPid",
  '--gx-controller',$controller,'--object-id',$globalId,
  '--expected-project-sha256',$projectSha,'--expected-registration-sha256',$registrationSha,
  '--definition',$candidate,'--clipboard-policy','preserve','--json'
)
& $gx3 daily label bound-string-resize-preflight @review
if ($LASTEXITCODE -ne 0) { throw 'GX 保址容量预检失败' }
& $gx3 daily label bound-string-resize @review
```

该模式先复核已登记的保存档，再读取实时 Global 表，通过原生类型单元格写入，并完整回读。保存后刷新下一条命令的档案指纹。引用冲突或现场结果不明时先回读。

### FX5U Global 标量字符串的手工 D 地址

用 `file registered fx5u global bind-preflight/bind` 批量维护普通或保持有界字符串的手工 D 首址。用 `catalog labels` 获取实际 RowID、类别、完整类型、旧首址及项目 SHA。保持项必须显式传 `expectedClass`；`expectedAddress` 或 `address` 为空表示无手工绑定。下例的 RowID 和地址仅对应独立验收样本。

```json
[
  {"name":"sStationText","expectedType":"STRING[15]","expectedRowId":6,"expectedAddress":"","address":"D48"},
  {"name":"wsSavedStation","expectedType":"WSTRING[15]","expectedRowId":9,"expectedClass":"VAR_GLOBAL_RETAIN","expectedAddress":"","address":"D1120"}
]
```

首址之外，STRING[n] 按整数除法占 `n / 2 + 1` 字，WSTRING[n] 占 `n + 1` 字。例中分别占 D48–D55、D1120–D1135。文件预检覆盖整段重叠、CPU 锁存区和已保存直接地址引用。若刚写入容量变更且原生字宽尚未更新，应先在 GX 重新分配、保存关闭，再重新预检。相同新旧地址返回无变化。提交后读完整表和事务里的首末地址，再复核 GX 重新分配和重开后的声明。

编辑器用 `daily label update --scope global --owner Global --name <名称> --definition <JSON> --clipboard-policy preserve`，定义为 `{"分配(软元件/标签)":"D48"}`，解绑传空字符串。调用方先核对全范围占用、锁存区及程序引用。原生单元格写入后回读完整表，GX 重新分配和保存重开分别记证。

### FX5U Global 标量字符串更名与删除

无手工绑定的普通或保持 `STRING[n]`／`WSTRING[n]` 可用 `file registered fx5u global patch-preflight/patch` 批量更名或删除。给出准确旧名、完整旧类型，保持项显式传类别。目标仍有已保存引用时，文件预检拒绝写入并返回使用方。

```json
[
  {"operation":"update","name":"sStationText","newName":"sStationTitle","expectedType":"STRING[15]"},
  {"operation":"delete","name":"wsSavedStation","expectedType":"WSTRING[15]","expectedClass":"VAR_GLOBAL_RETAIN"}
]
```

编辑器用 `daily label update --scope global --owner Global --name <旧名> --definition <JSON> --clipboard-policy preserve` 更名，JSON 只给 `{"标签名":"sStationTitle"}`。删除用 `daily label delete --scope global --owner Global --name <准确标签名> --clipboard-policy preserve`。调用方先核对引用。更名、容量变化及注释维护分别提交；每步完整回读，再用 GX 全部转换（重新分配），保存关闭并从磁盘复核。

### FX5U Global 标量 TIME 改名与删除

文件模式沿用本页的 `patch-preflight/patch`。普通 TIME 可省略 `expectedClass`。保持 TIME 必须传 `"expectedClass":"VAR_GLOBAL_RETAIN"`。改名候选为 `[{"operation":"update","name":"tmCycle","newName":"tmCycleNext","expectedType":"TIME","expectedClass":"VAR_GLOBAL_RETAIN"}]`。删除改用 `"operation":"delete"` 并省略 `newName`。准确旧类型为 TIME，省略 `dataType`。未解绑或仍有保存的 ST／梯形图引用时，文件命令会在提交前拒绝。

编辑器模式改名用 `daily label update --scope global --owner Global --name <旧标签名> --definition <JSON> --clipboard-policy preserve`，JSON 为 `{"标签名":"tmCycleNext"}`。删除用 `daily label delete --scope global --owner Global --name <准确标签名> --clipboard-policy preserve`。编辑器按当前完整表核对目标和手工地址，调用方先核对程序引用。每次原生操作后读取整表。保存、重新分配及重开读取单独记证。

### FX5U 全局 TIME 与 DINT 双向改型

文件模式沿用 `file registered fx5u global patch-preflight/patch`。保持项候选为 `[{"operation":"update","name":"tmCycle","expectedType":"TIME","dataType":"DINT","expectedClass":"VAR_GLOBAL_RETAIN"}]`。反向改型互换 `expectedType` 和 `dataType`，保留原类别。普通项可省略 `expectedClass`。两种类型都占两个字。未绑定时，CLI 清理目标旧自动分配，新的地址由 GX 重新分配。有手工绑定时传准确的 `expectedAddress`，例如 `"expectedAddress":"D1090"`。工具核对两个地址、锁存范围和已保存的引用，通过后保持整个双字范围。改型与改址分开提交。

编辑器用 `daily label update --scope global --owner Global --name <标签名> --definition <JSON> --clipboard-policy preserve`，JSON 只需 `{"数据类型":"DINT"}` 或 `{"数据类型":"TIME"}`。CLI 核对目标数据类型单元格与完整表。保址时保持分配单元格一致，并从保存档复核两字占用。业务引用由调用方核对。待转换回读、GX 重新分配及保存重开分别保留回执。

### FX5U Global 普通标量的文件批量绑定

沿用上节的身份、登记和关闭参数，以 `bind-preflight` 及 `bind` 执行。候选是有 1–32 项的 JSON 数组，每项显式传 `name`、`expectedType`、`expectedAddress`、`address`。空字符串表示没有手工地址。将 `address` 设为空可清空已有手工绑定。重复提交前应以实际回读更新 `expectedAddress`。GX 负责重新分配解绑后的自动地址。

```powershell
& $gx3 file registered fx5u global bind-preflight @patch
& $gx3 file registered fx5u global bind @patch
```

候选示例为 `[{"name":"BoardId","expectedType":"DWORD","expectedAddress":"D950","address":"D954"},{"name":"Ready","expectedType":"BOOL","expectedAddress":"","address":"M1453"}]`。DWORD 示例完整占用 D954–D955。CLI 核对现有原生分配、整个字宽、识别到的锁存范围以及保存源码中直接出现的设备地址。只接受普通 VAR_GLOBAL 的 M／D 标量；设备表达式的业务含义、动态间接占用和现场映射仍由调用者判断。

### FX5U Global 普通标量的编辑器地址维护

build599 用 `daily label update --scope global --owner Global --name <标签名> --definition <JSON> --clipboard-policy preserve` 更新一个既有普通标量地址。JSON 仅包含分配字段。例如 `{"分配(软元件/标签)":"D934"}` 为 DWORD 设置 D934–D935。解绑把字段值设为空字符串。支持 BOOL、WORD、INT、DWORD、DINT、REAL。CLI 原生操作单元格并回读整表，不访问剪贴板内容。目标表没有同表手工标量参考地址时，会核对目标的原生类型、声明选择器和当前分配值，已分别实测 BOOL、WORD、INT、DWORD、DINT、REAL 的无参考地址首次绑定。

结果回执区分内存整表回读与 GX 保存。继续按需重新分配、保存关闭和重读，保留 GX 给出的自动地址。遇到部分成功先读目标和整表，再按实际状态继续。文件模式沿用上节的批量事务入口。

### FX5U Global 普通与保持类迁移

独立维护无手工地址的既有 BOOL 或 DINT，保留名称、类型和身份。编辑器用 `daily label update --scope global --owner Global --name <标签名> --definition <JSON>`，JSON 只指定 `{"类":"VAR_GLOBAL_RETAIN"}` 或 `{"类":"VAR_GLOBAL"}`。

build256 支持无手工地址、无初值的 INT／REAL 迁移。build257 增加 WORD／DWORD。已有保持行以及已核验 CPU 配置的首项新增、末项退回和重新迁入均已实测。保持追加沿用 `append-retain-preflight` 与 `append-retain`。新增候选可用 `[{"name":"rSavedLimit","dataType":"REAL","declarationClass":"VAR_GLOBAL_RETAIN","commentZhCN":"保存限值"}]`，每次写入前使用最新工程 SHA。INT 为一字，REAL 为双字，自动地址以 GX 重新分配后回读为准。

build742 的文件入口也接受标量 TIME。候选可用 `[{"name":"tmCycle","expectedType":"TIME","expectedClass":"VAR_GLOBAL","declarationClass":"VAR_GLOBAL_RETAIN"}]`。退回普通类时互换两个类别。带手工 D 地址的 TIME 须先独立解绑。提交后保留行、实例和简中注释，用 GX 重新分配并从保存档核对完整自动字对。

文件模式沿用上面的身份、登记和关闭参数。候选示例为 `[{"name":"bReady","expectedType":"BOOL","expectedClass":"VAR_GLOBAL","declarationClass":"VAR_GLOBAL_RETAIN"}]`。

```powershell
& $gx3 file registered fx5u global migrate-class-preflight @patch
& $gx3 file registered fx5u global migrate-class @patch
```

build216 支持在已验证的 FX5U CPU 参数配置中将普通 BOOL 或 DINT 迁移为 Global 中的首项保持量。没有保持类原生锚点时，其他 CPU 参数配置在文件预检阶段拒绝。两种模式也支持将最后一个保持量迁移回普通。提交后执行 GX 重新分配并复核自动地址。GX 可能因普通和保持区的占用调整而移动其他自动地址。容量确认取自转换结果，现场掉电保持另行验证。
