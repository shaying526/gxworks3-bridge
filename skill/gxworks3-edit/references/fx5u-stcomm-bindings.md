# FX5U `Global.stComm` 批量绑定和单点维护

适用已登记、保存关闭的 FX5U 独立副本：`Global.stComm : ST_AOI_COMM`，唯一直接实例，最多 256 个扁平成员。用目录返回的结构体和 Global 对象 ID，保留既有声明、成员身份和顺序。

在 PowerShell 中设置 `$cli`、`$workspace`、`$project`、`$controller` 和 `$bindingTsv` 的绝对路径。副本和 TSV 都须在工作区内。副本须已登记。

```powershell
$base = @('--workspace', $workspace, '--project', $project, '--gx-controller', $controller, '--json')
function Invoke-GxData([string[]]$argv) {
    $out = & $cli @argv
    $code = $LASTEXITCODE
    $j = $out | ConvertFrom-Json
    if ($code -ne 0 -or !$j.success) { throw ($j.error | ConvertTo-Json -Depth 12) }
    $j.data
}
$status = Invoke-GxData (@('file','registered','status') + $base)
$registered = $base + @('--expected-registration-sha256', $status.registrationSha256)
$catalog = Invoke-GxData (@('file','registered','catalog','list') + $registered)
$struct = @($catalog.labelOwners | Where-Object { $_.kind -eq 'STRUCT' -and $_.name -ceq 'ST_AOI_COMM' })
$global = @($catalog.labelOwners | Where-Object { $_.kind -eq 'GLOBAL' -and $_.name -ceq 'Global' })
if ($struct.Count -ne 1 -or $global.Count -ne 1) { throw '目标身份不唯一' }
$target = $registered + @('--project-closed','true','--structure-id',$struct[0].objectId,
    '--global-id',$global[0].objectId,'--binding-file',$bindingTsv)
function Bind-StComm([string]$action,[string]$sha) {
    Invoke-GxData (@('file','registered','fx5u','struct','bindings',$action) +
        $target + @('--expected-project-sha256',$sha))
}
$preflight = Bind-StComm preflight $catalog.projectSha256
$preflight | ConvertTo-Json -Depth 12
# 核对 rows、issues 和 latchConflicts，再决定是否提交。下面是确认后才执行的步骤。
$write = Bind-StComm apply $preflight.projectSha256
$read = Bind-StComm read $write.projectSha256
# GX 打开、全部转换（重新分配）、保存关闭后，重新取得当前 SHA：
$after = Invoke-GxData (@('file','registered','catalog','list') + $registered)
$saved = Bind-StComm read $after.projectSha256
```

- UTF-8 TSV 包含当前或目标布局的全部成员，必需列为「目标结构体行」「标签名」「数据类型」「GX填写地址」「占用地址」。留空时两列地址均为空。BOOL 用 M。INT／WORD 用单个 D。DINT／DWORD／REAL 用两个连续 D，例如首地址 `D252`、占用 `D252-D253`。
- `preflight` 和 `read` 不写工程。检查逐行 `rows`、`issues` 和 `canApply`；空白指无手工绑定，原生自动分配可保留。已有不同地址、预留行已有手工绑定、宽度或重叠错误不覆盖。相同绑定重放返回 `unchanged`；有变化时输出备份、事务日志及新 SHA。
- `canApply` 仅指文件提交条件。build42 从已证布局的 `CPU.PRM` 读取 `latchRanges` 并对照目标的完整地址范围。`latchConflicts: []` 表示已识别且未发现计划地址冲突。`null` 表示布局未识别。已验证旧范围 M500–M7679、D200–D7999 和 r2 范围 M1500–M7679、D1000–D7999。非空锁存(2)、未证容量和区间形状仍返回未知。GX 转换独立记证。

单点改绑和解绑复用完整 TSV。把目标成员改为新首地址和对应占用范围，或清空该行的两列地址。其他行应与当前手工分配完全一致。写入指定成员前核对 `--expected-address` 给出的旧首地址。使用对应的 `rebind-preflight` 或 `unbind-preflight`，确认 `canApply`、`changes` 和锁存诊断后，传当前 SHA 执行 `rebind` 或 `unbind`。解绑删除手工分配，下一次 GX 重新分配由 GX 生成适用的自动地址。

```powershell
# 此处沿用上例的 $target 参数数组，绑定表已填入期望结果。
$single = $target + @('--member', 'bTestX2', '--expected-address', 'M1499')
$check = Invoke-GxData (@('file','registered','fx5u','struct','bindings','rebind-preflight') +
    $single + @('--expected-project-sha256', $catalog.projectSha256))
# 审核 $check 后使用 rebind，或用 unbind-preflight / unbind 处理清空地址的候选。
```

## 插入两个带手工绑定的 DWORD（build43）

先用旧 102 行表执行 `read`。另备 104 行目标 TSV，把两个 DWORD 放在第 61、62 行，原第 61–102 行后移两行，保留其地址。两条地址必须通过已识别的 D 锁存区和地址占用检查。定义 JSON 为两个对象组成的数组，按目标行顺序提供 `name`、`dataType`、`comment`。注释写入原生简中列 16。

```json
[
  {"name":"dwCaptureNoticeBoardId","dataType":"DWORD","comment":"最新一次采集预告对应的板号，低字在前"},
  {"name":"dwCaptureNoticeSeq","dataType":"DWORD","comment":"每次发布采集预告时递增的事件号，低字在前"}
]
```

```powershell
# 此处让上例 $target 中的 --binding-file 指向 104 行目标 TSV。
$definition = @('--definition-file', $definitionJson)
$sha = @('--expected-project-sha256', $catalog.projectSha256)
$check = Invoke-GxData (@('file','registered','fx5u','struct','bindings','insert-preflight') + $target + $definition + $sha)
# 核对 canApply、changes=2、地址和完整行序后执行一次。
$written = Invoke-GxData (@('file','registered','fx5u','struct','bindings','insert') + $target + $definition + $sha)
$read = Bind-StComm read $written.projectSha256
```

一次 `insert` 同时发布声明、实例和绑定，返回备份与事务日志。普通 `struct append` 仍适用于原 BOOL 路径。GX 保存关闭后使用当前 SHA 和 104 行 TSV 再次回读。

## 按名插入及批量迁址（build44）

沿用本页的登记副本、对象 ID 和 SHA 参数。每次预检前更新 `$catalog` 和 `$target` 中的目标 TSV。

