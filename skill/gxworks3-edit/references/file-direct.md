# 文件直改模式

本页保留固定副本命令。build13的显式`file registered`操作、三个固定变量owner及其登记、并发和恢复边界见[已登记副本](registered.md)；固定三表三轮GX 0/0并清理，19表及原ST保持。BridgeCCType限定INOUT形状支持BOOL／INT成员更名，其中一次更名已完成GX验收，不推广其他实例或类型。旧metadata status不自动授予这些操作，也不以改变工程头绕过旧门禁。

build15将既有严格CLI自建无引用结构体成员及ST FB／MAIN PRG标签维护接入登记会话。build18扩展[限定INOUT单尾成员入口](registered.md#限定-inout-尾成员build18)：支持尾成员BOOL／INT更名与删除、双向改型，新增仍仅BOOL；963项相关检查、5次实际尾维护及四轮新CLI／GX0/0通过，不推广其他引用形状。各批历史结果不替代本包验收；恢复、包身份及实际范围以同包VALIDATION.json及SHA256SUMS.json为准。

build19另有[限定INOUT原成员入口](registered.md#限定-inout-原成员build19)：仅原Row2改型及原Row19槽删／加，AI须同步已引用的实际使用方ST；1128项／14组及4项成功只读路由检查通过，三个功能方向同步正文后的三轮GX均0错误／0警告。恢复及完整包状态以最终VALIDATION.json为准。旧入口守卫不变，不支持时不得自动回退UI。

build20另有[限定INOUT中间原槽入口](registered.md#限定-inout-中间原槽build20)：原Row10的BOOL／INT改型、删除和空原槽BOOL补回；其余18行RowID／RowNo保持，非任意中间插入。AI处理ST依赖，恢复及完整包状态以最终VALIDATION.json为准。

build22候选独立PRG单数组的参数及限制见[登记数组](registered.md#prg-real与单数组build22候选)，标量入口仍拒绝数组。source21候选的两个固定注释及CLI自建MAIN PRG VAR DINT范围见[已登记副本](registered.md#固定注释source21候选)；清除恢复已观察的目标记录缺失态，验收以同包记录为准。

build24候选的独立[PRG混表与数组变长入口](registered.md#prg数组变长与标量混表build24候选)支持有限长度及最多四数组；旧标量和纯数组入口守卫不变。限定工程GX联合验收与恢复已完成，实际范围以配套CLI与VALIDATION.json为准。

先完成本轮全部POU标签操作，再同步正文并转换；已观察正文写后0/1/1标志会使自身或兄弟标签入口被MAIN守卫拒绝。若已发生，先GX全部转换、保存关闭并核对结果，不放宽守卫。

先读配套CLI的`help --json`及包内`VALIDATION.json`。当前是固定测试副本预览，工程根／格式必须被CLI识别，不支持任意业务工程。使用明确workspace／project绝对路径和本机已验GX1.128J的`Service/Native/Melco.GXW3.Controller.Project.Native.ProjectController.Impl.dll`；厂商DLL仅作格式／指纹读取。

工程先保存关闭。每次写入传`--project-closed true --expected-project-sha256 <最新SHA256>`，用实际返回指纹，GX保存后重新读；占用或未保存状态不明不写。共同参数为：

```powershell
$common = @('--workspace',$work,'--project',$project,'--gx-controller',$controller,'--json')
& $gx3 file st list @common
```

下列示例省略共同参数及写入门禁，实际执行须补齐。输入均为工作区内UTF-8文件。

## ST与FB／PRG

```text
file st list
file st read --kind PRG|FB --name <精确名称> --object-id <ID>
file st write --kind PRG|FB --name <名称> --object-id <ID> --code-file <UTF-8.st>
file fb add --name <新FB> --code-file <UTF-8.st> [--definition-file <UTF-8.json>]
file fb delete --name <名称> --object-id <新增返回ID>
file prg add --name <新PRG> --execution-target-id scan:MAIN --code-file <UTF-8.st>
file prg delete --name <名称> --object-id <ID> --execution-target-id scan:MAIN
```

清单返回kind、名称、对象／标签／正文ID、父对象和执行位置；PRG含执行序号。读取既有对象不等于允许写它；正文通用写入仅CLI创建的已验对象。旧不带控制器的ProgPou／FB_CC入口保持原范围。

MAIN末尾追加PRG，ProgPou保持第1；删除中间项保留其他ID，返回操作前后顺序。PRG删除前显式清空全部局部变量表（包括限定数组），引用由AI判断。新FB不带定义沿用固定模板；自定义JSON仅name及variables：

```json
{"name":"ExampleFb","variables":[{"name":"EnableIn","class":"VAR_INPUT","dataType":"BOOL"},{"name":"CountOut","class":"VAR_OUTPUT","dataType":"INT"},{"name":"WorkValue","class":"VAR","dataType":"INT"}]}
```

用户字段1–64，名称ASCII标识符1–24、字母开头，不重复、不用EN／ENO；类别仅VAR_INPUT／VAR_OUTPUT／VAR，类型BOOL／INT。EN／ENO由工具管理。删除校验实际完整表，不重传旧定义；未知关联拒绝。

## 清理已删除 ST 对象的单个 MIL

build909 的 `file registered fx5u cache prune-mil-preflight/prune-mil` 接受已登记、保存关闭的标准格式 FX5U 副本。保留删除前的关闭快照和 SHA-256，从该快照的原生目录保留准确类型、旧名称和对象 ID。快照须是工作区内单独的 `.gx3` 或 `.gx3.bak`。当前副本及登记 SHA 用最新回读结果。

```powershell
$common = @('--workspace', $workspace, '--project', $copy, '--gx-controller', $controller,
    '--expected-project-sha256', $projectSha, '--expected-registration-sha256', $registrationSha,
    '--project-closed', 'true', '--kind', 'FB', '--name', $formerName, '--object-id', $formerId,
    '--orphan-witness-project', $beforeDelete, '--expected-orphan-witness-sha256', $beforeDeleteSha)
& $gx3 file registered fx5u cache prune-mil-preflight @common --json
& $gx3 file registered fx5u cache prune-mil @common --json
```

只有准确识别旧 ST、当前目录中原 POU 及正文均已脱离、当前 MIL 字节与见证一致时才提交。核对预检的 `plannedRemoval` 后执行第二条命令。工程有活动引用、归档关联不明或指纹有变时重新核对。成功保留原转换记录和其他归档成员，返回备份、事务日志及新 SHA。已清理时返回 `unchanged`。重新分配及保存重开由 GX 单独执行。接口接受 `FB` 和 `PRG`，实测范围见同包 `VALIDATION.json`。

普通 ST PRG 在 GX 原生删除后仍可能有旧 P-code 指向正文。遇到 `FileDirectMilReferencePresent`，读取返回的 `relatedMember`，先在 GX 完成重新分配、保存关闭，并读取新的工程 SHA。重做预检，确认引用已解除、MIL 仍与原见证相同后再提交。原见证继续使用删除前的关闭档。

## 标签

固定owner旧入口为`file label list|add|delete|set-type|rename --owner FB_CC|ProgPou|Global`。新建POU使用精确kind及ID：

```text
file label list --kind FB|PRG --owner <名称> --object-id <ID>
file label add --kind FB|PRG --owner <名称> --object-id <ID> --name <新变量> --data-type BOOL|INT [--class <类别>]
file label delete --kind FB|PRG --owner <名称> --object-id <ID> --name <变量> --expected-type BOOL|INT [--class <原类别>]
file label set-type --kind FB|PRG --owner <名称> --object-id <ID> --name <变量> --expected-type BOOL|INT --data-type BOOL|INT [--class <原类别>]
file label rename --kind FB|PRG --owner <名称> --object-id <ID> --name <旧名> --expected-type BOOL|INT --new-name <新名> [--class <原类别>]
```

CLI自建MAIN PRG的VAR标签另支持DINT及build22 REAL（上例类型参数可使用DINT或REAL）；legacy与registered共享核心，REAL限定GX验收完成，固定FB_CC／ProgPou／Global旧表及FB仍限BOOL／INT。REAL与BOOL／DINT互转仅隔离测试。默认class=VAR，PRG仅VAR；FB接口必须显式VAR_INPUT／VAR_OUTPUT，不能借默认VAR修改接口。EN／ENO不可写，类别不匹配拒绝。中间删除保留其他行／实例ID，LV／GV自动地址由GX重分配，不是固定业务地址。手动分配、别名、初值和未知关联拒绝。改名不改ST，AI配套声明和正文后一批统一转换。

声明改名和正文替换是两次独立提交。先备齐全文；第一步成功而第二步失败时工程可能暂时不一致，应保持关闭、核对实际结果和新指纹后完成仍已授权的剩余操作，不能打开转换并声称整批通过，也不自动回滚已成功项。

## 简单结构体

```text
file struct list
file struct read --name <名称> [--object-id <ID>]
file struct add --name <新名称> --definition-file <UTF-8.json>
file struct delete --name <名称> --object-id <ID>
file struct add-member --name <名称> --object-id <ID> --member <新成员> --data-type BOOL|INT|DINT
file struct delete-member --name <名称> --object-id <ID> --member <成员> --expected-type BOOL|INT|DINT
file struct rename-member --name <名称> --object-id <ID> --member <旧名> --expected-type BOOL|INT|DINT --new-name <新名>
file struct set-member-type --name <名称> --object-id <ID> --member <成员> --expected-type BOOL|INT|DINT --data-type BOOL|INT|DINT
```

定义为`{"name":"ExampleType","members":[{"name":"Ready","dataType":"BOOL"}]}`，1–64简单成员。配套build07在这类无引用结构体中额外接受DINT，定义及上述成员操作可使用BOOL／INT／DINT；验收范围看同包VALIDATION。固定三表及FB变量仍仅BOOL／INT；CLI自建MAIN PRG VAR另支持DINT及build22候选REAL。写入只限CLI创建、无外部实例且state0的已验完整形状。ST_CC旧注释／单尾行入口为独立固定范围，不代表任意业务结构可改。两个限定注释目标的候选新增与清除见[已登记副本](registered.md#固定注释source21候选)；其他语言及实例／嵌套按各自证据处理。

## 只读兼容与副本登记

```text
file project inspect --project <明确.gx3或.gx3.bak> --gx-controller <DLL>
file project register --project <既存副本> --source-project <只读来源或历史快照> --expected-project-sha256 <当前SHA> --expected-source-sha256 <来源SHA> --project-closed true --gx-controller <DLL>
file project status --project <已登记副本> --gx-controller <DLL>
```

共同workspace／JSON参数仍须提供。inspect只读当前关闭磁盘文件；recognized仅说明已识别的原生形状，未知结果如实保留。全表原生关联／分配计数和有限行样本不是业务依赖图，也不表示对象可编辑。

register只在工具内持久保存来源和副本基线的登记JSON，诊断临时数据库在工具cache创建并清理；只接受CLI明确限定的副本位置，不创建或修改工程，不授予其他工程写入权限。来源和副本SHA可以不同；原生锚点可被克隆继承，登记不证明复制历史。指纹、关闭声明、独立Windows文件身份、硬链接和重解析检查失败时停止，不能改登记／工程头绕过。status显示与基线的内容／文件ID变化，不自动刷新登记；原生身份或格式不再匹配时直接拒绝。正常GX保存或原子替换也可能改变文件ID。元数据不是安全令牌，旧文件写入门禁仍有效。

## 验收与恢复

文件命令不操作前台或共享输入。正文及声明变更按各自合同标脏；固定注释写入不额外标脏。保留或清理已识别归属的旧生成物，not_run不是新编译证明。`rebuildRequired`含原工程状态，`rebuildMarkedByThisWrite`仅说明本次标脏；同值不写且不清除已有脏状态。

显式获授权的GX验收可用`editor validation-step --pid <准确PID> --action status|open-dialog|open-project|rebuild|confirm-rebuild|save|project-menu|close`，传workspace/project。每次为单个请求，按原生状态推进；invocationReturned=false或空计数不是完成证据。只确认观察到的同一转换框，瞬态只重读，不重放未知输入。最后核对错误／警告、保存后完整正文／表、编译产物、空工程句柄与独占读取。

`activate-proof-st` 和 `show-output` 仅用于前台验收，不是正常编辑；Computer Use读取／截图／切页仍报 `0x80070486`，故障未修复，不能以此辅助或人工操作声明故障已解决。

失败转换可能部分落盘。先只读核对实际状态，再判断明确支持的恢复或剩余操作。「优先文件模式」预检确认不支持、未写入且 Bridge 编辑器支持时，通知用户后可切换到 `daily`。「仅文件模式」及单次任务明确选定的路线按用户选择执行。部分写入或结果不明须先查清，切换模式不能用于重放。

### 回读 GX 保存档转换结果

build808 的 `file registered catalog conversion` 要求准确副本、控制器、当前工程 SHA 和登记 SHA。先用 `file registered catalog list` 核对指纹。闭档用默认入口。显式传 `--saved-archive true` 使用共享只读，当前已验受控 Windows 共享句柄。

以 `projectSha256` 绑定本次读取，分别使用 `rebuildRequired` 和 `archivedResult`。后者只在识别出原生完成末行时返回维持／重新分配和计数。缺少日志返回 `not_recorded`，格式不识别返回 `unrecognized`。旧日志可能仍显示 0 错误、0 警告，而当前档仍需重新分配。

### 普通 Global 结构元素数组

对已登记的闭档 FX5U 用 `fx5u global structure-preflight/structure`，核对 Global 对象、结构类型 ID、已有行及精确边界。命令和候选见[结构元素数组](commands.md#global-结构元素数组)。

### 普通 Global 标量数组

先读取 `file registered catalog labels --kind GLOBAL --name Global --object-id <Global对象ID>`，核对本次工程 SHA、登记 SHA、RowID、元素类型和各维边界。使用 file registered fx5u global array-preflight 与 file registered fx5u global array。两个入口都带 --workspace、--project、--gx-controller、--object-id、--definition-file、--expected-project-sha256、--expected-registration-sha256 和 --project-closed true。每份 JSON 为 1–32 个不同名称的操作数组。

新增用 operation 为 add，提供 name、dataType 和可选 commentZhCN。现有数组的 resize、comment、delete 均提供 name、expectedRowId 和完整 expectedType。改界提供新 dataType，保持元素类型与维数。comment 提供 commentZhCN，空字符串清空原生列 16。删除不带新类型或注释。支持 BOOL、WORD、DWORD、INT、DINT、REAL 普通类无手工绑定数组。形状为一至三维，实测覆盖跨字 BOOL、三维 DWORD、WORD／DINT 下界修改。发现引用、错误旧类型或边界、手工分配、别名或未知布局时，提交前拒绝。写后用同一目录命令回读，GX 重新分配并保存关闭后再次完整回读。

~~~json
[
  {
    "operation": "add",
    "name": "aSampleWindow",
    "dataType": "ARRAY [2..5] OF INT",
    "commentZhCN": "采样窗口"
  }
]
~~~

保持类数组沿用本节命令。新增候选加上 `declarationClass` 为 `VAR_GLOBAL_RETAIN`，目标 Global 表可以有原生保持行，首笔保持声明则要求已核验 CPU 配置且保持类为空。修改、改界和删除须提供同一类别并核对 RowID 和完整旧类型。省略该字段沿用 `VAR_GLOBAL`。此字段用于选择或核对保存类别。容量与自动地址以 GX 重新分配、保存重开为准。build271 实测保持 BOOL 一维、INT 二维和 DINT 三维。

类别迁移仍使用相同命令，候选需设置 `operation` 为 `migrate-class`，在 `expectedClass` 传当前保存类别并以 `declarationClass` 指定目标类别。携带 `expectedType` 和 `expectedRowId`，省略新类型与注释字段。成功后用 GX 重新分配并保存重开，核对目标地址和其他声明。

~~~json
[
  {
    "operation": "migrate-class",
    "name": "aSampleWindow",
    "expectedRowId": 6,
    "expectedType": "ARRAY [3..19] OF BOOL",
    "expectedClass": "VAR_GLOBAL",
    "declarationClass": "VAR_GLOBAL_RETAIN"
  }
]
~~~

### 普通 Global 数组手工地址

使用 `file registered fx5u global bind-preflight` 和 `file registered fx5u global bind`。身份选项沿用此参考中的登记文件模式，JSON 行使用 `name`、`expectedRowId`、完整 `expectedType`、`expectedAddress` 和 `address`。旧地址或新地址为空字符串表示对应阶段无手工绑定。BOOL 的首地址使用 M，字类使用 D，验证覆盖完整数组占用、设备区域及参考程序中的直接设备引用。改界、类别迁移或删除已绑定数组前，先解绑并回读。

~~~json
[
  {
    "name": "aStatusWindow",
    "expectedRowId": 34,
    "expectedType": "ARRAY [3..19] OF BOOL",
    "expectedAddress": "",
    "address": "M1470"
  }
]
~~~

保持类数组沿用 `global bind-preflight/bind`，在同一候选行明确给出 `"expectedClass":"VAR_GLOBAL_RETAIN"`。省略类别时沿用普通类。保持数组的新手工地址须全部落在与设备类型相符的 CPU 锁存区，普通类别继续使用非锁存区。保留准确行 ID、完整旧类型和旧首地址。清空新地址后用 GX 重新分配，回读保持区自动分配。

## GX 占用登记副本时读取保存档（build493）

从 build494 起，首次 `catalog list --saved-archive true` 可只提供 `--expected-registration-sha256`。从返回的 `projectSha256` 取得此次保存档指纹，再传给 `catalog labels`、`catalog fb`、`st list` 或 `st read`。`catalog list` 也接受已知指纹做一致性检查。其余对象定位参数与原命令一致。`readSource` 为 `saved_archive`，`projectSha256` 指向此次捕获的在盘档。编辑器未保存的正文仍按编辑器模式读取。写命令继续要求工程已保存并关闭。

```powershell
& $cli file registered st read --workspace $workspace --project $project --gx-controller $controller --kind PRG --name ProgPou --object-id $objectId --saved-archive true --expected-project-sha256 $savedSha --expected-registration-sha256 $registrationSha --json
```



build577 将共享读取扩展到未登录 ST 草稿。用 `catalog drafts` 按登记 SHA 发现当前保存档 SHA，再用 `catalog draft` 传准确草稿名、对象 ID、工程及登记 SHA，读取完整保存正文和声明。 [调用示例](commands.md#未登录-st-草稿) ·

build495 将显式保存档读取扩展到指定标签注释及 `Global.stComm` 绑定回读。两条命令使用上述保存档指纹和登记指纹。绑定命令继续接收完整对照 TSV，分别返回 `manualAddress`、`automaticAddress` 和与计划的差异。共享读取用于回读，预检和提交工程前须保存关闭。

```powershell
& $cli file registered comment read --workspace $workspace --project $project --gx-controller $controller --kind GLOBAL --name Global --object-id $globalId --member diAoiCommSavedZUm --language zh-CN --saved-archive true --expected-project-sha256 $savedSha --expected-registration-sha256 $registrationSha --json
& $cli file registered fx5u struct bindings read --workspace $workspace --project $project --gx-controller $controller --structure-id $structureId --global-id $globalId --binding-file $bindingTsv --saved-archive true --expected-project-sha256 $savedSha --expected-registration-sha256 $registrationSha --json
```



build499 支持用同一保存档 SHA 和登记 SHA 回读 FX5U Global 结构数组分配、事件条件和恒定周期。关闭态的原有调用仍可使用。共享读取返回 `readSource = saved_archive`，数据对应最近保存的磁盘版本。执行文件 ID 从 `catalog list` 的 `programFiles` 取得。事件已知为秒时传 `--unit s`，毫秒省略单位或传 `--unit ms`。

```powershell
$savedArgs = @('--workspace', $workspace, '--project', $project, '--gx-controller', $controller, '--saved-archive', 'true', '--expected-project-sha256', $savedSha, '--expected-registration-sha256', $registrationSha, '--json')
& $cli file registered fx5u global array-device-read --object-id $globalId --definition-file $arrayIdentityJson @savedArgs
& $cli file registered fx5u event read --execution-target-id $bitEventId @savedArgs
& $cli file registered fx5u event elapsed read --execution-target-id $elapsedEventId --unit s @savedArgs
& $cli file registered fx5u event interrupt read --execution-target-id $interruptEventId @savedArgs
& $cli file registered fx5u periodic read --execution-target-id $fixedScanId @savedArgs
```

结构数组身份 JSON 只填 `name`、`rowId`、`typeObjectId`，已有的可选 `expectedClass` 用于校验声明类别。预检、提交或切换触发方式依旧要求保存并关闭工程。

build702 支持已验普通两元素三维嵌套宿主的四行 DWORD 布局。文件模式用 `array-device-preflight` 和 `array-device-bind` 分别提交一个组。旧值与新值分别填写在 `expected`／`binding` 或 `expectedBits`／`bitBinding`。空地址及零偏置表示该组无手工绑定，先检查另一组与完整双字占用，再执行 GX 重新分配并从磁盘完整回读。

build497 的嵌套结构 `append-local-preflight` 在已确认的 D/M 双组样本上，会用 `FileDirectStructureMemberBound` 返回 `overlappingAddresses`。在保持旧 M 地址的任务中，应把这项视为追加计划冲突。当前只验证了仅 D 手工分配的 BOOL 追加。

自 build658 起，同一拒绝还返回 `changedMPathsAtExistingOffset` 和 `overlappingManualPathsAtExistingOffset`。两项分别列出保留当前外层间距时的旧 M 地址变化和重叠成员。 `changedMPathsAtObservedOffset` 对应已证五成员整组分配的间距 32。

build659 的 `file registered fx5u global array-device-read` 可读取已验证的五成员混合布局，分别返回实际手工和自动地址。若 `change.after.overlappingPaths` 出现地址，检查每个地址对应的成员路径，按存在分配重叠处理。GX 转换结果为 0/0 的样本亦可能有重叠。该布局的改绑及追加仍会在写前拒绝。


### 已绑定 Global TIME 或有界字符串数组改界和改容量

build632 源码候选的 `file registered fx5u global array-preflight/array` 支持 `reshape-bound`。先用登记副本的最新 SHA 和准确 Global ID 回读。候选为 JSON 数组，每项填写 `operation`、`name`、`expectedType`、`dataType`、`expectedRowId`、`declarationClass`、`expectedAddress`。以下为实测独立副本数据。

```json
[
  {
    "operation": "reshape-bound",
    "name": "aBridgeOrdTime",
    "expectedType": "ARRAY [0..1,1..3] OF TIME",
    "dataType": "ARRAY [0..1,1..4] OF TIME",
    "expectedRowId": 40,
    "declarationClass": "VAR_GLOBAL",
    "expectedAddress": "D400"
  }
]
```

先运行 `array-preflight`，复核旧、新整段区间，再以同一输入、工程和登记 SHA 运行 `array`。STRING 和 WSTRING 可调整同族容量，维数、每轴下界、声明类和手工 D 首址保持。元素大小或数组边界的改变可能移动后续元素地址。CLI 检查全部候选的最终占用、原生绑定以及 CPU 锁存区。提交后回读 `catalog labels --kind GLOBAL --name Global`，最后做 GX 重新分配、保存关闭及重开回读。候选涉及业务引用或既有占用时，以实际拒绝回执为准。


build634 的同一 `reshape-bound` 接受保留元素类型的标准标量数组。对 BOOL 按 M 位数检查完整旧、新区间，其他标准标量按 D 字数。普通区间须避开对应锁存区，保持区间须完全位于对应锁存区。继续保持原维数和下界。