1. `insert-after-preflight` / `insert-after` 接受 `--after-member` 和 `--definition-file`。定义 JSON 沿用上一节的三字段，每批 1–32 个 BOOL、WORD、DWORD、INT 或 DINT。完整目标 TSV 按顺序列出锚点、紧随的新增成员和其余成员。新地址可留空。保留所有旧成员的相对顺序和旧绑定。预检查看 `insertedMembers` 和 `changes`，后者只数新手工地址。
2. `batch-preflight` / `batch` 使用完整目标 TSV 和旧地址 JSON。对每个要变化的成员给出 `member`、`expectedAddress`。改绑或解绑填写旧手工首地址。自 build785 起，首次绑定使用显式 `"expectedAddress": null`，并在目标 TSV 写入新地址。原先只有 GX 自动地址的成员也可首次手工绑定。改绑同样填写最终首地址与完整范围，解绑则两列留空。可同批将解绑释放的地址交给原先未手工绑定的成员。旧地址不符、其他成员地址改变或最终占用重叠会拒绝整批提交。
3. 新设或迁入的地址须落在可识别锁存范围外，声明类须为普通 `VAR_GLOBAL`。解绑沿用现有手工地址核对。

```json
[
  {"member":"dwCaptureNoticeBoardId","expectedAddress":"D322"},
  {"member":"dwBridgeBatchSwap","expectedAddress":"D328"},
  {"member":"wBridgeBatchStatus","expectedAddress":"D326"}
]
```

```powershell
$common = @('file','registered','fx5u','struct','bindings')
$sha = @('--expected-project-sha256', $catalog.projectSha256)
# 插入时，让 $target 的 --binding-file 指向插入后的完整 TSV。
$add = @('--after-member','bTestBypassHeartbeat','--definition-file',$newMembersJson)
$insertCheck = Invoke-GxData ($common + @('insert-after-preflight') + $target + $sha + $add)
# 审核 canApply 后使用 insert-after。GX 保存关闭后重新取得当前 SHA。
# 迁址时，让 $target 的 --binding-file 指向最终地址 TSV，再更新 $sha。
$changes = @('--definition-file',$oldAddressesJson)
$batchCheck = Invoke-GxData ($common + @('batch-preflight') + $target + $sha + $changes)
# 审核 canApply 和逐项范围后使用 batch。用最终 TSV 执行 read。
```

## 已绑定成员改型及删除（build45）

在同一已登记、关闭的单实例范围内，`retype-member-preflight` / `retype-member` 和 `delete-member-preflight` / `delete-member` 使用当前完整 TSV。传 `--member`、`--expected-type` 和 `--expected-address` 绑定原记录。改型再传 `--data-type`，支持普通 `VAR_GLOBAL` 下 WORD、INT、DWORD、DINT 之间变化，并保留 D 首地址。删除会移除已核对的手工绑定和该成员的定义及实例记录。

CLI 对保存的 ST 和可识别梯形图文本做保守匹配，检查成员、整个 `stComm` 或受影响的直接地址，同时核对原生关联及双字占用。存在匹配、布局未知或第二字重叠会拒绝发布。动态地址、外部协议和间接使用由调用侧核对。预检在暂存库验证，并返回预计的完整成员清单。

```powershell
$common = @('file','registered','fx5u','struct','bindings')
$sha = @('--expected-project-sha256', $catalog.projectSha256)
# $target 中 --binding-file 指向工程当前的完整 TSV。
$edit = @('--member','wBridgeBatchStatus','--expected-type','WORD','--expected-address','D326','--data-type','DWORD')
$check = Invoke-GxData ($common + @('retype-member-preflight') + $target + $sha + $edit)
# 审核返回的 D326-D327 后，用 retype-member 提交一次。
# 删除使用 delete-member-preflight / delete-member，并省去 --data-type。
# 提交后更新 TSV 中的类型、占用或成员行序，再按返回 SHA 执行 read。
```

## 已绑定成员更名（build50）

在上述登记和实例范围内，`rename-member-preflight` 和 `rename-member` 使用当前完整绑定 TSV。核对旧名称、数据类型和手工首地址，`--new-name` 提供新的唯一名称。提交保留 RowID、InstanceID、行序、简中注释和完整地址。已保存源码中的疑似引用会拒绝更名。

```powershell
$common = @('file','registered','fx5u','struct','bindings')
$sha = @('--expected-project-sha256', $catalog.projectSha256)
$edit = @('--member','wBridgeBatchStatus','--expected-type','DWORD','--expected-address','D326','--new-name','dwBridgeStatusRenamed')
$check = Invoke-GxData ($common + @('rename-member-preflight') + $target + $sha + $edit)
# 审核 canApply 后以同一 SHA 使用 rename-member 提交一次。
# 将 TSV 对应标签名改成新名称，再用最新项目 SHA 执行 read。
```

## 结构元素数组字组地址（build282）

适用于已登记 FX5U 的普通 `ARRAY [1..2] OF ST_CC`。只读操作、预检及提交都要求工程关闭、登记和当前 SHA，此外从当前目录取得 Global 对象 ID、结构类型 ID 及目标 Global 行 ID。

- `file registered fx5u global array-device-read` 使用只包含 `name`、`rowId`、`typeObjectId` 的 JSON。
- `array-device-preflight`、`array-device-bind` 使用同一份候选，另提供 `expected` 和 `binding`。下面为实测改绑例子。新绑时 `expected` 使用空地址与偏置 0，解绑时对 `binding` 使用该组合。

```json
{
  "name": "aBridgeGlobalCyl",
  "rowId": 34,
  "typeObjectId": "02d68b33666b1531",
  "expected": {"address": "D800", "wordOffset": 40},
  "binding": {"address": "D880", "wordOffset": 36}
}
```

```powershell
$argsCommon = @('--workspace',$work,'--project',$project,'--gx-controller',$controller,
  '--object-id',$globalId,'--expected-registration-sha256',$registrationSha,
  '--expected-project-sha256',$projectSha,'--project-closed','true','--json')
& $gx3 file registered fx5u global array-device-preflight @argsCommon --definition-file $plan
& $gx3 file registered fx5u global array-device-bind @argsCommon --definition-file $plan
```

提交后及 GX 保存关闭后，用最新工程 SHA 和只读候选执行 `array-device-read`。确认 `change.after.binding`、七个字成员及投影地址。重复提交时以当前值同时填旧、新，结果为 `unchanged` 时无写入。

### 合并设置字组和位组（build284）

`expectedBits` 和 `bitBinding` 分别指定现有及目标 M 位首地址与 `bitOffset`。空地址和偏置 0 表示无手工位组。只维护位组时省略两个字组字段。两组都需维护时在同一份候选中合并两对字段。命令名、工程身份和 SHA 参数沿用本节。以下为两组都从自动分配开始的示例。

```json
{
  "name": "aBridgeGlobalCyl",
  "rowId": 34,
  "typeObjectId": "02d68b33666b1531",
  "expected": {"address": "", "wordOffset": 0},
  "binding": {"address": "D800", "wordOffset": 40},
  "expectedBits": {"address": "", "bitOffset": 0},
  "bitBinding": {"address": "M1320", "bitOffset": 20}
}
```

确认 `change.after.bitBinding` 和两索引共 24 个 BOOL 地址，按 12 位宽度及偏置核对占用。配置保留 D 字组时也核对 `binding` 和 `wordMembers`。实测仅覆盖普通 `ARRAY [1..2] OF ST_CC` 和 M 位首地址。

### 普通二维结构数组（文件 build285、编辑器 build291）

同一份候选 JSON 和命令可识别已取证的普通 `ARRAY [1..2,4..5] OF ST_AxisInput`。从目录读取该工程的对象 ID 和行 ID。回读 `change.after.indexes` 顺序为 `[1,4]`、`[1,5]`、`[2,4]`、`[2,5]`，各成员的 `elementAddresses` 与之对齐。保留 `firstElement` 和 `secondElement` 供既有调用。示例字组 `D800`、`wordOffset: 20`，位组 `M1320`、`bitOffset: 8`。第四元素中 `MoveAbsoluteDeceleration` 占 `D874–D875`，`MoveAbsoluteExecute` 占 `M1347`。同一登记副本两种模式均验证了新绑、位组改绑和解绑；六轮 GX 重新分配均 0 错误、0 警告，保存重开后按磁盘逐项回读。编辑器保留剪贴板，写后回读通过后单独转换和保存。

### 普通三维和保持结构数组保存档回读候选（build286）

`array-device-read` 增加根自动地址 `change.after.automaticParentAddress` 和声明类别 `change.after.declarationClass`。四个已核对过的保存档布局为普通或保持 `ARRAY [1..2,4..5,7..8] OF ST_CC`、保持 `ARRAY [1..3] OF ST_CC` 及保持 `ARRAY [1..2,3..5] OF ST_AxisInput`。各成员的 `elementAddresses` 表示手工地址，无手工组时留空。保持一维的手工维护见 build293，保持二维／三维见 build294。普通三维的手工维护续验见 build292。

### 编辑器自动分配检查的嵌套回执（build287）

编辑器执行已支持的结构数组改界、迁移类别或删除前，核对既有原生自动分配。回执 `arrayAssignments.allocations` 逐项返回 `path` 和 `address`，例如 `aBridgeGlobalNested[1].Readings[1,5].Scale`。如果两个叶子地址相同，报 `DailyGlobalArrayAssignmentUnverified` 并在提交前停止。该字段来自已有编辑器预检，不是新增的手工绑定入口。已离线核对四种真实原生 XML。

### 文件模式嵌套自动分配回读（build288）

`file registered fx5u global array-device-read` 复用 `name`、`rowId`、`typeObjectId`。闭合并保存的普通 `ARRAY [1..2]` 或 `[1..3] OF BridgeMultiArrayShape` 已按原生保存档验证，输出 `automaticAllocations`（完整路径、原生自动地址、定义 RowID、GX 共享 `projectionInstanceId`）。共享 ID 不表示每个索引有单独的分配记录。普通 `[1..2]` 另可回读已取证的 M 根位组（位偏置 16）：`manualAllocations` 返回 14 个手工位路径，`automaticAllocations` 返回 40 个自动地址；待转换与已转换档分别识别。build299 文件模式支持其中普通 `[1..2]` 的 M 根位组写入，仍需按登记副本和最新 SHA 使用。另一 Global 标签绑定时，已核对的嵌套 M 位组按实际索引和成员占用检查；空位的预检结果不能当作已提交。普通二维 `ST_AxisInput` 字／位组新绑、改绑与解绑已完成文件模式 GX 保存重开验收；编辑器二维生命周期见上节。


### 普通三维结构数组（build292）

### FX5U 保持型嵌套数组与普通实例共用类型

build775 用同一五成员外层、四成员三维内层的结构定义验证普通与保持实例共存。保持实例使用实际类型对象 ID、独立 RowID 和 `expectedClass: VAR_GLOBAL_RETAIN`。实测外层 `[4..6]`。组维护使用既有文件 `array-device-preflight/array-device-bind` 或编辑器 `array-devices-preflight/array-devices-apply`，提交一个组后由 GX 重新分配并保存重开。

按全部元素的完整范围检查锁存边界。实测 D 每段 63 字、偏置 64，M 每段 14 位、偏置 16。核对其余组地址及普通实例的身份和自动分配。工程当前指纹和登记 SHA 以实际回读为准。

同一布局仅有自动分配时，已在两种模式验证普通、保持双向切换。文件模式用 `global structure-preflight/structure` 的 `migrate-class`，编辑器用 `daily label update --scope global`，在定义中仅提交「类」。先核对当前类别、名称、行与实际结构类型，保存重开后再回读实际类别、自动分配身份及同类型其他实例。已有手工分配的目标须先走绑定核对，两种类别迁移入口都会在写前拒绝。

### FX5U 普通型嵌套数组按原生对象身份分配

build773 支持已核验的普通五成员外层、四成员内层布局使用工程实际类型和成员名。实测外层 `[4..6]`，内层 `[1..2,5..7,0..1]`。从目录取外层结构体对象 ID，从 Global 声明取实例行 ID。内层结构体由已保存的结构关系解析。候选的 `typeObjectId` 使用外层结构体，`expectedClass` 使用 `VAR_GLOBAL`。先核对 `array-device-read` 返回的完整成员路径，再提交或在编辑器中使用 `array-devices-preflight/array-devices-apply`。

两种模式每次修改一个组，D 每段 63 字、步距 64，M 每段 14 位、步距 16。每步检查完整占用和另一组地址，GX 重新分配并保存重开后，再读取下一次使用的工程指纹。

### FX5U 普通型嵌套数组的非 1 起始外层索引

build772 实测普通型 `BridgeThreeAxisShape` 的外层 `[0..1]`、`[4..6]`，内层 `Readings[1..2,5..7,0..1]`。使用现有组命令，每次提交一个组。明确 `expectedClass: VAR_GLOBAL`，提供实际 Global 和结构类型对象 ID、RowID、保存档 SHA 与旧组值。编辑器还需准确 GX PID。提交前先只读回查 `indexes` 和全部路径。

普通类每段完整区域均须避开 CPU 锁存区。D 每段 63 字，组偏置 64。M 每段 14 位，组偏置 16。首元素取所提供的首址，实际索引仍按工程定义回读。检查第三段的末字或末位以及双字完整占用。每组修改后执行 GX 重新分配和保存重开，核对本组与另一组地址。

### FX5U 保持型嵌套数组的非 1 起始外层索引

build771 用 GX 1.128J 实测保持型五成员 `BridgeThreeAxisShape`，内层 `Readings[1..2,5..7,0..1]`，外层 `[0..1]` 和 `[4..6]`。通过 `array-device-read` 取得真实索引、当前 D/M 首址及完整路径。每次提交一个组。文件模式用 `array-device-preflight/array-device-bind`。编辑器用 `array-devices-preflight/array-devices-apply`，使用同一候选和准确 GX PID。继续提供真实 Global 及类型 ID、RowID、保存 SHA 和实际旧值。

首元素使用候选的首址。外层索引 0 或 4 本身不参与地址偏移。每递进一个元素，D 首址增加 64 字，M 首址增加 16 位。D 每段检查 63 字，M 每段检查 14 位。保留原索引、注释和另一组，GX 重新分配、保存关闭后完整回读。仅 M 或全自动档须记录原生容量提示。

### FX5U 保持型三外层元素的嵌套数组 D/M 组

build770 支持已登记 GX 1.128J 正式格式的限定布局 `ARRAY [1..3] OF BridgeThreeAxisShape`，外层为已取证五成员，其 `Readings` 内层为 `[1..2,5..7,0..1]`。使用本节已有 `array-device-read/array-device-preflight/array-device-bind`。D 字组使用 `expected`、`binding` 和 `wordOffset: 64`，每段含 63 字。M 使用 `expectedBits`、`bitBinding` 和 `bitOffset: 16`，每段含 14 位。每次提供精确旧值、实际对象 ID、RowID、最新工程及登记 SHA，同时提供 `expectedClass: VAR_GLOBAL_RETAIN`。首绑或解除时以空地址搭配零偏置表达。每次只提交一个组，经 GX 重新分配并保存关档后回读全部 156 路，再处理其余组。

编辑器用 `daily label array-devices-preflight` 与 `daily label array-devices-apply`，使用同一候选和真实 GX PID。保留剪贴板并核对原生 XML。每个预定范围的首末地址均在保持区内才可执行。样本在全部自动分配或仅有 M 组时应以 GX 实际容量提示和转换结果验收。

普通 `ARRAY [1..2,4..5,7..8] OF ST_CC` 复用 `array-device-read/array-device-preflight/array-device-bind`，候选格式和安全检查不变。字组每个索引占 31 字，位组每个索引占 12 位；示例 D600／偏置 32、M1280／偏置 16 的第 8 个索引 `[2,5,8]` 占 D824–D854、M1392–M1403。用最新目录 ID 和 SHA，按 `indexes` 核对每个成员的 `elementAddresses`。文件和编辑器均已验证，编辑器复用 `daily label array-devices-preflight/array-devices-apply`，写后完整回读还须另行转换、保存。 保持一维见 build293，保持二维／三维见 build294；普通嵌套 M 根位组见 build299；D 字内位的已验范围见 build296。


### 保持一维结构数组（build293）

FX5U 保存档为 `VAR_GLOBAL_RETAIN ARRAY [1..3] OF ST_CC` 时，可通过 `file registered fx5u global array-device-read/array-device-preflight/array-device-bind` 使用同一候选核对 D 字组和 M 位组。候选必须显式带 `expectedClass: "VAR_GLOBAL_RETAIN"` 才能写入。示例（对象 ID、RowID 和工程 SHA 按当前目录和保存档核对）：

```json
{
  "name": "aBridgeRetainCyl",
  "rowId": 34,
  "typeObjectId": "02d68b33666b1531",
  "expectedClass": "VAR_GLOBAL_RETAIN",
  "expected": {"address": "", "wordOffset": 0},
  "binding": {"address": "D1100", "wordOffset": 32},
  "expectedBits": {"address": "", "bitOffset": 0},
  "bitBinding": {"address": "M1550", "bitOffset": 16}
}
```

每索引占 31 个 D 字及 12 个 M 位；每个实际区段及双字尾字必须落在已确认的 CPU 锁存区内。可只带一组新旧绑定；将该组的新地址置为空、偏置为 0 表示解绑。
编辑器模式使用 `daily label array-devices-preflight/array-devices-apply` 原生设置及即时回读，保存重开为单独验收阶段。两种模式均已验证合并新绑和位组改绑／解绑。


### 保持二维和三维结构数组（build294）

沿用保持一维的 `expectedClass`、新旧地址、对象 ID 及 SHA 检查。只开放两种已核对的布局：保持 `ARRAY [1..2,3..5] OF ST_AxisInput` 与保持 `ARRAY [1..2,4..5,7..8] OF ST_CC`。二维示例为 D1100／字偏置 20、M1550／位偏置 8，每索引 17 字、4 位；三维示例为 D1100／字偏置 32、M1550／位偏置 16，每索引 31 字、12 位。两者的内层轴先递增，按 `indexes` 和对应 `elementAddresses` 核对全部成员。示例地址只能在当前预检确认 CPU 锁存和占用后使用。

两种模式均验证了新绑 D 和 M 两组、单独改绑 M 组、单独解绑 M 组，以及转换并保存重开后的回读。
 ·

普通 `ARRAY [1..2,4..5,7..8] OF ST_CC` 若已在 GX 手工分配为 `Dn.0`、位偏置 16，build295 可用 `array-device-read` 读取每个索引的 12 个 BOOL 位地址（后缀 `0`–`B`）。build295 的 `array-device-preflight/array-device-bind` 当时未开放该布局写入；双模式的新范围见下节。

### 普通三维 ST_CC 的 D 字内位（build296）

文件模式继续使用 `fx5u global array-device-preflight/array-device-bind`，编辑器模式使用 `daily label array-devices-preflight/array-devices-apply`；候选沿用 `bitGroup`。对普通 `ARRAY [1..2,4..5,7..8] OF ST_CC`，位组可使用 `Dn.0` 或 `Dn.4`，`offset` 为 16。填写准确的旧首地址和旧偏置；解绑将新首地址设为空，偏置设为 0。示例为 `D700.0`／16 → `D720.4`／16 → 空／0，使用前仍要核对当前工程指纹、自动字组及占用。先读再预检，避免依赖示例项目的地址。

在已验布局下，每个索引有 12 个 BOOL 位；读回核对 8 个索引、96 个位置。预检把每个触及的整 D 字视为占用，包括候选重叠及其他手工双字的尾字。字组必须保持自动，不支持把 M 位组直接改成 D 字内位组、用其他起始位和偏置或在嵌套类型中写入。两种模式的三步均已在隔离副本通过 GX 重新分配和保存重开。

### 普通嵌套结构数组 M 根位组的文件维护（build299）

已验范围 `VAR_GLOBAL` 的 `ARRAY [1..2] OF BridgeMultiArrayShape`，使用 `file registered fx5u global array-device-preflight`、`array-device-bind`、`array-device-read` 与本页的登记参数。候选仅提交 `expectedBits` / `bitBinding`，例如 `{"address":"M1280","bitOffset":16}` 改为 `{"address":"M1320","bitOffset":16}`；解绑的目标为 `{"address":"","bitOffset":0}`。两组各占 7 个 M 位，起始地址相差 16。先读原头、偏置和两组路径，再预检、提交和回读；待转换解绑回执中的 `unallocatedAllocations` 不是手工地址。GX 重新分配并保存关闭后再按最新 SHA 核对。build300 已补齐相同范围的编辑器写入。不可把本结论套到嵌套字组、D 字内位、独立叶子或其他布局。

### 普通嵌套结构数组 M 根位组的编辑器维护（build300）

与 build299 文件入口使用相同候选。GX 中准确的登记副本必须打开。build300 要求 Global「扩展显示」可见；build301 对已核对的中文 192 DPI 界面可自动展开，已显示时直接使用。无法核对的布局在工程写前拒绝。以实际 PID、控制器和最新保存 SHA 运行 `daily label array-devices-preflight`，再对同一候选运行 `daily label array-devices-apply`。两条命令都传 `--workspace`、`--project`、`--pid`、`--gx-controller`、`--object-id`、`--definition`、`--expected-project-sha256`、`--clipboard-policy preserve`。GX 原生回执在保存前核对两层索引和 54 个地址或待分配路径，并检查剪贴板。写入后另做 GX 重新分配、保存关闭、重开回读。若得到 `partial=true`，先核对草稿和磁盘，不重新提交候选。

### 普通嵌套独立 D 根字组文件回读（build302）

`file registered fx5u global array-device-read` 可读取 `VAR_GLOBAL ARRAY [1..2] OF BridgeMultiArrayShape` 的独立 D 根字组（偏置 64，M 位组保持自动）。使用已登记副本和最新保存 SHA。`binding` 返回 D 首地址和字偏置，`manualAllocations` 返回 40 个手工地址，`automaticAllocations` 返回 14 个自动位地址，`conversionPending` 区分是否已完成重新分配。两段各有 33 个 D 字，须计入双字尾字。build302 仅验独立 D 回读。后续文件写入和混合回读见下节。

### 普通嵌套 D 初绑与补绑 M（build304）

使用同一 `array-device-preflight`、`array-device-bind` 与 `array-device-read`，均传入当前登记 SHA、工程 SHA、Global 对象 ID 和候选的 `name`、`rowId`、`typeObjectId`。全自动基线的第一轮候选传 `"expected":{"address":"","wordOffset":0}`、`"binding":{"address":"D600","wordOffset":64}`。回读后在 GX 重新分配并保存关闭。使用最新工程 SHA 执行第二轮，候选仅传 `"expectedBits":{"address":"","bitOffset":0}`、`"bitBinding":{"address":"M1280","bitOffset":16}`。D 两段各占 33 字，M 两段各占 7 位。混合状态完整回读应有 54 个手工路径。两个组同批仍受门禁限制。已转换的混合组可按次改绑或解绑 D 或 M。

build306 的编辑器入口为 `daily label array-devices-preflight`、`daily label array-devices-apply`，使用相同候选，参数为 `--pid`、`--object-id`、`--definition`、`--expected-project-sha256`，保留默认 `--clipboard-policy preserve`。在已保存的对应 GX 实例运行。会读取并核对同一 Global 根上的另一个组，且不会自动保存。用 `editor validation-step` 重分配、保存关闭后再更新 SHA，执行下一组。

### 普通嵌套独立 D 字组改绑（build307）

M 保持自动且已 GX 转换保存时，两种模式沿用同一入口，候选可指定 `"expected":{"address":"D600","wordOffset":64}` 和 `"binding":{"address":"D720","wordOffset":64}`。写前核对两个 33 字区间，写后对比 40 个手工 D 首地址及 14 个保留的自动位路径。GX 重新分配并保存关闭后，用最新工程 SHA 回读。

build308 支持在同一已验证布局解绑普通独立 D 字组。保持准确的 `expected`，目标传 `"binding":{"address":"","wordOffset":0}`。即时核对 40 条 `unallocatedAllocations` 和 14 条 `automaticAllocations`，GX 重新分配、保存关闭后应只剩 54 条自动分配。

build309 已验混合组中保留 D 后改绑 M，两种模式沿用位组候选。例如 `"expectedBits":{"address":"M1280","bitOffset":16}`、`"bitBinding":{"address":"M1320","bitOffset":16}`。需要已转换并保存。先核对 40 路保留的 D 和 14 路新 M，重新分配并保存关闭后用最新 SHA 读取 54 路手工地址。

build310 的混合组 D 改绑沿用独立 D 改绑的候选。预检核对两段 33 字区间。写后和重新分配保存后对比 40 路新 D、14 路原 M，保持相同布局和根身份。

build311 的混合组解绑继续传准确的旧值。文件与编辑器模式均用空地址、偏置 0 表示目标解绑。核对另一组保持手工地址以及释放组等候重新分配。GX 重新分配保存后，应只增加释放组的对应 40 或 14 条自动路径。

build312 也支持相反顺序。在已保存转换的 M-only 工程中，保留当前 M，按同一候选用空地址及偏置 0 作为 D 的旧值，再指定 D 首地址和偏置 64。即时核对原 M 和新 D，重新分配并保存关闭后再按最新 SHA 核对 54 路手工地址。两组分别提交，每一笔后先转换保存。

### 保持型嵌套结构数组设备组（build625）

适用于已登记副本中已转换的 `VAR_GLOBAL_RETAIN ARRAY [1..2] OF BridgeMultiArrayShape`，内层为已取证的二维派生结构数组。使用该副本当前的 Global 行 ID、结构类型 ID、项目 SHA 和登记 SHA。文件只读另支持已转换的三外层元素。只读 JSON 使用 `name`、`rowId`、`typeObjectId` 和 `expectedClass`。工程关闭传 `--project-closed true`，GX 占用时使用 `--saved-archive true` 读保存档。

```json
{
  "name": "aBridgeGlobalNested",
  "rowId": 29,
  "typeObjectId": "cc839bd6917c1fc1",
  "expectedClass": "VAR_GLOBAL_RETAIN",
  "expectedBits": {"address": "", "bitOffset": 0},
  "bitBinding": {"address": "M2500", "bitOffset": 16}
}
```

按现有范围预检地址，每次只提交一组。先用上面的 M 位组候选。完成原生重新分配与保存，回读确认第一组后刷新工程 SHA，保留身份字段，将两个位组字段替换为 `"expected": {"address": "", "wordOffset": 0}` 和 `"binding": {"address": "D2400", "wordOffset": 64}` 以补充 D 字组。示例中的身份和地址取自独立副本。

- 文件模式使用 `file registered fx5u global array-device-preflight` 和 `array-device-bind`，按本参考前述文件命令传入 `--definition-file`。转换和保存后执行 `array-device-read` 完整回读。
- 编辑器模式使用 `daily label array-devices-preflight` 和 `array-devices-apply`，传入 `--workspace`、`--project`、`--pid`、`--gx-controller`、Global `--object-id`、`--definition` 和 `--expected-project-sha256`，使用默认 `--clipboard-policy preserve`。随后分别转换、保存与重开。
- 保存重开后核对全部 54 个手工叶子、双字完整占用和原有非目标绑定。build625 的改绑和解绑范围见下节。两元素先 D 自 build627 起按下节执行，三元素写入见 build628。

### 保持型双组改绑及解绑（build626）

以已转换且同时有手工 D/M 组的两外层元素为起点，改绑可分别提交 D 或 M，沿用 `wordOffset: 64` 或 `bitOffset: 16`。省略另一组的字段以保留原地址。每轮先预检、提交一次、回读，再用 GX 重新分配、保存并刷新工程 SHA。解绑先提交 D 组、再提交 M 组，新地址填写空字符串，偏置填写 0。每步仍填写精确旧地址和旧偏置。清 D 后核对 14 个手工 M 叶子和 40 个自动叶子，清 M 后核对 54 个自动叶子。

### 保持型单组及反向维护（build627）

两外层元素的保持型嵌套布局可先绑定 D 或 M，也可在已转换的单组状态改绑该组、补另一组或解绑。字组使用 `wordOffset: 64`，位组使用 `bitOffset: 16`。目标为空组时在 `binding` 或 `bitBinding` 写入空地址及偏置 0。沿用前两节文件和编辑器入口，逐步使用实际已保存工程的 SHA、原地址和偏置，一次提交一组，重新分配、保存后刷新再提交下一步。保存重开可区分手工及自动地址、对象身份与完整地址跨度。

### 保持型三外层元素设备组（build628）

已登记、已转换的 `VAR_GLOBAL_RETAIN ARRAY [1..3] OF BridgeMultiArrayShape` 可使用同一文件或编辑器入口。先以 `expectedBits: {"address":"","bitOffset":0}` 新绑 M，偏置 16。重新分配、保存、回读并更新 SHA 后，再以 `expected: {"address":"","wordOffset":0}` 补 D，偏置 64。两个阶段分别回读 21 个手工叶子和 81 个手工叶子。以第三个实际索引核对末位和双字末字，沿用准确 Global 行号、对象 ID 与保持类。build628 的三元素新绑适用此顺序。build629 支持下节的完整单组维护。

### 保持型三外层元素改绑及解绑（build629）

已登记、已转换的 `VAR_GLOBAL_RETAIN ARRAY [1..3] OF BridgeMultiArrayShape` 可先绑任一组。沿用上一节文件和编辑器命令、准确 Global 行号及对象 ID。每次提交一组，D 偏置 64，M 偏置 16。改绑填准确旧地址和新地址，清除该组时在目标字段填空地址和偏置 0。保留另一组并逐步重新分配、保存、刷新工程 SHA，再做下一步。两种清除顺序均应回读 81 个自动分配叶子。

### 普通型三外层元素设备组（build630）

已登记、已转换的 `VAR_GLOBAL ARRAY [1..3] OF BridgeMultiArrayShape` 沿用文件 `array-device-preflight/array-device-bind` 与编辑器 `daily label array-devices-preflight/array-devices-apply`。设置 `expectedClass: VAR_GLOBAL`，使用当前行号、对象 ID 和 SHA。每次提交一组，D 偏置 64，M 偏置 16。可先绑任一组，保留另一组时可改绑或清除，清除目标填空地址及偏置 0。每步重新分配、保存及回读后再提交下一步。写入范围以三个索引和普通类锁存检查为准。


## 清除已保存的结构体数组重叠 M 位组

build668 适用于已验的普通 `ARRAY [1..2] OF BridgeThreeAxisShape` 五成员混合 D/M 布局。先用 `array-device-read` 确认当前 SHA、类型、行号、旧 M 首址、偏置与 `overlappingPaths`。显式候选示例如下，标识与地址以本次回读为准。

```json
{
  "name": "aDeepHostProbe",
  "rowId": 28,
  "typeObjectId": "d0e333b5f10b0968",
  "expectedClass": "VAR_GLOBAL",
  "expectedBits": {"address": "M1200", "bitOffset": 16},
  "bitBinding": {"address": "", "bitOffset": 0},
  "clearOverlappingBits": true
}
```

文件模式先执行 `file registered fx5u global array-device-preflight`，再以同一候选执行 `array-device-bind`。沿用本页的工作区、工程、登记与工程 SHA 及关闭参数。编辑器使用 `daily label array-devices-preflight` 和 `array-devices-apply`，传同一候选和准确 GX PID，默认保护剪贴板。保存的 ST 或可识别梯形图直接引用受影响地址时，预检阻止提交。

写后回读保留 76 条手工 D，报告 26 路暂待分配和 24 路唯一的临时自动位。执行 GX 全部转换（重新分配）并保存关闭后，用最新 SHA 和普通只读候选再次执行 `array-device-read`，核对 50 路自动位唯一。清除会移除原手工 M 地址。本入口用于消除已有重叠，旧 M 地址保址追加仍待原生证据。

## 迁移已重叠的结构体数组手工 M 位组

build669 增加显式迁移。沿用上一节的五成员布局、对象核对和命令。输入 `rebindOverlappingBits: true`，给出已有重叠的 `expectedBits` 和经审核的 `bitBinding`，偏置分别为 16 和 32。例如，`"expectedBits": {"address": "M1200", "bitOffset": 16}`，`"bitBinding": {"address": "M1280", "bitOffset": 32}`。迁移时省略 `clearOverlappingBits`、`expected` 和 `binding`。

预检回执列出原重叠和目标逐路径地址，核对两个外层元素的完整占用、锁存区和保存引用。文件模式提交一次，返回备份和事务日志。编辑器在同一未保存会话中清除并重设目标位组，核对中间态与最终原生 XML。结果部分成功或状态不明时，保留已返回的现场记录并回读当前 GX 与磁盘状态。

全部转换（重新分配）、保存关闭及回读后，核对 50 条手工 M 地址唯一和原有 76 条 D 路径一致。迁移会使用调用方选定的新地址。按原地址追加内层成员仍待验证。

## 在已绑定三维宿主外层追加 BOOL 并保留地址

build670 适用于已转换的普通 `ARRAY [1..2] OF BridgeThreeAxisShape`，外层和内层均为已验的四成员布局，D 和 M 两组已完整手工绑定。先以 Global 和结构体对象 ID 回读现有声明和 `array-device-read` 的 102 条路径。两段 M 分配均须有可用尾位。

使用同一候选，例如 `{"name":"bNewTail","dataType":"BOOL","commentZhCn":"附加状态","preserveBindings":true}`。目标结构体为 `BridgeThreeAxisShape`。文件模式先运行 `file registered fx5u struct append-local-preflight`，用同一工程 SHA、登记 SHA、对象 ID 和候选执行 `append-local`。编辑器运行 `daily structure append --name BridgeThreeAxisShape --gx-controller <DLL> --pid <PID> --definition <JSON> --clipboard-policy preserve`。编辑器在同一未保存会话重设原两组，并回读新增声明和所有分配。

保存、GX 全部转换（重新分配）及重开后，使用新 SHA 回读目标结构体与 104 条分配。两条新增地址各使用本组偏置 13 的位，其余地址逐条一致。内层追加的保址条件独立跟踪。

### 仅有 M 手工组时追加内层 INT

build685 覆盖已转换的普通两元素三维宿主，内层为原四行 `BridgeDepAlias`，现有 M 组偏置为 16，D 组为空。候选示例为 `{"name":"BridgeExtraWords","dataType":"INT","commentZhCn":"内层追加字","preserveBindings":true}`。

文件模式在已登记关闭副本，以内层结构名、对象 ID、最新工程和登记 SHA 执行 `file registered fx5u struct append-local-preflight`，复核后用同一候选执行 `append-local`。编辑器使用 `daily structure append --name BridgeDepAlias --definition <JSON> --gx-controller <DLL> --pid <PID> --clipboard-policy preserve`，同一会话回读并恢复原 M 组。

待转换档中新增 24 条待分配路径。GX 重新分配、保存关闭并重开后，用 `array-device-read` 和结构声明目录核对新旧路径及简中注释。已有 26 条手工 M 和 76 条自动字应逐项一致。双组布局内层追加 BOOL 仍受步距限制。

### 内层新增 INT 后的 M 组改绑和解绑

build686 支持保持原外层四行、内层五行的普通三维结构数组，从已转换的 M-only 档改绑或解绑现有 M 组。文件用 `file registered fx5u global array-device-preflight/array-device-bind`，编辑器用 `daily label array-devices-preflight/array-devices-apply --clipboard-policy preserve`。用实际读取的 Global 表 ID、实例行号、宿主类型 ID 与当前工程 SHA，文件模式另传登记 SHA。候选提供 `expectedBits` 与 `bitBinding`，例如旧 `{"address":"M1200","bitOffset":16}` 和新 `{"address":"M1280","bitOffset":16}`。解绑将新值设为 `{"address":"","bitOffset":0}`。

改绑的 100 条自动字地址保持一致。解绑后的待转换档显示 26 条未分配位及原 100 条自动字。GX 重新分配生成 126 条自动路径，实测有 98 条原自动字改变地址。用最新保存 SHA 运行 `array-device-read`，按完整成员路径复核地址与投影身份。

build687 允许从同一布局的已转换全自动档首次绑定一组，沿用上述文件或编辑器命令。先确认工程及对象身份，并核对 D、M 两组均为空。绑定 M 时 `expectedBits` 为 `{"address":"","bitOffset":0}`，`bitBinding` 示例为 `{"address":"M1280","bitOffset":16}`，每个外层元素占 13 位。绑定 D 时 `expected` 为 `{"address":"","wordOffset":0}`，`binding` 示例为 `{"address":"D600","wordOffset":96}`，每个外层元素占 75 字。D 范围含双字的第二个字。转换前后分别核对 126 条路径，另一个未绑定组的自动地址按 GX 重新分配结果确认。

build688 扩展同一布局的已转换单组档。改绑 D 时核对已有 `expected`，例如从 D600／96 改到 D780／96。解绑 D 的 `binding` 为 `{"address":"","wordOffset":0}`，待转换档有 100 条未分配字，重新分配后核对全部 126 条自动路径。补入第二组时仅提交空组的参数，保留原组。两种补入顺序都形成相同的 126 条手工地址。保存重开用 `array-device-read` 核对全部分配。

build689 扩展到同一五行内层的已转换双手工组。每笔仅提交目标组的 `expected/binding` 或 `expectedBits/bitBinding`，另一组字段省略。待转换档解绑 D 时保留 26 条 M 手工位并显示 100 条未分配字，解绑 M 时保留 100 条 D 手工字并显示 26 条未分配位。按 GX 重新分配及保存重开的实际结果核对新自动地址和全部 126 条路径。

build690 在此已转换双组布局支持用 `file registered fx5u struct order --order-file <完整 TSV>` 将一个 BOOL 跨过 D 组成员。按准确结构对象、工程和登记指纹核对全部原行与目标行，保留四个字成员的相对顺序。保存重开后用 `catalog labels` 与 `array-device-read` 核对成员身份及 126 条手工路径。已绑定嵌套结构的 IEC 编辑器替换仍在导入前拒绝。

编辑器 `daily structure order-preflight/order` 沿用同一完整 TSV。支持已验的四成员、五成员双 BOOL 和五成员尾 INT 三种双手工组布局。build693 增加普通自动与保持手工两根共用同一三维内层定义的四成员布局，两种模式保存重开核对各 104 条路径。组内相对顺序须保持。提供准确的 `--pid`、`--name`、`--object-id`、`--gx-controller`、`--expected-project-sha256`、`--expected-registration-sha256`、`--order-file`，使用默认剪贴板保护。先预检已转换的双手工组和实时结构，再原生逐步移动并回读。返回 `structure_order_verified_not_saved` 后用 GX 重新分配、保存并关档，重开后核对成员及手工路径。已保存的相同目标顺序返回 `unchanged`。若结果为部分成功，先读原有草稿和该操作目录中最后一个已核实的顺序回执。

build726 在相同入口支持已转换的标量平表 `ST_AOI_COMM` 及直接实例 `Global.stComm`。提供覆盖全部成员的 `当前GX行`、`目标结构体行`、`标签名`、`数据类型` TSV。预检将实际原生声明、手工首址、双字范围及其他 Global 字段与保存档核对。编辑器原生移动前核对三行名称和物理位置，逐步回读。实测 192 DPI 下同批交换第 61／62 行及第 105／106 行，两种模式正反向均经 GX 重新分配及保存重开。文件模式沿用 `file registered fx5u struct order`。

build858 的 `daily structure order-preflight/order` 支持已转换且无使用方的扁平 FX5U 结构。提供完整 TSV，先核对登记、对象、SHA、实际行序和 Global 原生分配。发生移动时至少需要三行供原生网格定位。八成员相邻交换经过双模式验收，定义 RowID 和 InstanceID 保留。编辑器原位移动后完整回读，随后单独执行 GX 重新分配、保存关闭和重开。文件模式沿用 `file registered fx5u struct order`。

build859 的 `daily structure order-preflight/order` 支持已转换的 FX5U 扁平结构由多个直接实例共用且没有手工地址。实测两个普通 Global 和一个保持 Global，可同时存在一个直接 PRG 局部 VAR。提供完整 TSV，原位保留定义 RowID、InstanceID 和各使用方的实例身份。文件模式沿用 `file registered fx5u struct order`。两种模式都在写后、GX 重新分配、保存重开时完整核对。

build860 的 `daily structure order-preflight/order` 支持已转换且无目标手工分配的 FX5U 局部结构使用链。已验四层 PRG／FB 使用方和六层三维局部宿主数组。提供完整顺序 TSV，核对保存档使用位置，原生移动后回读完整定义和 Global。文件模式沿用 `file registered fx5u struct order`。保存重开核对定义和调用方原 InstanceID、注释和宿主数组边界。

build861 的 `file registered fx5u struct order` 与 `daily structure order-preflight/order` 支持同一 FX5U Global 表内多个直接实例共用结构且已有手工 M／D 地址。按完整顺序 TSV 重排。先核对各根成员身份、实际占用范围和声明的锁存区。已验两个普通 Global 同时手工绑定，BOOL 与 DWORD 各交换一对相邻成员。GX 重新分配及保存重开后按根和成员逐项核对原手工地址。

build861 补充验收同一扁平结构由一个普通 Global 与一个保持 Global 共用且两根均已有手工绑定。普通根沿用非锁存范围，保持根的完整 M／D 占用须落在 CPU 锁存范围内。用当前保存档、完整顺序 TSV、结构对象 ID 及登记指纹运行 `file registered fx5u struct order` 或 `daily structure order-preflight/order`。保存重开按根和成员核对地址、声明类和原 InstanceID。

## 外层追加 BOOL 后维护单个 D/M 组

build671 适用于上述已转换的五成员外层，起点为 D 和 M 两组都已手工分配。每次改绑或清除一组，保留另一组。按现行登记身份、Global 行号和类型对象 ID 使用 `file registered fx5u global array-device-preflight/array-device-bind` 或 `daily label array-devices-preflight/array-devices-apply`，编辑器保留剪贴板。D 偏置为 64，M 偏置为 16，每个外层元素实际占用 14 个 M 位。目标填空地址与偏置 0 表示清除。

build672 将同一五成员外层扩展到仅 D 或仅 M 的已保存编译状态。可移动现有组、补绑缺失组，或清除最后的手工组。补绑时，用原空地址和偏置 0 填 `expected` 或 `expectedBits`；清除时，用空目标地址和偏置 0。一次操作一组，按当前实际地址和工程 SHA 预检，GX 重新分配并保存后读取新 SHA。

写后以 `array-device-read` 检查全部 104 条投影。清除后，待转换的空路径计入 `unallocatedAllocations`。清最后一个 M 组前有 28 条手工位，清最后一个 D 组前有 76 条手工字。重新分配并重开时，两组皆空的档案回读 104 条自动分配。

build673 支持从该全自动编译档首次绑定 D 或 M。旧地址为空，旧偏置为 0。首次绑定每次选一组，按原生范围预检，重新分配、保存并重读工程 SHA 后才能提交下一组。首次 D 后可读 76 条手工字和 28 条自动位，首次 M 后可读 28 条手工位和 76 条自动字。

若编辑器写入返回 `LabelExportNotVerified` 且 `partial=true`，保留回执并先查同一 GX 工程。导出可能在修改已应用后超时。确认已应用的草稿后，保存关闭并用 `array-device-read` 逐项回读，再决定后续步骤。


### 已重排三轴内层的成组地址维护

先以 `file registered fx5u global array-device-read` 核对登记工程、Global 行与结构类型 ID。现有声明已跨组重排时，字成员之间和位成员之间各自沿用原相对顺序。四成员 D 例可由 D600／64 改至 D730／64，五成员 M 例可由 M1200／32 改至 M1280／32。

文件模式使用 `array-device-preflight/array-device-bind`。编辑器使用 `daily label array-devices-preflight/array-devices-apply` 并指定准确 GX PID 和剪贴板保护。一组一个候选。D 用 `expected/binding`，M 用 `expectedBits/bitBinding`。改绑给出准确旧／新首址和偏置，解绑的目标地址为空字符串、偏置为 0。每步转换保存后取得新 SHA；从已转换的全自动保存档重绑时，旧地址和偏置使用空字符串和 0。

回读手工、自动和待分配路径并核对完整双字范围、声明 RowID 和投影 InstanceID。文件模式返回事务及备份。编辑器原生回读成功后单独转换保存，随后关闭、重开和从磁盘复核。


### 已重排保持型嵌套设备组维护

build879 已验收同一声明包含普通自动根和两元素保持型手工根的三维内层结构。先用 `file registered fx5u global array-device-read` 读取保持根、共用定义的普通根，核对各自行 ID、类别及当前保存指纹。保持根的候选使用 `expectedClass: VAR_GLOBAL_RETAIN`。每次选择一个组，D 使用 `expected/binding`，M 使用 `expectedBits/bitBinding`。已有组给准确首地址和偏置，解绑的目标填写空地址和偏置 0。重新分配后可按同一合同重新绑定。

文件提交入口为 `array-device-preflight/array-device-bind`。编辑器入口为 `daily label array-devices-preflight/array-devices-apply`，指定登记副本及准确 PID，默认保护剪贴板。分别在写后、GX 全部转换（重新分配）、保存关闭与重开后核对两组，包括完整双字地址。已验收的两个根每个有 104 条路径。目标保持根的另一组、普通根自动地址和原成员身份保持。
