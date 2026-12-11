# daily 命令与输入

本页用于 Bridge 前台编辑器模式。用户选择编辑器模式时可直接使用。用户选择「优先文件模式」时，先按[文件模式](file-direct.md)预检，确认工程或操作不受支持、本次尚未写入且 `daily` 支持该操作，通知用户后切换。「仅文件模式」或本次明确等待文件模式扩展时，按该选择执行。部分成功或结果不明时先只读核对，切换模式不能用于重放。

## Global 结构数组软元件检查

`daily label inspect-array-devices --scope global --owner Global --name <数组标签>` 在已绑定的 GX 窗口打开原生详细设置，读出数组索引树、字／位偏置和控件状态，取消设置框并核对工程 SHA 与剪贴板序号。使用常规 `--workspace`、`--project` 和 `--pid` 指定独立副本与进程。

已实测一维 ST_CC 和二维 ST_AxisInput 的原生读取。一维样本按字组首地址与偏置分配。文件模式见[结构元素数组字组地址](fx5u-stcomm-bindings.md#结构元素数组字组地址build282)。在含一维直接字成员分配的已核验工程中，build281 的 `daily stcomm preflight` 会核对后续数组元素和完整双字占用。


编辑器写入用与文件模式相同的 JSON 候选。目标工程已转换、保存并在 GX 打开时，传本次保存档 SHA、当前 Global 对象 ID 和准确 GX PID。预检通过后，用相同输入执行 `array-devices-apply`。命令保护剪贴板并从 GX 完整回读本次改动，保存和转换另行执行。

```powershell
$arrayEdit = @('--workspace',$work,'--project',$project,'--pid',$gxPid,
  '--gx-controller',$controller,'--object-id',$globalId,
  '--expected-project-sha256',$projectSha,'--definition',$plan,'--json')
& $gx3 daily label array-devices-preflight @arrayEdit
& $gx3 daily label array-devices-apply @arrayEdit
```

绑定、改绑和解绑已在普通一维 ST_CC 样本和 192 DPI 布局完成原生验收。

build702 验证普通四行内层 DWORD 宿主的 D/M 逐组解绑、首绑、补绑、改绑。使用上方 `array-devices-preflight` 和 `array-devices-apply`。D 组填 `expected`／`binding` 与 `wordOffset`，M 组填 `expectedBits`／`bitBinding` 与 `bitOffset`。解绑将该组新地址设为空串、偏置设为 0。首绑核对旧地址为空。每次 GX 重新分配并保存后复核 102 条路径，再进行后续组操作。

build284 的编辑器命令接受[位组与字组合并候选](fx5u-stcomm-bindings.md#合并设置字组和位组build284)，支持同时新绑和单独修改位组。
build285 候选的二维索引、投影回读和当前验收阶段见[普通二维结构数组候选](fx5u-stcomm-bindings.md#普通二维结构数组候选build285)。
build286 的[保存档回读候选](fx5u-stcomm-bindings.md#普通三维和保持结构数组保存档回读候选build286)增加普通三维和保持类扁平布局的回读，暂不开放手工组的写入。
build287 在既有编辑器预检增加[自动分配的嵌套回执](fx5u-stcomm-bindings.md#编辑器自动分配检查的嵌套回执build287)与重复地址拒绝。build288 增加[文件模式嵌套自动分配回读](fx5u-stcomm-bindings.md#文件模式嵌套自动分配回读build288)。

## XML 导入确认

`daily structure create/update` 和 `daily fb create` 在本次文件提交内核对完整已知确认框、工程身份、候选封存及预期模式。创建使用“添加”，结构体更新使用“替换”；可设置组合框的默认模式不符时只选择一次，重新获取控件并稳定核对后确认一次。结构体更新仅接受精确同名目标且值为“替换”的禁用组合框，不对它发输入。其他禁用或不符状态拒绝。

操作目录保留 `confirmation-before.json`、`confirmation-verified.json`、`confirmation-attempt.json`、`confirmation-sent.json`、`import-completed.json`，失败时另有 `confirmation-failure.json` 或 `import-completion-failure.json`（到达相应阶段才存在）。attempt 表示调用已开始，sent 表示 Invoke 已返回；都不能替代即时完整回读。最终成功须 `targetReadbackVerified=true`。遇到未知反馈、超时、partial 或差异停止，`replayAllowed=false`；不要代点“是”、重复创建/导入或自动回滚。先用独立只读命令核对实际状态。实测覆盖以同包 `VALIDATION.json` 为准。

所有路径使用绝对本地路径。工作区须已存在且可写，避免UNC、符号链接、系统保护目录。普通使用仅调用`daily`；`help`同时列出旧固定实验入口，其历史限制不套到daily。

这是此候选包的接口说明；是否在对应CPU、GX版本及具体对象上通过，以同包`VALIDATION.json`与本次实际结果为准。不要从新增命令或离线解析成功推断原生导入、容量回读或编译已经通过。

r3保留相同命令，补齐实际TC6原生FB外围元数据读取，范围见[FB参考](fb.md#r3-原生读取兼容范围)。daily ST剪贴板读取与复制前后稳定的原生编辑器全文属性比较；不一致明确拒绝，不以单次复制或历史编译作为全文证明。

在PowerShell中先设置实际参数，例如：

```powershell
$gx3 = 'E:\GX Bridge\cli\gx3.exe'
$work = 'E:\GX Trial'
$source = 'E:\Source\Original.gx3'
$project = Join-Path $work 'projects\trial01\Trial.gx3'
& $gx3 help --json
& $gx3 daily project copy --workspace $work --source $source --out $project --json
```

先创建工作区目录，再执行copy。copy不覆盖目标，核对复制前/后源与目标hash一致，登记副本来源；后续保存无历史hash准入链。工作区及`.daily-projects`登记应一并保留。包内不附PLC工程。

在GX打开准确副本后设置共同参数；以下对象名均应替换成实际名称，不是固定模板：

```powershell
$common = @('--workspace', $work, '--project', $project, '--json')
& $gx3 daily objects @common
& $gx3 daily st read @common --name 'ActualProgram' --kind PRG --execution-target 'ActualScanFile'
```

`objects`只返回可见导航和已打开编辑器元数据，非全工程清单。导航最多处理256个展开目录项，只展开本次所需范围。可添加`--pid <实际进程ID>`避免多实例不明确；不要在PowerShell中重用系统变量`$PID`。

## ST

build52 在默认保护策略中增加已验证的 Windows 原生图片剪贴板格式组合，包含 Bitmap、DIB／DIBV5 以及可选 PNG 和 Preferred DropEffect。CLI 在发送复制或粘贴前保存图片数据，恢复前检查剪贴板序号，避免覆盖操作期间更新的剪贴板。包含未识别格式或无法完整捕获时在写入前退出。正常 ST 写入仍使用编辑器，无需调用方换成纯文本剪贴板。

build53 增加 EnhancedMetafile、MetaFilePict 和可按原生独立内存块复制的 Link Source。已验两种主格式共存的合成样本。实时 OLE 提供者、仅 IStream 的链接和其他伴随格式仍须独立证据。

```powershell
& $gx3 daily st write @common --name 'ActualProgram' --kind PRG --code-file 'E:\GX Trial\inputs\ActualProgram.st'
& $gx3 daily st create @common --name 'NewProgram' --execution-target 'ActualScanFile' --code-file 'E:\GX Trial\inputs\NewProgram.st'
& $gx3 daily st delete @common --name 'ObsoleteProgram' --kind PRG --execution-target 'ActualScanFile'
```

在已登记副本的 `MAIN` 一次创建正文、局部声明、简中注释和明确的执行位置

```powershell
$inputDir = Join-Path $workspace 'experiments/daily-cli/prg-create-inputs'
& $gx3 daily st order @common --execution-target MAIN
& $gx3 daily st create @common --kind PRG --name 'NewProgram' --execution-target MAIN --execution-order 2 --code-file (Join-Path $inputDir 'NewProgram.st') --definition-file (Join-Path $inputDir 'declarations.json') --comments-file (Join-Path $inputDir 'comments.json')
```

`declarations.json` 是有序数组，例如 `[{"name":"bReady","dataType":"BOOL"},{"name":"iStep","dataType":"INT"}]`。`comments.json` 是按确切标签名提供的 UTF-8 映射，例如 `{"bReady":"准备状态","iStep":"当前步骤"}`。序号从 1 开始。原执行顺序以 GX「程序文件设置」回读。命令保留工程备份并分阶段提交，返回完整回读和证据目录。部分成功时先核实工程状态，GX 转换及保存单独执行。

数组按 GX 原生类型文本填写，例如 `{"name":"aFlags","dataType":"ARRAY [0..7] OF BOOL"}`。REAL 常量例如 `{"name":"cScale","dataType":"REAL","declarationClass":"VAR_CONSTANT","value":"20.0"}`。已在同一 FX5U 表中实测 46 项声明、4 个一维数组、3 个 REAL 常量和 46 条简中注释。build102 另验收 `ARRAY [1..2] OF ST_CC` 和 `FB_TON` 与标量、整数数组及 REAL 常量同批导入。已有六个扫描程序的 MAIN 新程序可落在第 3 位。出现 `CreatePropertyChoiceUnavailable` 时先核对是否仍停在未提交的「新建数据」，再从已知状态续办。

- `.st`是UTF-8完整正文，不是补丁；不要以PowerShell5默认UTF-16写ST。可使用`[IO.File]::WriteAllText($path, $text, (New-Object Text.UTF8Encoding $false))`。
- `--execution-target` 指定实际父执行文件。扫描文件使用原文件名，初始文件用 `initial:<文件名>`，恒定周期文件用 `periodic:<文件名>`。该父项当前不在视口时，导航可能在写前拒绝；若准确目标ST编辑器已经打开，可省略此可选参数直接读取/修改。不要把失败改成猜坐标点击，也不要把人工编辑当作CLI结果。
- 支持 ST PRG 读、写、创建和删除。准确已打开或已明确定位的 ST FB 用 `--kind FB` 读写。单个 FB 的创建和删除使用 [FB 定义入口](fb.md)。PRG 删除包含其正文和局部表，引用由调用者协调。

## ST FB定义

```powershell
& $gx3 daily fb create @common --name 'NewProofFb' --fb-file 'NewProofFbFile' --definition 'E:\GX Trial\inputs\NewProofFb.xml'
& $gx3 daily fb read @common --name 'NewProofFb' --fb-file 'NewProofFbFile'
& $gx3 daily fb delete @common --name 'ObsoleteFb' --fb-file 'ActualFbFile'
& $gx3 daily st read @common --name 'NewProofFb' --kind FB
& $gx3 daily st write @common --name 'NewProofFb' --kind FB --code-file 'E:\GX Trial\inputs\NewProofFb.st'
```

build620 的 `daily st write` 在首次发送正文删除、字符或粘贴时记录提交。写入准备因剪贴板捕获或目标核对失败时，检查结果中的 `partial` 与 `mutationAttempted`。两者均为 `false` 表明正文输入尚未提交。任一标记为 `true` 时先完整回读当前 ST 并核对恢复证据，再决定剩余操作。默认保护策略仅在识别到特定快照格式拒绝且候选可用原生输入时自动回退，仍由当前 GX 编辑器完成写入。

build788 支持显式空正文候选。向 `daily st write` 或 `file registered st write` 的 `--code-file` 传入零字符的 UTF-8 `.st` 文件，清空指定 PRG 或 FB 的正文。编辑器于原生控件内清空并回读，剪贴板保持。已空对象重复写入返回无变化。随后可用同一入口写回非空正文。GX 保存、重新分配和保存重开仍各自执行。

`fb create`接收一个完整单ST FB的IEC定义，新FB和绑定文件均应按实际对象核对。根须含`schemaVersion="1.000"`；用户候选不填写数字`orderWithinParamSet`，CLI按`Parameters`文档顺序，仅对接口变量在独立原生副本中补连续1起的必需格式序号，不给内部VAR补序号。原候选和派生原生输入分别留存，原生字节/哈希及名字映射见证据目录的`native-transport.json`。显式数字仍拒绝，不让AI手工填写数字绕过；数字无法独立回读时，不把它当作引脚身份或跨类别ABI已验。完整ST、同类有序声明、类型和显式容量仍须严格实际回读。

`--fb-file`可省略时由明确输入绑定/实际定位确定；同名或多层文件不明确时停止，不猜父文件。它仅属于`fb`定义命令，不能加到`label`或`st`命令；`--owner-kind`仅属于标签命令。

完整XML示例、四类声明、结构/FB类型引用与实际回读边界见[FB参考](fb.md)。build86 的 `daily fb update-preflight/update` 在公开接口兼容、已实例化 FB 的声明存储布局一致时支持整定义替换。命令指定当前 PID、确切父 FB 文件、GX 控制器和完整 IEC61131-10 XML。单项修改可用标签编辑或 `st write --kind FB`。build480 的整定义读、预检与提交接受 `--clipboard-policy native`，默认优先原生正文读取。整定义替换另支持已核验的双实例私有 INT 数组末轴升降维，见[FB 参考](fb.md)。build481 核对 CSV／XML 格式框的实际选中控件，避免已提交后因为该控件成为前台而中断回读。build482 支持已取证四个运行实例的私有二维 INT／DINT 数组改型，预检返回 `review.privateArrayElementChange`。build483 支持私有二维 INT 与三维 DINT 一笔迁移，原有两轴保留，编辑器预检同时返回 `privateArrayRankChange`。

## 标签

### FX5U Global 保持标签

build67 在已有原生保持行的 Global 表追加 BOOL 或 DINT。build140 也支持添加首项保持量，提交前读取普通与保持类的原生选项。编辑器用 `daily label add --scope global --owner Global --name <新名称> --definition <JSON> --clipboard-policy preserve`，JSON 为 `{"类":"VAR_GLOBAL_RETAIN","数据类型":"DINT"}`。GX 的新增行可能继承上行类别，Bridge 会核对实际类别。省略「类」时仍要求最终为普通 `VAR_GLOBAL`。未指定的注释可由 GX 继承，实际值随完整回读返回。用同一表的 `daily label update` 显式设置或清空简中注释。build214 支持迁移无手工地址、无初值的已有 BOOL 或 DINT。build216 也支持从没有保持行的 Global 表开始，把现有标签迁移为首项保持量及将最后一个保持量转回普通。build256 补充 INT／REAL，build257 补充 WORD／DWORD。新增及双向类迁移已在核验配置中验证首项新增、末项退回与重新迁入。使用 `daily label update --scope global --owner Global --name <名称> --definition <JSON>`，JSON 为 `{"类":"VAR_GLOBAL_RETAIN"}` 或 `{"类":"VAR_GLOBAL"}`。本操作只提交声明类，通过原生下拉选项写入并重新打开 Global 标签页核对整表。默认保护剪贴板。随后用 GX 重新分配、保存关闭并完整回读。

已保存关闭的登记副本可批量用以下文件模式入口。build142 在已验的 FX5U 台架 CPU 参数配置中也可从没有保持行的 Global 表添加首批 BOOL／DINT。预检会核对 CPU 参数指纹和现有保持类别；其他无锚点配置拒绝写入。候选 JSON 如 `[{"name":"diSavedValue","dataType":"DINT","declarationClass":"VAR_GLOBAL_RETAIN","commentZhCN":"保留目标值"}]`。

```powershell
$opts = @(
  '--workspace',$workspace,'--project',$project,'--gx-controller',$controller,
  '--object-id',$globalId,'--definition-file',$candidate,
  '--expected-project-sha256',$projectSha,'--expected-registration-sha256',$registrationSha,
  '--project-closed','true','--json'
)
& $gx3 file registered fx5u global append-retain-preflight @opts
& $gx3 file registered fx5u global append-retain @opts
& $gx3 file registered catalog labels --workspace $workspace --project $project --gx-controller $controller --kind GLOBAL --name Global --object-id $globalId --expected-registration-sha256 $registrationSha --json
```

名称冲突在写入前拒绝。以同一个回读命令核对即时和保存重开后的类别、类型、列 16 注释和原有字段。CPU 参数保留，保持容量由 GX 全部转换（重新分配）验收。该工作流不验掉电行为。

build591 支持为保持 BOOL、WORD、INT、DWORD、DINT、REAL 设置、修改或清空手工软元件地址。文件模式使用 `file registered fx5u global bind-preflight` 和 `bind`，候选按实读填写 `name`、`expectedRowId`、`expectedType`、`expectedClass`、`expectedAddress`、`address`。保持类填写 `VAR_GLOBAL_RETAIN`，空地址填写空字符串。使用准确 Global ID、当前工程 SHA、登记 SHA 和 `--project-closed true`。提交后，再用 `file registered catalog labels` 核对声明与地址。

编辑器模式读取目标后，用 `daily label update --scope global --owner Global --name <标签名> --definition <JSON> --clipboard-policy preserve`。仅修改地址的定义例如 `{"分配(软元件/标签)":"D1036"}`。清空地址时将值置为 `""`。调配 D 地址时按实际类型确认完整占用。build595 已验无同表可校准标量地址时首次绑定保持 BOOL、WORD、INT、DWORD、DINT、REAL。build598 在已核验的同一 Global 网格文本控件持有焦点时，可单次关页重开并继续完整原生回读。

build645 对已确认提交的单一原生分配列编辑，在同一 Global 网格出现替换文本控件、工程和窗口身份仍匹配时，允许只做完整原生导出并与候选逐字节比较。该路径的回执含 `committedAssignmentReadbackOnly`。如果仍返回部分成功，先读取实际整表和保存状态，再决定后续步骤。正常关页回读的普通 DINT 三种操作及保持 DINT 首绑已实测。新分支使用既有现场记录回放和独立诊断构建校验，具体阶段见同包 `VALIDATION.json`。

### 局部表维护

build663 的局部常量新增、改值和删除使用专用批量入口，适用于已登记、保存关闭的现有 FX5U ST PRG。

~~~powershell
$constant = @(
  '--workspace',$workspace,'--project',$project,'--gx-controller',$controller,
  '--name',$program,'--object-id',$objectId,'--definition-file',$changes,
  '--expected-project-sha256',$projectSha,'--expected-registration-sha256',$registrationSha,
  '--project-closed','true','--json'
)
& $gx3 file registered fx5u prg constant-preflight @constant
& $gx3 file registered fx5u prg constant @constant
~~~

支持 BOOL、WORD、DWORD、INT、DINT、REAL、TIME、STRING[n]、WSTRING[n]。新增示例为 [{"operation":"add","name":"cBenchDelay","dataType":"TIME","value":"T#250ms","commentZhCn":"延时设置"}]。改值用 set 和 catalog labels 实际返回的 expectedRowId、expectedValue，例如 [{"operation":"set","name":"cBenchDelay","dataType":"TIME","expectedRowId":11,"expectedValue":"T#250ms","value":"T#400ms"}]。删除用 delete，保留旧行和旧值参数，省略 value。删除时检查保存的程序源，有同名引用时在写前拒绝。常量值都用 JSON 字符串。提交后用最新工程 SHA 回读完整表，GX 重新分配及保存关闭后再次回读。

编辑器使用 daily label patch-preflight/patch，以当前原生整表 SHA 和执行目标定位。新增可给 fields {"类":"VAR_CONSTANT","数据类型":"TIME","常数":"T#250ms","Chinese Simplified/简体中文":"延时设置"}。改值仅提交「常数」，删除前按需要先协调程序引用。原生整表导入会重建该局部表实例内部编号。实测结构数组、FB 实例、原有声明字段和设备地址保持。 ·

build65 的 `file registered fx5u local patch-preflight` 和 `local patch` 用于已关闭登记副本中一个普通 ST PRG 或 FB 的混合局部表。先从 `file registered catalog list` 取得对象 ID，从登记状态取得工程和登记 SHA。

```powershell
$edit = @(
  '--workspace',$workspace,'--project',$project,'--gx-controller',$controller,
  '--kind','PRG','--name',$program,'--object-id',$objectId,'--definition-file',$changes,
  '--expected-project-sha256',$projectSha,'--expected-registration-sha256',$registrationSha,
  '--project-closed','true','--json'
)
& $gx3 file registered fx5u local patch-preflight @edit
& $gx3 file registered fx5u local patch @edit
```

JSON 示例为 `[{"operation":"update","name":"iSamples","expectedType":"INT","lowerBound":0,"upperBound":11},{"operation":"add","name":"rBuffer","dataType":"REAL","lowerBound":1,"upperBound":4,"commentZhCn":"采样缓存"}]`。更名用 `newName`，删除用 `delete` 和旧类型，空 `commentZhCn` 清除简中注释。结构和 FB 实例可作为保留行，已存在结构数组可按旧类型更名。受支持的普通 VAR 标量类型也可用于一维数组，工程的实际约束仍由 GX 重新分配验证。正文需同时变化时，预检和应用均带同一 `--code-file`，由这个事务提交。手工分配、外部实例关系、多维数组和未验证的扩展字段有独立门禁。检查返回的完整声明、备份、事务日志和 SHA，再做 GX 保存重开及关闭档复核。

build722 对普通 ST PRG 局部 `VAR` 的 INT↔DINT 数组批次保留实例身份。使用 `file registered fx5u local patch-preflight/patch`，每项给出准确旧、新完整数组声明，各维界限一致，批次只改元素类型。CLI 仅清除目标数组旧自动分配。若原地址被其他投影使用，返回 `FileDirectLocalArrayAllocationShared`。同表有结构数组和 FB 实例时依然按原行回读。编辑器用 `daily label patch-preflight/patch --local-write-route native-type`，每条只填「数据类型」，按 MAIN 和完整原生表 SHA 定位。两种模式实测一维和三维同批往返。

build724 在相同入口支持普通 ST PRG 的一维和三维 `DINT`↔`REAL` 局部数组，原上下界和字宽保持。文件候选示例 `[{"operation":"update","name":"aSamples","expectedType":"ARRAY [0..11] OF DINT","dataType":"ARRAY [0..11] OF REAL"}]`。编辑器提交 `{"operation":"update","name":"aSamples","fields":{"数据类型":"ARRAY [0..11] OF REAL"}}` 的数组。若需协调正文，文件预检与提交带相同 `--code-file`，编辑器验证整表后用 `daily st write --clipboard-policy native` 对同一程序另行提交并完整回读。真实调用、共享地址和字面量类型由调用方核对，GX 验证重新分配结果。

build725 同一入口接受二维数组，可在同一 JSON 批次混合一至三维。二维示例为 `{"operation":"update","name":"aSamples2D","expectedType":"ARRAY [1..2,4..6] OF DINT","dataType":"ARRAY [1..2,4..6] OF REAL"}`。保持每个维度的确切上下界。文件模式保留原行和实例，只清除目标旧 LV，若原范围被其他投影使用则在提交前拒绝。编辑器仍按完整原生表 SHA 核对，并原位维护数据类型。

build731 增加普通 ST PRG 局部 `VAR` 的 WORD↔DWORD 同批改型，旧、新声明的所有上下界一致。文件候选示例为 `[{"operation":"update","name":"awGrid","expectedType":"ARRAY [1..2,4..6] OF WORD","dataType":"ARRAY [1..2,4..6] OF DWORD"}]`。需要协调正文时，文件模式在预检和提交带同一份 `--code-file`。编辑器用 `--local-write-route native-type` 更新整表指纹绑定的「数据类型」列，再按对象更新正文。重新分配后核对 WORD 每元素占一字、DWORD 每元素占两字、实例身份和完整正文。版本支持以同包 `VALIDATION.json` 为准。

build732 在同一入口增加 WORD↔INT、DWORD↔DINT 和 DWORD↔REAL 的同宽改型，可与同批的一至三维局部 `VAR` 合并。文件候选示例为 `[{"operation":"update","name":"aGrid","expectedType":"ARRAY [1..2,4..6] OF DWORD","dataType":"ARRAY [1..2,4..6] OF REAL"}]`。如配套正文需改字面量或运算，由调用方提供全文。保持原上下界、注释及实例身份，改型后用 GX 重新分配并回读实际首址。

build733 补齐 WORD↔DINT、WORD↔REAL、INT↔DWORD 和 INT↔REAL。对于现有普通 ST PRG 的局部 `VAR`，五种数值元素在一至三维及轴界保持的条件下使用同一文件和编辑器入口。文件候选填写完整旧、新类型，例如 `{"operation":"update","name":"aGrid","expectedType":"ARRAY [1..2,4..6] OF INT","dataType":"ARRAY [1..2,4..6] OF DWORD"}`。调用方需提交已校对的配套正文，并在 GX 重新分配后检查完整占用和自动地址。

build586 可在已有 PRG 普通 VAR 中一次更换标量数组的完整形状和元素类型。示例 `[{"operation":"update","name":"aBridgeRankProbe","expectedType":"ARRAY [0..1,1..2] OF INT","dataType":"ARRAY [0..1,1..2,2..3] OF REAL","commentZhCn":"调试用三维数组"}]`。整形状使用完整旧、新声明，独立轴参数省略。有 ST 引用时给 `--code-file` 提供已协调的完整正文。编辑器用 `daily label patch` 写原生「数据类型」列，再用 `daily st write` 更新正文。转换后回读完整声明、轴界和正文。该操作会重建目标 PRG 的自动实例编号。

build611 的普通 PRG `VAR` 可使用 `file registered fx5u local patch-preflight/patch --kind PRG` 按完整旧、新数组声明更新有界字符串。候选示例 `[{"operation":"update","name":"aNames","expectedType":"ARRAY [0..1,1..2] OF STRING[16]","dataType":"ARRAY [0..1,1..3] OF STRING[32]"}]`，可配合 `--code-file` 同笔提交全文。编辑器在原生 `daily label patch` 的「数据类型」列同样写 `STRING[N]`，再写完整 ST。实测二维容量 16、32，超限元素总容量及错旧轴在文件写前拒绝。保存重开后核对容量、各轴、简中注释和实际内存占用。

build612 在同一文件入口支持普通 PRG `VAR` 有界字符串数组的 `add` 和 `delete`。新增示例 `[{"operation":"add","name":"aNames","dataType":"ARRAY [0..1,1..3] OF STRING[16]","commentZhCn":"名称缓存"}]`。删除示例 `[{"operation":"delete","name":"aNames","expectedType":"ARRAY [0..1,1..3] OF STRING[16]"}]`。正文仍含准确目标名称时预检拒绝，需随同 `--code-file` 提供移除引用后的全文。编辑器用 `daily label patch` 先新增声明后写正文，删除时先恢复对应正文，再按最新原生整表 SHA 删除行。按实际文件和工具回执分阶段验证。

build613 将同一 PRG 局部文件入口扩展到 `WSTRING[N]`，支持新增、完整旧新形状更新和删除。实测 `ARRAY [0..1,1..3] OF WSTRING[16]` 变为 `ARRAY [0..1,1..4] OF WSTRING[24]`，旧类型需按回读填写为 WSTRING。编辑器同样使用方括号容量格式。ST 中可用双引号输入 Unicode 字面量，例 `aNames[0,4] := "工件";`。转换保存后核对正文、两个维度和实际分配。

build614 普通 PRG `VAR` 的 `TIME` 数组沿用 `fx5u local patch-preflight/patch --kind PRG`。示例新增 `[{"operation":"add","name":"aDelay","dataType":"ARRAY [0..1,1..3] OF TIME"}]`。扩界和删除从目录提供完整旧声明，写入可随 `--code-file` 提交正文。示例 `aDelay[0,3] := T#125ms;`。原生编辑器用同样的数组声明，先改表再写正文，删除时先移除正文引用。已验二维上界 3→4 和相应自动字占用。

build734 对同一普通 ST PRG 的局部 `VAR`，可同批调整一至三维 TIME、STRING 和 WSTRING 的上界并保留原实例。字符串可同时改同族容量，维数和全部下界保持。文件候选只填目标、完整旧声明和新声明，例如 `{"operation":"update","name":"aNames","expectedType":"ARRAY [1..2,4..5] OF WSTRING[8]","dataType":"ARRAY [1..2,4..6] OF WSTRING[12]"}`，预检和实际提交可带同一完整 `--code-file`。编辑器用 `daily label patch-preflight/patch --local-write-route native-type`，按整表 SHA 只写「数据类型」列。配套正文由调用方核对，GX 重新分配后确认容量、各轴、占用和实际自动地址。

build66 的 `--callers-file` 入口适用于[已被直接调用的 FB 内部标量维护](fb.md#文件模式维护已被调用的-fb)，预检和提交都传同一实例清单。

build64 可在已打开的同一局部表一次提交多条声明变更。先执行 `daily label list --scope local --owner <名称>`，取得 `table.sha256`。对 FB，先用 `daily fb read --name <名称> --fb-file <父文件>` 定位，随后给所有局部表命令添加 `--owner-kind FB`。

```powershell
$patch = @('--scope','local','--owner',$program,'--definition',$changes,'--expected-table-sha256',$tableSha)
& $gx3 daily label patch-preflight @common @patch
& $gx3 daily label patch @common @patch
```

已存在的无初值 DINT／REAL 标量 FB 输入和输出可用 `--local-write-route native-type` 通过原生类型单元格就地改型。 同一路径支持无初值的 INT↔REAL 和 DINT↔REAL 标量 FB 双向参数。 build698 也支持无初值、无地址的私有二维 INT／DINT 数组元素原位改型，两个维度的上下界保持一致。 build699 可在同一张表一次审核多个已知类型的更新并逐格提交。FB 提供 `--fb-file`，PRG 提供已有 `--execution-target`，两者均要求准确 PID、原生整表 SHA 和剪贴板保护。每条仅填写 `数据类型`，数组上下界保持。使用相同补丁重复提交可返回 `unchanged`。出现部分结果时先回读实际表并核对逐格回执。见 [FB 命令](fb.md)。

变更 JSON 按实际原生表头给出，例如 `[{"operation":"update","name":"Samples","fields":{"数据类型":"ARRAY [0..9] OF INT"}},{"operation":"delete","name":"Retired"},{"operation":"add","name":"bReady","fields":{"类":"VAR","数据类型":"BOOL"}}]`。更名用 `标签名` 字段。应用一次提交，并按行序核对全部导出字段。调用者负责配套正文和引用。返回部分成功时先用原生回读确认实际状态，之后单独进行转换和保存。

对 ST 程序一次追加多行 BOOL 并补齐简体中文注释时，使用 [原生整表导入](fx5u-aoi.md#局部标签批量维护)。先导出并绑定基线 SHA。整表导入使用 `--clipboard-policy preserve`。

```powershell
& $gx3 daily label list @common --scope local --owner 'ActualProgram'
& $gx3 daily label add @common --scope local --owner 'ActualProgram' --name 'SeqValue' --definition 'E:\GX Trial\inputs\label-add.json'
& $gx3 daily label update @common --scope local --owner 'ActualProgram' --name 'SeqValue' --definition 'E:\GX Trial\inputs\label-update.json'
& $gx3 daily label delete @common --scope local --owner 'ActualProgram' --name 'SeqValue'
```

先读本次实际表头，JSON为原生列名到字符串值的对象。例如当实际中文表头相同时，局部新增`{"类":"VAR","数据类型":"INT","注释":"顺序值"}`，更新`{"数据类型":"DINT"}`；局部新增未给字段为空，修改未给单元格和其他行按原字节保留。不要猜其他语言表头或把JSON数值当字符串。

PRG为默认owner；FB声明使用相同操作并显式增加`--owner-kind FB`：

```powershell
& $gx3 daily label list @common --scope local --owner 'NewProofFb' --owner-kind FB
& $gx3 daily label add @common --scope local --owner 'NewProofFb' --owner-kind FB --name 'SeqValue' --definition 'E:\GX Trial\inputs\fb-label-add.json'
& $gx3 daily label update @common --scope local --owner 'NewProofFb' --owner-kind FB --name 'SeqValue' --definition 'E:\GX Trial\inputs\fb-label-update.json'
& $gx3 daily label delete @common --scope local --owner 'NewProofFb' --owner-kind FB --name 'SeqValue'
```

以上新增/修改/删除是互相独立的操作示例，按实际存在状态选择，不整段盲执行。`--owner-kind FB`仅用于`scope local`；不能用`--kind FB`替代，也不能把`--fb-file`传给标签命令来假定完成绑定。完整FB接口/内部声明与初值限制见[FB参考](fb.md)。完整表导入后其他行和未指定字段仍须逐字节保持，不自动配套修改正文或引用。

全局使用 `--scope global`，owner 为实际全局表名。build54 的目标行写入默认保护剪贴板。剪贴板快照无法验证时命令停止，显式 `--clipboard-policy replace` 须已获得本次覆盖授权。

```powershell
& $gx3 daily label list @common --scope global --owner 'ActualGlobalTable'
& $gx3 daily label add @common --scope global --owner 'ActualGlobalTable' --name 'ReadyFlag' --definition 'E:\GX Trial\inputs\global-add.json'
```

- 首版全局表须非空且不超过256行，不能新建全局表。
- 全局新增 JSON 例如 `{"类":"VAR_GLOBAL","数据类型":"BOOL"}`。类可省略或断言 `VAR_GLOBAL`。创建后用 `daily label update --scope global` 维护现有标签的简中注释和手工分配。使用实际显示详细列的 Global 表，CLI 会以原生导出的独立参考值校准列。初值请求会进行原生 CPU 预检，FX5 返回 `DailyInitialValueUnsupportedForCpu`。
- 更新 JSON 示例 `{"Chinese Simplified/简体中文":"技术测试标签","分配(软元件/标签)":"M1450"}`。空字符串清除对应字段。普通标量 BOOL 使用 M，字或双字类型使用 D，实机已验 BOOL/M 和 INT/D。清除旧分配后再单独改型。`地址` 列由 GX 管理。提交前由调用者核对项目内实际设备占用、CPU 锁存区和业务引用，提交后执行 GX 转换并保存重开。
- 全局新增逐字节核对本次写前的旧完整行，只增加一行并核对显式字段。其他新行字段由 GX 填入并报告，其中简中注释可能沿用上一行。该操作会关闭并重开标签编辑器。更新／删除要求完整实际 CSV 等于候选，不能归一化旧字段。build55 的验收状态见包内 `VALIDATION.json`。

## 简单结构体

已打开的已登记 FX5U 测试副本可用 `daily structure append --name ST_AOI_COMM --pid <GX PID> --definition <JSON> --clipboard-policy preserve`。候选例如 `{"name":"bNewMember","dataType":"BOOL","commentZhCn":"用途说明"}`。当前范围为直接 `Global.stComm` 实例、未手工分配的既有末行以及明确的简中列。BOOL 和 DINT 均已实测。build314 同一编辑器命令也可用于已核对的未实例化扁平类型，带简中 DINT 已验。文件模式 `fx5u struct append` 使用带 `comment` 的 BOOL 数组一次追加。成功返回追加后的完整定义和实时绑定对照；工程仍待 GX 重新分配、保存重开及磁盘回读。发生部分结果时先回读，避免重复追加。

build69 在同一实例布局增加 `daily structure rename-member|retype-member|delete-member`。build313 同一命令也覆盖已核对的未实例化扁平结构，实测 BOOL 更名、BOOL→DINT 与 DINT 删除。编辑器原生改型保留 RowID，GX 可能重建改型行的 InstanceID。沿用上面的工程、PID、名称、候选和剪贴板参数，另外传入 `--gx-controller` 指向匹配的 GX ProjectController 原生库。三个 JSON 示例依次为 `{"name":"diProbe","expectedType":"DINT","newName":"diProbeRenamed"}`、`{"name":"diProbeRenamed","expectedType":"DINT","dataType":"BOOL"}`、`{"name":"diProbeRenamed","expectedType":"BOOL"}`。

从已保存的工程状态开始。命令核对旧类型和实时地址，扫描已保存 ST 及梯形图中的成员名和整个实例的用法。发现相关引用或目标有手工地址时返回写前拒绝。调用者负责协调语义和未保存的源代码。每步检查完整结构画面和实时实例地址，最后由 GX 重新分配、保存重开并进行磁盘回读。

文件模式使用 `file registered fx5u struct patch-member-preflight` 和 `patch-member`。传入关闭副本、最新工程 SHA、登记 SHA、结构名称、目录对象 ID 和 `--definition-file`。候选例如 `{"operation":"retype","name":"diProbe","expectedType":"DINT","dataType":"BOOL"}`；改名用 `"operation":"rename"` 与 `newName`，删除用 `"operation":"delete"`、名称和旧类型。预检返回实际目标、源代码检查范围和将清除的自动分配数，原文件保持。提交后先用 `file registered catalog labels --kind STRUCT` 完整回读，再做 GX 重新分配与保存重开。

入口检查扁平定义、无实例或一个直接 Global 实例的原生关系。目标手工地址走单独的绑定维护入口。改名保留原自动地址，改型及删除仅清理识别通过的目标自动地址。每一步使用本次实际写后或保存后的最新工程 SHA。

### 独立导入复合结构体

文件模式从同谱系、已保存关闭的原生供体导入单独的用户结构体，供体结构需处于已验证的普通未转换布局。先用目录查得供体对象 ID。保留目标工程的原程序和标签。只有明确传入 `--include-missing-structures true` 时才随同导入缺少的元素结构。重名或指纹不一致时退出，保留当前工程。

```powershell
$import = @('--workspace', $workspace, '--project', $project, '--gx-controller', $controller,
    '--source-project', $donorProject, '--expected-source-sha256', $donorSha,
    '--name', $structureName, '--object-id', $donorStructureId, '--project-closed', 'true',
    '--expected-project-sha256', $projectSha, '--expected-registration-sha256', $registrationSha,
    '--include-missing-structures', 'true', '--json')
& $gx3 file registered fx5u struct import-preflight @import
# 核对预检中的定义、依赖及指纹后，提交一次
& $gx3 file registered fx5u struct import @import
```

写后使用 `file registered catalog labels --kind STRUCT` 读回两个结构，然后由 GX 重新分配、保存关闭并重开核对。编辑器模式使用已有 `daily structure create --clipboard-policy preserve`，依赖在前，外层定义在后，两个命令分别提交和回读。

### 删除无引用的复合结构体

在已登记的 FX5U 关闭副本，先用 `file registered catalog list` 取得结构对象 ID。两个命令共用以下参数。提交返回写后 SHA、备份和事务日志。发现已保存声明使用目标类型或保存的 ST／梯形图可能引用它时，文件模式会拒绝。核对目标从目录消失、元素类型仍存在，再运行 GX 重新分配、保存关闭及重开回读。

```powershell
$remove = @('--workspace', $workspace, '--project', $project, '--gx-controller', $controller,
    '--name', $structureName, '--object-id', $structureId, '--project-closed', 'true',
    '--expected-project-sha256', $projectSha, '--expected-registration-sha256', $registrationSha, '--json')
& $gx3 file registered fx5u struct delete-object-preflight @remove
# 核对预检结果和当前工程指纹后提交
& $gx3 file registered fx5u struct delete-object @remove
```

编辑器模式使用 `daily structure delete --name <结构体名> --pid <GX PID> --clipboard-policy preserve`，并提供工作区与准确工程路径。由调用方先核对引用。命令自动将唯一目标滚动到可见位置，保留原始 XML 和工程备份，提交后回读完整结构目录。保存、重新分配和重开是独立步骤。

build127 还覆盖没有外部使用的二维结构元素数组。文件模式沿用 `patch-member-preflight/patch-member`。例如 `{"operation":"delete-array","name":"Readings","expectedType":"BridgeDepAlias","dimensions":[{"lowerBound":1,"upperBound":2},{"lowerBound":5,"upperBound":9}]}` 删除中间数组成员，保留后续成员的 RowID 和实例 ID。编辑器模式用 `daily structure update` 追加数组或改界，再用 `daily structure delete-member --gx-controller <DLL> --definition <JSON> --clipboard-policy preserve` 删除，候选省略 `operation`，其余名称、类型和各维边界一致。写后先完整回读，再做 GX 重新分配、保存重开。

build128 文件模式支持在已引用结构体中间插入和删除数组。使用同一 `patch-member-preflight/patch-member` 入口，新增候选为 `{"operation":"insert-array","name":"AuxReadings","afterMember":"Readings","expectedType":"BridgeDepAlias","dimensions":[{"lowerBound":0,"upperBound":1},{"lowerBound":2,"upperBound":3}]}`。删除候选改为 `delete-array` 并省略 `afterMember`。保存的源码仍引用目标时两种模式均写前拒绝。文件模式保留原成员 RowID 和实例 ID，GX 重新分配可能调整自动地址。编辑器用完整 IEC XML 指定插入位置，已观察到 GX 重建后续 RowID。随后可用 `daily structure delete-member` 原生删除中间数组并保留当时的其他成员 ID。

build129 增加 `daily structure insert-array --name <结构体> --definition <JSON> --gx-controller <DLL> --clipboard-policy preserve`，同时传入明确的工作区、工程路径和 GX PID。JSON 使用 build128 文件候选的 `name`、`afterMember`、`expectedType` 和 `dimensions`，省略 `operation`。入口先核对已保存使用关系、原生锚点、类型格文本和位置。实测覆盖无备注的数组或 INT 锚点、二维及三维数组与扁平结构元素。build712 补验带单条可见简中注释的 INT 锚点。省略注释时，原行注释保留，新行无注释。build713 在两种 `insert-array` 候选中接受可选字段 `"commentZhCn": "三轴采样窗口"`。仅限单行 1 至 32 个 BMP 字符，文件事务写原生列 16，编辑器核对目标列和原生继承值后填写。已验简中列为空和 INT 锚点含单条简中注释两种布局。锚点含其他语言或未知原生布局时会拒绝。GX 原生读取验证名称和类型，剪贴板序号保持一致。提交后执行 GX 重新分配和保存重开，再核对完整声明与原实例身份。仅在明确舍弃独立副本的未保存试验时，用 `editor validation-step --action confirm-discard-close --registered-copy true` 处理已出现的保存确认。

build130 另支持 `lowerBound`，两种新端点至少一项有变化。未提供的新端点沿用同一维的已校验旧端点。例如 `{"operation":"resize-array","name":"Readings","expectedType":"BridgeDepAlias","dimension":2,"expectedLowerBound":5,"expectedUpperBound":7,"lowerBound":4}`。原生编辑器可使用 `daily structure resize-array --name <结构体> --definition <JSON> --gx-controller <DLL> --clipboard-policy preserve`，候选省略 `operation`。通过原生类型格和完整导出核对所选维及其他成员。做 GX 重新分配和保存重开，再核对实例及设备分配。文件模式保留原实例 ID。编辑器模式在已验样本重建目标数组的实例 ID，保留使用关系。

### 局部多实例结构体追加

build72 的 `file registered fx5u struct append-local-preflight` 和 `append-local` 沿用上面的工程、指纹和对象参数，`--definition-file` 为单个 JSON，例如 `{"name":"bLocalProbe","dataType":"BOOL"}`。预检返回直接使用方、嵌套使用方及将生成的实例节点数量。用于无手工地址的扁平结构定义，使用方为已能核对的局部 PRG／FB 声明及其至三级实例根。

编辑器模式使用 `daily structure append --name ST_CC --definition <JSON> --gx-controller <DLL> --pid <PID> --clipboard-policy preserve`。适用同一保存起点和局部使用方图。未给注释时，要求原末行没有可能被继承的注释；显式写简中时须能核对当前原生简中列。本轮实机类型为 BOOL。两种模式均要求检查全表、以 GX 重新分配并保存重开，另行核对实际实例与自动地址。

build73 对同一已验证局部使用图开放现有的 `patch-member-preflight/patch-member` 和编辑器 `rename-member/retype-member/delete-member`。候选和指纹参数沿用上节。提供完整保存起点，先确认成员名和现有类型。预检核对全部直接及三级分支和实际 LV 分配，发现保存源直接引用时拒绝。改名保留自动分配；改型和删除清除目标的已识别自动分配，GX 重新分配后按分支核对。当前实测为无手工地址的 BOOL 尾成员改名及 BOOL→DINT，和已转换 DINT 尾成员删除。

build74 的文件模式 `file registered fx5u struct order` 可用于同一已证明的局部使用图。沿用结构体身份和关闭工程指纹参数，`--order-file` 传完整 TSV，列为「当前GX行」「目标结构体行」「标签名」「数据类型」。数据类型按目录回读填写，例如 `STRING[40]`。两个顺序列各覆盖 1 到成员总数，按 RowID 保留已有字段和实例关系。编辑器模式中间成员维护沿用上节命令，重排单独验收。

在 GX 1.128J 已实测五成员嵌套数组同时有手工 D/M 组的情形。执行 `daily structure update` 或 GX 网格 CSV 全表导入后，声明顺序已改变，126 个手工路径却从未保存工程中消失。此布局目前只有文件模式完成保留地址及实例身份的跨组重排验收。build431 编辑器结果的声明回读范围不包括软元件分配。build434 对改变既有成员相对顺序的 IEC 更新查验保存使用图，受影响的嵌套 Global 数组已有手工绑定时，在导入前返回 `DailyStructureOrderBoundNestedUnsupported` 并列出变量和行。检查需要已保存的工程。

```powershell
& $gx3 daily structure read @common --name 'ActualType'
& $gx3 daily structure create @common --name 'NewType' --definition 'E:\GX Trial\inputs\NewType.xml'
& $gx3 daily structure update @common --name 'ActualType' --definition 'E:\GX Trial\inputs\ActualType.xml'
& $gx3 daily structure delete @common --name 'ObsoleteType'
```

输入必须为完整单结构IEC61131-10 XML；TC6导出只能作为原始证据，不能改后缀当作IEC导入。以下沿用本机已成功原生导入输入的完整形状，替换了示例名称和时间。按实际工程/结构/成员替换对应字段；其他GX版本仍须以其实际接受/回读及编译为准，不意味着任意厂商元数据都已覆盖：

```xml
<?xml version="1.0" encoding="utf-8"?>
<Project xmlns="www.iec.ch/public/TC65SC65BWG7TF10"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         schemaVersion="1.000"
         xsi:schemaLocation="www.iec.ch/public/TC65SC65BWG7TF10 GXW3_IEC61131_10_Ed1_0_ForGXW3.xsd">
  <FileHeader companyName="GxWorks3Bridge" companyURL="" productName="Daily CLI trial" productVersion="preview"/>
  <ContentHeader name="IndependentCopy" creationDateTime="2026-11-03T12:00:00+08:00"/>
  <Types><GlobalNamespace><DataTypeDecl name="NewType"><UserDefinedTypeSpec xsi:type="StructTypeSpec">
    <Member name="IsActive"><Type><TypeName>BOOL</TypeName></Type></Member>
    <Member name="SeqValue"><Type><TypeName>INT</TypeName></Type></Member>
  </UserDefinedTypeSpec></DataTypeDecl></GlobalNamespace></Types>
  <Instances/>
</Project>
```

此试用包另可投影明确的IEC`STRING[N]`/`WSTRING[N]`，例如`<TypeName>STRING[40]</TypeName>`；解析器支持的TC6形状`<string length="40"/>`对应基础类型和独立容量字段`stringLength:40`。本机FX5U独立副本的19成员结构及40容量已有原生写入、即时回读及保存重开回读证据；全部转换的具体结果以同包VALIDATION为准，WSTRING及其他环境不自动算通过。回读必须核对容量；未给容量的`null`不等于已确认40，不能删长度后仅比较STRING。编辑器显示、原生标签CSV与IEC输入的写法可能不同，不把这里的IEC写法直接猜成标签JSON类型值；中文编码或运行时截断行为另验。

准确结构体编辑器已打开时，读取可直接绑定该原生窗口，并核对实际导出的结构名。未打开时沿标签、结构体和准确对象定向导航。build121 查到目标行在视口外时先滚动并重新获取位置和行序，目录或对象不唯一时停止。

成员可以使用简单类型名、已定义的用户结构，或 `ARRAY[1..4] OF INT` 形态的一维标量数组。build114 已验编辑器创建和原生导出回读数组，比较元素类型与显式上下界。结构回读也比较结构名、有序成员名、类型和显式字符串容量，并保留原始 XML。build115 已验 `ARRAY[1..4] OF BridgeDepAlias` 形态的结构元素数组。先在目标有对应元素类型，再以原生 TC6 回读核对元素名称与上下界。build116 已验 `ARRAY[1..2,5..7] OF BridgeDepAlias`，编辑器读回比较各维的上下界。第一维仍以 `lowerBound` 和 `upperBound` 表示，其余维列于 `additionalDimensions`。build148 已验 `ARRAY[1..2,5..7,0..1] OF BridgeDepAlias` 的独立 IEC 创建，以及从同谱系原生供体通过 `struct import-preflight/import` 复用元素类型并导入，GX 重新分配和保存重开回读通过。build149 已验两个 ST 局部实例的第三维上界从 1 改为 2，两种模式均完成重新分配、保存及重开回读。两种模式亦已验无引用三维成员删除及分配清理。文件预检按成员名保守检查已保存源码，可能一并列出不同类型中的同名成员。更多维数及厂商元数据、注释等价仍待验。build314 已在未实例化扁平结构实测完整 IEC 带简中重排。编辑器 IEC 替换保留 8／8 个原 RowID 与 0／8 个原定义 InstanceID。 文件 `fx5u struct order` 保留全部成员原生身份。更新使用明确完整定义，AI应基于实际读取准备完整目标定义。删除不预先扫描或改其他引用。

### 已引用的结构元素数组改界

文件模式用 `file registered fx5u struct patch-member-preflight` 和 `patch-member`。传入结构名、对象 ID、最新工程和登记 SHA、`--project-closed true`、`--gx-controller` 和 `--definition-file`。候选例如 `{"operation":"resize-array","name":"Readings","expectedType":"BridgeDepAlias","dimension":2,"expectedLowerBound":5,"expectedUpperBound":7,"upperBound":9}`。维号从 1 开始。文件事务只改选定维边界，核对旧边界和依赖，保留行及实例 ID。结构实例使用手工地址时走另行核对，当前已验布局为局部 PRG 和 FB 的 IN_OUT。编辑器用 `daily structure update` 提交完整单结构 IEC XML，并通过原生导出回读。之后在 GX 重新分配并保存重开，再用 `catalog labels --kind STRUCT` 核对各维、类型和完整定义。调整边界时由调用方负责核对 ST 下标。

build122 同一文件入口可用 `append-array` 和 `delete-array`，例如 `{"operation":"append-array","name":"AuxReadings","expectedType":"BridgeDepAlias","dimensions":[{"lowerBound":0,"upperBound":1},{"lowerBound":2,"upperBound":3}]}`。删除传原名、原元素类型及原各维边界。只维护局部 PRG／FB 使用的无手工地址结构体，元素是现有扁平用户结构，新增和删除的实测位置为表尾。删除前检查保存的 ST 和梯形图引用，只清理目标成员的已核对自动分配。编辑器新增用 `daily structure update` 提交完整单结构定义。删除用 build123 的 `daily structure delete-member --gx-controller <DLL>`，候选给出 `name`、`expectedType` 和 `dimensions`。原生名称单元回读不修改剪贴板。完整 XML 替换移除结构数组时会在写前拒绝。两种模式均经 GX 重新分配和保存重开回读。

## 结果与恢复目录

build784 在结构体 XML 导出恢复时，核对同一工程、编辑器和原生通知。即使主窗口已恢复可用，也会等已知「已中止导出」通知消失再报告就绪。收到 `StructuredExportUnverified` 时可查看 `error.details.cause.recovery`。若返回 `main-ready` 且 `partial=false`，先核对原工程及对象，再单独重读；写入结果不明时按事务回执续办。

daily每次在`<workspace>/experiments/daily-cli/<操作ID>/`留证。写操作在变更前生成磁盘工程备份与`recovery.json`，核对源复制前/后及副本SHA-256/长度一致；失败在对象写入前停止。目标before/candidate/after与完整原始导出另存。磁盘备份只覆盖已保存版本，不能代替所有未保存IDE状态。

成功写入仍返回`not_saved`、`savePerformed=false`、`compilation=not_run`。保存重开/编译结果需另记用户或computer use来源。保存后hash变化正常；不从hash推断格式或语义正确。partial时保留目录与现场，不自动恢复或重试。

删除在最终顺序复核期间失去前台时，先查同次操作目录的 `native-result.json`、`execution-after.json`、`recovery.json` 和错误回执。若原生结果已核对单次确认、目标数据及草稿缺失，且 `savePerformed=false`，后续从同一窗口与保存档身份重新核对目标文件及同伴顺序，按已授权的转换和保存步骤续办。保留原删除回执，避免再次提交删除。共享保存档只反映磁盘状态。

## 原生库 FB 定义

显式导入、预检和磁盘回读见[三菱原生库 FB 定义](mslm-library-fb.md)。build900 通过 GX 导航树按名称导入已验证库中的 `MC_Stop_CCLinkIEFBasic_F`、`MC_Halt_CCLinkIEFBasic_F` 与 `MC_MoveVelocity_CCLinkIEFBasic_F` 定义。

## 已有 MAIN 程序

用 `daily st order --execution-target MAIN` 获取完整列表。用 `daily st move --name <PRG> --execution-target MAIN --execution-order <一基位置>` 移动指定现有程序。成功返回变更前后的完整顺序，随后按任务要求转换和保存。

build615 在 `daily st write --execution-target MAIN` 和显式限定 PRG 执行文件的局部标签操作中，对写入前的坐标状态不明或导航选择超时最多重新定位一次。重定位前核对同一 GX 窗口仍在前台、保存档指纹和剪贴板序号一致、没有弹窗或冲突输入。若命令返回 `partial=true` 或提交结果不明，先只读核对正文、完整标签表和保存状态再决定后续操作。

`daily st delete --kind PRG --name <PRG> --execution-target MAIN` 在原生删除前留存正文和声明，核对完整 MAIN 顺序、目标成员身份和正文指纹，删除后再核对剩余程序顺序。MAIN 仅剩一个程序时，此入口在提交前拒绝。

## FX5U Global.stComm 设备分配

已手工绑定的结构体改型默认使用 preserve。build148 支持在 daily structure retype-member 传入 `--clipboard-policy native`，原生单元格核对旧类型后进行免剪贴板改型，实测包括 INT／DINT 和 WORD／DWORD 双向调整。首地址与非目标记录通过原生回读。GX 可能重建目标实例编号，需保留目标编号时可用已验收的文件改型入口。

在已登记并打开的 FX5U 独立副本上使用 `daily stcomm read`、`preflight`、`inspect-cells` 和 `apply`。每次提供 `--workspace`、`--project` 和准确的 `--pid`。除 `read` 外，还需提供 `--gx-controller` 和工作区内的 `--definition` JSON，例如 `[{"name":"bExample","expectedAddress":null,"address":"M1451"}]`。现有绑定用实际旧首地址，解绑时将 `address` 设为 `null`。

`preflight` 核对旧地址、最终重叠和锁存区。`inspect-cells` 额外核对 GX 中的行号、成员名和地址编辑控件。`apply` 经同样核对后提交一次，立即原生回读，工程仍待转换和保存。此路径使用 GX 前台及本机英文 OCR，地址通过原生编辑控件输入，无需换剪贴板。若提交后回读失败，先运行 `read` 核对当前状态。

两个同类型双字成员互换时，将两项旧首地址和对调后的新首地址放入同一个 JSON。预检按每项两个字检查最终占用。`apply` 在同一设置框先清旧地址，再填新地址并一次确认。

在 build80 中使用 `daily structure rename-member` 或 `delete-member` 维护带手工地址的 `ST_AOI_COMM` 成员时，候选须带 `expectedAddress`。例如 `{"name":"bProbe","expectedType":"BOOL","newName":"bProbeRenamed","expectedAddress":"M1453"}`。删除的候选省略 `newName`。编辑器核对现有首地址、类型和保存源码引用，更名回读验证保留原地址，删除回读验证该成员及地址记录已移除。之后在 GX 重新分配并保存重开。build81 加入已绑定字／双字标量改型，示例为 `{"name":"wProbe","expectedType":"WORD","dataType":"DWORD","expectedAddress":"D954"}`，预检完整检查 D954–D955、锁存范围和保存源码引用。GX 原生改型清除目标绑定时，CLI 核对其他字段后原生恢复同一首地址。已实测 WORD↔DWORD 与 INT↔DINT，扩宽占用 D954–D955，缩型保留 D954 首地址并释放 D955。文件模式使用 `file registered fx5u struct bindings retype-member-preflight` 和 `retype-member`，先读取登记 SHA、工程 SHA 和实际操作对象。返回 partial 时先回读当前类型和地址。build143 的结构体标量更名和未手工绑定的 BOOL／DINT 改型使用原生单元格输入，核对目标行、原值和剪贴板序号。可以按成员名维护中间行。build144 的 delete-member 也通过原生单元格核对选中行并执行删除，已手工绑定的示例仍需提供准确旧地址。build145 在 Global 已实例化结构中免剪贴板尾追加 BOOL 或 DINT 及简中注释。现有结构的重排可供给完整 IEC 定义调用 `daily structure update`，按名核对原成员类型和注释、外部实例及手工地址。GX 导入会重建结构体自身的定义实例记录。要求这些内部编号也保留时，已验证文件入口 `file registered fx5u struct order`。

编辑器模式在已经打开的独立 FX5U 测试副本上向现有 `ST_AOI_COMM` 插入并绑定一个成员。JSON 示例为 `{"name":"diMatrixInsertedBound","dataType":"DINT","commentZhCn":"中间成员双字绑定验收","afterMember":"bDebugRequest","address":"D954"}`。按成员名定位，输入不需要手填行号。支持的实例是唯一普通 `Global.stComm`，build84 实测 DINT 加 D 地址。

```powershell
gx3 daily structure insert-bound-preflight --workspace $workspace --project $project --pid $gxPid --name ST_AOI_COMM --gx-controller $controller --definition $candidate --clipboard-policy preserve --json
gx3 daily structure insert-bound --workspace $workspace --project $project --pid $gxPid --name ST_AOI_COMM --gx-controller $controller --definition $candidate --clipboard-policy preserve --json
```

预检核对保存档和当前结构表、完整地址占用、CPU 锁存范围及原有实例。提交会重新预检，再让 GX 插入、绑定并回读，结果需另行重新分配、保存关闭和重开。两步之间若失败并返回 `partial=true`，先回读成员与地址，按证据处理本次结果。

`insert-bound` 同样接受 `{"afterMember":"bDebugRequest","members":[...]}`。数组顺序是落盘顺序，每项提供 `name`、`dataType`、`commentZhCn`、`address`。例如

```json
{
  "afterMember": "bDebugRequest",
  "members": [
    {"name":"bMatrixBatchEnable","dataType":"BOOL","commentZhCn":"批量插入位地址","address":"M1453"},
    {"name":"rMatrixBatchReal","dataType":"REAL","commentZhCn":"批量插入实数双字","address":"D956"}
  ]
}
```

build85 已实测混合 BOOL、INT、WORD、DINT、DWORD、REAL。M 为 BOOL，D 为其余五种类型，按声明核对一字或两字。文件模式在同一已登记闭档副本上使用 `file registered fx5u struct bindings insert-after-preflight` 和 `insert-after`。提供 `--after-member`、包含新增及原成员全部行号和地址的 `--binding-file`，以及有序的 `--definition-file` JSON 数组，每项 `name`、`dataType`、`comment`。同时提供 `--project-closed true`、`--gx-controller`、`--structure-id`、`--global-id`、最新 `--expected-project-sha256` 与 `--expected-registration-sha256`。

## FX5U Global 结构体实例

文件模式用 `file registered catalog list` 取得 Global 与既有结构类型的 ID，再用 `file registered catalog labels --kind GLOBAL` 取得当前行 ID。关闭已登记的副本后执行预检，再以同一指纹提交。候选用 `add`、`comment` 或 `delete`。注释和删除指定 `expectedRowId`，删除前核对手工地址和已保存程序引用。清空简中注释用 `operation: comment` 和 `"commentZhCN":""`；编辑器更新定义传 `{"Chinese Simplified/简体中文":""}`。两种模式在已绑定 `stComm` 上均通过验收，GX 保存后仍保留空文本列 16。

```powershell
$opts = @('--workspace',$workspace,'--project',$project,'--gx-controller',$controller,
  '--project-closed','true','--expected-project-sha256',$projectSha,
  '--expected-registration-sha256',$registrationSha,'--object-id',$globalId,
  '--definition-file',$definition)
& $gx3 file registered fx5u global structure-preflight @opts --json
& $gx3 file registered fx5u global structure @opts --json
& $gx3 file registered catalog labels --workspace $workspace --project $project --gx-controller $controller --kind GLOBAL --name Global --object-id $globalId --expected-registration-sha256 $registrationSha --json
```

新增候选示例。用目录返回的实际结构 ID 替换示例值。

```json
{"operation":"add","name":"stBridgeGlobalProbe","dataType":"BridgeMultiArrayShape","typeObjectId":"cc839bd6917c1fc1","commentZhCN":"结构实例"}
```

编辑器模式用 `daily label add --scope global --owner Global --name stBridgeGlobalProbe --definition <JSON> --clipboard-policy preserve`。新增 JSON 为 `{"类":"VAR_GLOBAL","数据类型":"BridgeMultiArrayShape"}`。当前免剪贴板新增要求表尾为普通类且无手工地址。记录完整回读后，在 GX 重新分配、保存关闭并重开核对。

编辑器用 `daily label update --scope global --owner Global --name stBridgeGlobalProbe --definition <JSON> --clipboard-policy preserve` 写入简中列，JSON 为 `{"Chinese Simplified/简体中文":"结构实例"}`。build252 另验收已有手工绑定的 `Global.stComm`：同一命令只传简中列，保留全部绑定；完成整表回读后再转换和保存。若返回部分成功，先核对实际工程，不能重复提交。用 `daily label delete --scope global --owner Global --name stBridgeGlobalProbe --clipboard-policy preserve` 删除已确认无引用无手工地址的实例，再核对完整表并完成 GX 转换和保存重开。

### Global 结构元素数组

用上面的文件命令及同样的工程、对象和指纹选项提交。新增在候选里加 `"dimensions":[{"lowerBound":1,"upperBound":2}]`。例如用目录中的结构 ID 创建 `ARRAY [1..2] OF ST_CC`。

```json
{"operation":"add","name":"aCylinder","dataType":"ST_CC","typeObjectId":"<目录中的结构ID>","dimensions":[{"lowerBound":1,"upperBound":2}],"commentZhCN":"气缸实例数组"}
```

改界用 `operation=resize`，传 `expectedRowId`、`expectedDimensions` 和新 `dimensions`。注释和删除传 `expectedRowId` 和 `expectedDimensions`。更新工程 SHA 后再做下一次写入。改界和删除须通过已保存源引用及手工地址检查。

编辑器用 `daily label add/update/delete --scope global --owner Global --name aCylinder`。新增和改界的定义为 `{"数据类型":"ARRAY [1..2] OF ST_CC"}`，改界时替换为目标边界。改界或删除前 CLI 导出原生 XML 核对每个索引的自动成员分配，调用方先确认程序引用。实测范围含一维及三维 ST_CC、二维 ST_AxisInput，以及元素内部含二维派生数组的 BridgeMultiArrayShape。嵌套数组可从原生 XML 完整核对自动地址时，支持扩界、缩回及删除。build674 实测普通 `BridgeThreeAxisShape` 外层 `[1..2]` 到 `[1..3]` 再缩回，内层为 `[1..2,5..7,0..1]`。软元件区展开时，CLI 按原生窗口关系确认上方声明表。逐元素手工地址和其他嵌套布局仍待验。

build830 用既有 `daily label update --scope global --owner Global` 缩小已核验无手工分配的结构数组。正式提交后保持原 Global 标签页，在原窗口和网格仍能核对时完整导出并比较整表。实际验收了内层三维、普通与保持实例共用定义的布局，外层 `[0..2]` 缩至 `[0..1]`，原行、投影和简中注释保持。结果为部分状态时先核对实际对象和保存指纹。转换确认已观察到原生进度但未返回计数时，保存后用 `file registered catalog conversion` 核对新归档日志，再重开完整回读。

#### 保持 Global 结构元素数组

文件新增用 `"declarationClass":"VAR_GLOBAL_RETAIN"`。对已有保持数组改注释、改界或删除，传 `expectedRowId`、`expectedDimensions` 和 `"expectedClass":"VAR_GLOBAL_RETAIN"`。往返类别时用 `"operation":"migrate-class"`，同时给出旧类 `expectedClass` 和新类 `declarationClass`，沿用相同的结构对象 ID、旧边界和工程指纹。

编辑器新增时在定义中传 `{"类":"VAR_GLOBAL_RETAIN","数据类型":"ARRAY [1..2] OF ST_CC"}`。已有数组的类别往返用 `daily label update` 传仅含 `类` 的定义。改界或删除先核对原生 XML 中对应类别和各索引自动地址。已实测有保持标签的工程中一维 ST_CC、二维 ST_AxisInput，验证覆盖 GX 重新分配和保存重开。 零保持标签的已验 FX5U 配置也已验证三维 ST_CC 的首建、缩界、类别往返及删除。 已有保持标签的工程另验内含三维派生数组的 BridgeThreeAxisShape 外层扩界及类别往返；三项保持数组在此配置下出现 `0x12012015` 容量预警，按 GX 结果记证。build676 的 `file registered fx5u global array-device-read` 可核对已转换、无手工地址的两项与三项外层五成员布局，分别回读 104／156 条保持自动地址。带 `expectedClass: VAR_GLOBAL_RETAIN` 并提供准确名称、行及类型对象 ID。build677 支持这个布局外层两项且全自动时首次绑定 D（偏置 64）或 M（偏置 16），完整投影范围须在 CPU 锁存区内。绑定后转换保存再回读。已绑定的同值候选返回无变化。build678 支持从已转换的仅 D 或仅 M 保存档补绑缺失组，逐路径保留已绑定组。build679 支持两个手工组均已转换保存时，分别改绑或解绑其中一个组。提交前核对目标的旧首址及偏置。清除使用空首址、零偏置，重新分配后回读恢复的自动路径。build680 也覆盖只剩 D 或 M 一组时的改绑和清除。清除最后一组后先核对待转换的未分配路径，GX 保存重开后核对全部 104 条自动路径。文件模式在空组引入时核对 CPU.PRM 指纹。

## 离线转换确认前退出

转换确认时若返回 `EditorVerificationProcessExited`，核对当前进程与已保存工程。若返回 `EditorValidationResultUnverified` 且 `partial=true`，说明确认已经发出，先读 `status-native` 和保存档再决定剩余步骤。`EditorValidationUiUnavailable` 表示确认尚未发出，重新核对相同工程、PID 和对话框后再继续。

build212 的 `editor validation-step --action open-project` 在已核验 GX 打开对话框中原生填写并完整回读绝对路径。返回 `data.openProjectTransport=native_dialog` 表示使用此路径提交了一次打开。

GX 尚未加载工程时，可用 build511 的 `editor validation-step --action startup-status --registered-copy true` 指定独立副本绝对路径、工作区和 GX PID。此步骤只读查看主窗口、活动工程及已归属该主窗口的原生弹窗。可读的静态文字及按钮在 `data.after.nativeDialogs`，不读取输入控件。打开前就绪拒绝和等待超时也提供这份诊断。需要处理未识别的弹窗时保留原文和工程指纹。

build600 可在 `startup-status` 增加 `--expected-project-sha256 <上次已核对的保存档 SHA>`。活动 PID 从 `data.savedArchive` 读取，已退出 PID 从 `error.details.savedArchive` 读取，后者仍返回 `EditorVerificationProcessExited` 和退出码 2。只读独占快照状态包括 `match`、`different`、`readable`、`in_use`、`invalid_archive` 和 `unavailable`。比较仅针对磁盘文件，供应已验证的保存回执 SHA 后再判定能否从这份档继续。目录缺失仍优先返回现有工程路径错误。

build819 在已打开的独立副本上可用 `editor validation-step --action navigation-status --registered-copy true`，指定工作区、同一工程绝对路径和 GX PID。回执列出导航窗格、程序表、导航按钮是否可见，保留观察前后的前台归属。它不切前台、不发输入、不读剪贴板、不验证转换。窗格可见但表暂未生成时，普通编辑器程序导航在同工程、同前台、同可见窗格内短暂重查；未知弹窗、目标变化或重复表均拒绝。

提交 `editor validation-step --action open-project` 后，用相同工程绝对路径、工作区、`--registered-copy true` 和 GX PID 调用 `editor validation-step --action wait-ready`。返回 `data.readiness.state=ready` 后继续保存、关闭或转换。默认等待 45 秒。build565 可在 `wait-ready` 传 `--ready-timeout-seconds 90` 等 1 至 180 秒的整数，回执返回实际采用的时限和等待时间。该动作不请求前台。build695 识别到 GX 原生的显示资源上限提示时返回 `EditorValidationDisplayResourceLimit` 与当前窗口及控件回执，并保留提示。处理提示后先复核同一 PID 和工程，再继续 `wait-ready`。如果超时，先核对当时的 PID、工程路径和加载状态，已开始加载时继续调用 `wait-ready`。若 `EditorValidationNotReady` 发生在保存、转换或关闭前，先用 `wait-ready` 恢复。若关闭后的 `open-dialog` 返回该状态，先确认原 PID 的项目列表已空、空框架已恢复，再调用打开菜单。空窗等候超时或 PID 退出时，可用 `status-native` 及保存档验证当前状态。

build442 的 `editor validation-step --action save` 调用一次 GX 保存，随后只读等待同一工程的归档 SHA 稳定。成功时读取 `data.saveResult.projectSha256`、`beforeProjectSha256` 和 `projectChanged`。保存正文后，即使 ST 页签仍有转换标记，也可用返回指纹和后续回读验证。GX 可在重复保存时生成新指纹，每次都使用最新结果。若返回 `EditorSaveResultUnverified` 且 `partial=true`，先核对窗口及磁盘工程，再决定剩余步骤。

build516 在 `editor validation-step --action project-menu` 后执行 `--action close` 时，等待同一 GX 窗口回到空工程并释放对应文件。读取 `data.closeResult.state`。值为 `closed` 时可以立即调用 `open-dialog`。值为 `confirmation_required` 时按 `data.closeResult.confirmation` 核对保存工程提示或已知的 FX5U CPU 参数提示，再按用户选择执行原有确认命令。若返回 `EditorCloseResultUnverified` 或 `EditorVerificationProcessExited` 且 `partial=true`，用 `startup-status` 与磁盘状态核对这次结果，确认实际阶段后再续办。build783 在已登记副本可核对同进程工程菜单的准确「关闭」项，并记录 `editorActivation.transport=native_project_menu_point`。识别出保存提示后，如本次要保留草稿，可执行 `--action cancel-close`，以 `closeCancellation` 核对工程仍打开且保存档 SHA 一致。

已出现「是否保存工程？」时，使用同一工程和 PID 调用 `editor validation-step --action confirm-save-close` 保存关闭，或 `--action confirm-discard-close --registered-copy true` 放弃并关闭。build211 核对原生按键、PID 和工程归属，只提交一次并观察关闭，最多 45 秒。保存或放弃结果按关闭后 SHA、正文及重开回读确认。结果待核对时先做原生状态和磁盘检查。若 GX 明确显示「是否放弃数据并结束编辑？」且数据名是 FX5UCPU CPU参数，build251 可用 `--action confirm-discard-cpu-close --registered-copy true` 显式放弃该副本未应用的 CPU 参数并关闭。该命令不处理普通工程保存提示或其他弹窗。

build559 的原生关档确认返回 `closeResult`。收到 `closed` 后可立即重开。若返回 `confirmation_required`，先读取 `confirmation` 与窗口归属，再显式确认下一步。 `fx5u_cpu_parameters` 只用 `confirm-discard-cpu-close --registered-copy true` 明确放弃未应用 CPU 草稿。 `save_project` 仍用相应的普通保存、放弃或取消入口。

已登记副本可用 `editor validation-step --action cancel-rebuild --registered-copy true --pid <GX PID>` 取消明确的首个「全部转换」确认。传入同一工作区和工程绝对路径。命令核对对话框归属和取消后的窗口状态。若转换已经开始或当前没有该对话框，命令拒绝。用 `status-native` 核对当前状态。

build290 起，已登记独立副本可用 `editor validation-step --action cancel-array-device-error --registered-copy true --pid <GX PID> --workspace <工作区> --project <工程>` 清理二维结构数组未提交的非法软元件草稿。先用 `status-native` 确认目标工程；该命令只接受 GX 原生非法地址提示与其底层设置框同时存在的情况，依次关闭提示、取消设置，回读保存 SHA。它不确认工程写入，也不处理其他弹窗。

## 长 ST 免剪贴板写入

`daily st read/write` 支持 `--clipboard-policy native`，适用可确认的既有 ST 正文。按原参数传入工程、PID、PRG 或 FB 及确切对象，PRG 按已确认的执行目标定位。使用 `--st-format-policy exact`。候选限于不含制表符的非空可打印 BMP 文本、换行和至多 32,768 个 UTF-16 单元。build694 的文件和原生编辑器模式均已实测保留开头空行、段间空行及简中注释。默认 preserve 枚举到物理／虚拟文件格式或仅 OLE 容器标记时，不读取对象负载，尝试同编辑器的免剪贴板路径。build255 从识别到输入核对同一剪贴板序号；若剪贴板被外部更新，先核对实际正文再决定是否继续。

build474 在默认 `preserve` 下对 Bitmap、DIB、DIBV5 和 PNG 优先核对原生 ST 全文。正文可稳定读取且候选符合原生输入范围时，直接写入，图片和延迟 PNG 仍留在剪贴板。明确的原生读取不可用或候选超出范围时，沿用受保护的剪贴板路径。已进入输入后如遇异常，按原规则回读确认再继续。

在隔离 GX 工程需停用自动缩进时，用 `editor validation-step` 依次调用 `tools-menu`、`editor-options`、`editor-st-options`、`disable-st-auto-indent`，记录调整动作返回的原值。写入结束按原值恢复。出现部分输入先用同一 `daily st read --clipboard-policy native` 完整回读。仅在返回全文是候选的精确前缀时，以源候选和 `--native-st-prefix-sha256 <实读SHA>` 继续。同次核对完整正文后，再执行离线转换和保存重开。长输入可能占用 GX 编辑窗口数分钟。

build152 扩展已有 MAIN ST PRG 的纯追加批次。候选仍使用 `local patch-preflight/patch` 的 JSON 数组，例如 `[{"operation":"add","name":"stProbe","dataType":"MyShape"},{"operation":"add","name":"fbProbe","dataType":"MyFb"},{"operation":"add","name":"aSamples","dataType":"REAL","lowerBound":5,"upperBound":7}]`。结构和普通 ST FB 按目录中的准确名称匹配，标量数组用 `lowerBound`、`upperBound`。一笔事务可包含 `--code-file` 和各行的 `commentZhCn`。GX 会重新分配该程序的自动地址，局部实例编号随原生生命周期重建。保存重开后用 `catalog labels` 和 `st read` 核对完整目标。

既有事件 ST 的纯追加沿用上述文件命令。build198 支持复用含原生标量 `STRING[40]` 的 `ST_CC`，与 `FB_CC`、INT／REAL 数组、简中及正文同一事务。编辑器先用 `daily st read --execution-target event:MAIN1` 验证对象归属，再以表 SHA 执行 `daily label patch`，随后按同一事件选择器写正文。

事件 MAIN1 首次生成链接前，build205 用 `file registered fx5u prg delete-preflight/delete`，预检返回 `cacheProfile=not_yet_linked`。写前核对执行文件及程序 ID、最新工程和登记 SHA、CPU 与 GX 事件配置。默认 SM401 位 ON、不清除已通过文件和编辑器双模式验收。GX 重新分配、保存重开后，以同一执行文件 ID 回读事件条件和剩余程序。build792 支持单事件 MAIN1 删除唯一已转换普通 ST，文件预检为 sole_compiled_event。GX 重新分配并保存关闭后，可按原文件 ID 以位置 1 新建首个 ST，随同提交正文、局部声明和简中注释。编辑器用 event:MAIN1 定位。实测保留 2049 ms 和清除输出及定时器配置。 build793 在编辑器删除唯一事件 ST 前后核对未登录草稿清单，GX 自动展开该组时仍需确认原草稿、目标删除及原 MAIN 顺序。 新建后等待准确的原生 ST 编辑器稳定，再读取执行位置和正文。SM401、M731、27 s、I17、I177 已补验双模式删除及重建。

build795 覆盖三事件组合中 `event:MAIN1`、`event:MAIN2` 和 `event:MAIN3` 的末程序维护。文件模式先用 `file registered catalog list` 获取准确执行文件与程序 ID，再用 `file registered fx5u prg delete-preflight` 核对 `sole_compiled_event`，以同一目标和指纹提交 `delete`。GX 重新分配并保存关闭后，按原文件 ID 和新工程 SHA 执行 `file registered fx5u prg add --execution-order 1`，随同提交正文、局部声明和简中注释。编辑器用 `daily st delete/create` 及对应的 `--execution-target`，默认保护剪贴板。两种模式均核对原触发、其他程序顺序及手工绑定，按同包验收范围使用。

同一混合局部表候选已在恒定周期、待机及无执行类型指定的双程序 MAIN1 中实测。分别以目录返回的程序对象 ID 提交文件事务；编辑器按 `periodic:MAIN1`、`standby:MAIN1` 或 `unspecified:MAIN1` 核对和写入正文，以原生局部表 SHA 提交声明补丁。

既有初始以及附加扫描 MAIN1 的同类混合追加也已实测。文件模式仍用目录中的程序 ID、登记 SHA 与工程 SHA。附加扫描从 build199 支持。编辑器分别用 `initial:MAIN1` 或 `MAIN1` 定位和写入正文，以原生局部表 SHA 提交声明补丁。

原扫描 MAIN 的已登记副本若保存了 build200 已核验的 GX 单错误形态或 build201 已核验的同一目标多错误形态，可以按准确程序 ID、文件 ID 和当前 SHA 用 `file registered fx5u prg delete-preflight/delete`。预检返回 `cacheProfile=failed_conversion` 后再提交。build202 已验两个失败 ST 逐个删除，每次提交后以最新 SHA 预检下一目标。两次删除完成后 GX 重新分配、保存重开，回读剩余程序和执行顺序。

已有多维 MAIN 普通标量数组可用 `local patch-preflight/patch` 按一基 `dimension` 调整指定维，例如 `{"operation":"update","name":"aReals","expectedType":"REAL","dimension":2,"lowerBound":2,"upperBound":4}`。界限以当前工程 SHA 和行身份核对，其他维保持。单维改界继续接受原候选形态。正文涉及旧名称或下标时，带调用方准备的 `--code-file` 一次提交，再执行 GX 重新分配、保存并重开回读。

### 工程属性与编译缓存重建

build899 在简体中文 GX Works3 1.128J 的已登记 FX5U 副本中提供 `editor validation-step --action project-file-format`。使用工程绝对路径、准确 PID 和已核对的保存档 SHA-256。执行前，独立副本须已打开且无未保存标记，GX 窗口须已还原并处于前台。

```powershell
& $gx3 editor validation-step --workspace $workspace --project $copy --pid $gxPid --registered-copy true --action project-file-format --expected-project-sha256 $savedSha --json
```

省略 `--project-format` 时读取「文件大小」，退出属性窗口并保留原保存档。指定 `standard` 或 `compressed` 时，相同值返回 `unchanged`。不同值先创建恢复档，核对原生确认，由 GX 保存，返回新工程 SHA-256 和恢复目录。原生确认发出后，Bridge 只读核对保存结果。结果不明时先核对实际工程和弹窗。

缓存重建时先显式指定 `--project-format compressed`，保存后关闭并重开同一副本。以本次返回的新 SHA-256 显式执行 `--project-format standard`。随后另行执行 GX 重新分配、保存关闭并重开回读。此流程会重建整工程编译缓存。压缩保存档的文件模式入口仍沿用既有格式门禁。

### 读取 GX 转换明细

build824 候选覆盖原生确认按钮处理期间的短暂进度窗口。conversionResult.dispatchProgress 有值时，记录本轮新出现且与原 HWND、PID 和转换模式绑定的原生进度。该回执不代替结果计数；如果本轮进度证据缺失，仍按 EditorConversionFreshnessUnverified 停止，单独核对保存档和原生窗口，不能重放确认。

需要本轮结果时，在 `rebuild` 弹出确认后使用 `editor validation-step --action confirm-rebuild --conversion-mode reallocate --wait-for-result true`。传入同一个登记副本、工作区和准确 PID。选择维持时传入 `--conversion-mode maintain`。若返回 `pendingConversionConfirmation=reallocation`，GX 正等待第二层重新分配确认，此时 `conversionResult` 为空。经任务允许重新分配时，用 `confirm-rebuild --conversion-mode reallocate --wait-for-result true` 确认该提示。第二层仍指定 `maintain` 会保留提示并返回 `EditorValidationModeChanged`。看到 `conversionResult.freshness=current_confirmation` 即可读取本轮原生模式、错误和警告数。若返回 `EditorConversionFreshnessUnverified` 或 `partial=true`，先查原生窗口及磁盘状态再决定如何继续。

build781 的同次确认等待在核实本次原生转换进度退出后，可打开同一前台 GX 的输出面板。输出已可读时不会切页；面板已关闭且没有「输出」页签时，使用同一框架的原生「折叠窗口 → 输出」按钮。回执的 `outputSelectionAttempted` 和 `outputSelectionTransport` 记录是否调用及方式。遇到 `partial=true` 时先只读核对；不要重发转换来取得计数。

独立调用 `wait-conversion` 仍只读取界面显示的计数，不打开面板，来源标为 `displayed_output_only`。如需错误与警告原文，先用 `editor validation-step --action show-output` 显示 GX 的「输出」，再用 `editor validation-step --action output-details`。两条均传 `--registered-copy true --pid <GX PID> --workspace <工作区> --project <工程绝对路径>`。明细读取不请求前台，不操作剪贴板。返回 `data.outputDetails.displayedRows`，每一行包含 `number` 和原生 `description`。列表受 GX 当前筛选和历史结果影响，按对应转换回执核对批次。

#### 紧凑窗口中的实时转换结果

在已登记的独立副本上，选项框出现后执行：

```powershell
& $cli editor validation-step --workspace $workspace --project $project --pid $gxPid --registered-copy true --action confirm-rebuild --conversion-mode reallocate --wait-for-result true --json
```

返回 `pendingConversionConfirmation=reallocation` 时，对同一已核实的第二层对话框执行同一命令。build831 在本次转换有原生进度、GX 前台工程身份一致、无弹窗并识别到高度为零的原生「输出」容器时，可临时展开该窗口读取计数。核对 `conversionResult.freshness=current_confirmation`、`actualMode`、`errors`、`warnings`。如发生展开，`conversionResult.outputViewport.restored` 记录原窗口边界是否已恢复。保存关闭后可用 `file registered catalog conversion` 核对归档日志。单独的 `wait-conversion` 保持只读。

### 现有初始程序文件

编辑器模式以 `--execution-target initial:MAIN1` 指定已存在的初始程序文件。先用 `daily st order` 读顺序，再使用同一目标参数运行 `daily st create`、`daily st move` 或 `daily st delete --kind PRG`。新建可附带局部声明、简中注释、ST 正文及一基执行位置。删除时保留该文件至少一个程序，应用层负责引用处理。转换、保存和重开仍按独立步骤验证。

build206 实测初始 MAIN1 首次生成执行链接前的删除。`file registered fx5u prg delete-preflight` 返回 `cacheProfile=not_yet_linked` 后，用相同程序 ID、执行文件 ID、工程和登记 SHA 提交 `delete`。删除后至少保留一条程序。GX 重新分配和保存重开后回读同伴和初始执行位置。

### 恒定周期与事件共存时创建初始 MAIN3

恒定周期 MAIN1 与事件 MAIN2 已保存且各有 ST 时，可用 `file registered fx5u prg add --new-initial-file MAIN3 --execution-order 1` 一次创建初始文件及首个 ST，传入完整正文、局部声明和可选简中注释。登记、关档、最新 SHA 和原生调度参数按已有规则核对。build603 验证默认 SM401 位 ON，build606 复用原生参数验证，覆盖已识别的 M／SM 位 ON、超时毫秒、超时秒及中断布局。编辑器模式用 `daily st create --execution-target initial-new:MAIN3 --clipboard-policy preserve`。两路均按 `initial:MAIN3` 和实际对象 ID 回读。

build604 可在三类调度均已登记并含 ST 的保存档中维护原 MAIN1 和 MAIN2。文件模式用 `file registered fx5u event read/preflight/set` 维护 M／SM 位 ON 设备和清除策略，用 `file registered fx5u periodic read/assign-preflight/assign/preflight/set` 维护原恒定周期指针和时长。编辑器模式对应 `editor event read/set` 与 `editor periodic read/assign/set`。按目录返回的两个执行文件 ID 和最新保存 SHA 提交。维护时保留 MAIN3 的原生登记。

build605 在同一三类共存布局扩展 MAIN2 的超时和中断。文件模式用 `event switch-preflight/switch` 按完整旧条件及目标触发类型提交，编辑器模式用 `editor event switch`。超时单位转换用各自的 `event elapsed set`，回读分别用 `event elapsed read --unit ms|s` 和 `event interrupt read`。若当前以秒计时，跨到其他触发类型前先按同一超时类型改为毫秒。从 build847 起，三类调度共存且另一端为中断时，两种模式均可直接切换。其他布局保持既有毫秒过渡条件。

build607 可在已有初始 MAIN3 中维护第二个普通 ST。文件模式按 MAIN3 的真实 ID 运行 `file registered fx5u prg add/order/delete-preflight/delete`。编辑器模式用 `daily st create/move/delete --execution-target initial:MAIN3`，通过 `daily st order` 核对当前原生执行顺序。实测新增声明和简中、调至第 1 位及删除已转换的测试程序。两个模式均要求目标文件保留一个程序。

build608 支持解除已有同伴的初始 MAIN3 中一个普通 ST，并以原对象 ID 回登指定位置。文件模式用 `file registered fx5u draft unregister-preflight/unregister` 与 `register-existing-preflight/register-existing`，按实际 `--execution-target-id`、对象 ID、最新工程 SHA 和登记 SHA 提交。编辑器模式用 `daily st unregister --execution-target initial:MAIN3` 和 `daily st register-existing --execution-target initial:MAIN3 --execution-target-id <MAIN3-ID> --execution-order 1`，两条命令均提供名称、程序 ID、当前保存工程 SHA 和控制器路径，并沿用 `--clipboard-policy preserve`。解除登记后先用 GX 重新分配并保存，以磁盘草稿回读确认对象身份，再按确切位置回登。文件模式各笔都在关档状态执行。

build609 在恒定周期 MAIN1、事件 MAIN2 与初始 MAIN3 共存的已验布局中，可将初始文件的唯一普通 ST 解除登记。使用上段同一套命令和身份参数。解除后核对目录中的原 MAIN3 ID 及空程序列表、草稿正文和标签，再重新分配、保存关闭。重新取得最新工程 SHA 后，按原程序及文件 ID 登记第 1 位。文件预检拒绝尚未重新分配的工程，以及向空文件登记第 2 位。

build610 在已验三类调度共存布局中支持将初始 MAIN3 的原程序迁到有同伴的事件 MAIN2，再迁回。先解除登记并经 GX 重新分配、保存，按实际 MAIN2 ID 登记第 2 位。文件模式用 `file registered fx5u draft register-existing-preflight/register-existing`，编辑器用 `daily st register-existing --execution-target event:MAIN2 --execution-target-id <MAIN2-ID> --execution-order 2`。迁回时从事件解除、重新分配并保存，按原初始文件 ID 回登第 1 位。每笔重新取得实际工程 SHA，保持原事件程序，复核两处执行顺序和草稿完整内容。

### 现有恒定周期程序文件

编辑器模式用 `--execution-target periodic:MAIN1` 指定 GX「恒定周期」类别下已存在的文件。先用 `daily st order` 回读全序，再对同一目标使用 `daily st create`、`daily st move` 或 `daily st delete --kind PRG`。新建可同时传入 `--execution-order`、`--definition-file`、`--comments-file` 和 `--code-file`。保存重开后用同一目标回读原顺序及正文。文件 ID 可由 `file registered catalog list` 的 `programFiles` 获得。

空恒定周期类别且 GX 提议 `MAIN1` 时，可用 `daily st create --execution-target periodic-new:MAIN1 --kind PRG --execution-order 1 --definition-file <声明> --comments-file <简中> --code-file <正文>` 同时创建文件和首个程序。此入口确认当前窗口的原生 I31 登记通知，其他对话框保留。GX 保存后可用 `periodic:MAIN1` 定位现有文件。验收样本的 CPU 定时器 I31 配置为 10 ms。

build207 实测恒定周期 MAIN1 首次生成链接前的删除。用 `file registered fx5u prg delete-preflight` 核对执行文件和程序 ID、工程和登记 SHA 及保存关闭状态。预检返回 `cacheProfile=not_yet_linked` 后用相同参数提交 `delete`。GX 重新分配、保存重开后用 `file registered fx5u periodic read` 核对两处 I31 周期。 build791 支持直接删除恒定周期 MAIN1 中唯一的已转换普通 ST，文件预检返回 sole_compiled_fixed_scan。GX 重新分配并保存关闭后，按原文件 ID 以位置 1 新建首个 ST。编辑器用 periodic:MAIN1 作为创建和删除的执行目标。两种模式都读回原周期配置。

### 编辑器模式的恒定周期 I31 时长

对在 GX 打开的已登记 FX5U 独立副本，使用 `editor periodic read`、`editor periodic set --expected-period-ms 10 --period-ms 777`。两条均传 `--workspace`、`--project`、准确的 `--pid`、`--gx-controller`、`--execution-target-id`、`--expected-project-sha256` 及 `--expected-registration-sha256`。执行文件 ID 以闭合副本的 `catalog list` 返回为准。命令在 GX 前台定位已核验的 FX5U CPU 参数页并原生读写，保持剪贴板。范围为整数 1–60000 ms。

`read` 返回 `currentPeriodMs`、`savedPeriodMs` 以及 `hasUnappliedCpuParameters`。`set` 核对当前旧值，在原生页应用一次并回读。已有其他待应用 CPU 设置时会在写前拒绝。同值请求返回 `unchanged`。成功应用后，独立执行 GX 重新分配、保存关闭及回读。

build530 在已核验的恒定周期 MAIN1 与初始 MAIN2 共存档支持 `editor periodic read/assign/set`。按 MAIN1 实际 ID，分别核对旧指针和旧周期。可在保存关闭并读回新指针后，按新的工程 SHA 改目标周期。原初始文件及宏登记均纳入磁盘对照。

### 创建第一个初始程序文件

初始类别为空且 GX 新建表单提议 `MAIN1` 时，用 `daily st create --execution-target initial-new:MAIN1 --kind PRG` 随首个 ST 创建该文件。带完整局部声明时同时指定 `--execution-order 1 --definition-file <声明> --comments-file <简中> --code-file <正文>`。命令使用默认剪贴板保护策略。后续按 `initial:MAIN1` 定位并读取执行顺序。

已验证的 FX5U 恒定周期 MAIN1 布局可分段执行 `daily st create-file --execution-target initial-new:MAIN2`，保存关闭并重读目录，再重开并按实际 ID 运行 `daily st create-first --execution-target initial:MAIN2 --execution-target-id <ID> --name <ST名>`。两段传准确 PID、控制器、登记 SHA 和最新保存档 SHA，并保持默认剪贴板策略。build538 的第二段按需扩大当前 GX 窗口，等待空白 ST 页稳定后恢复原尺寸，回执表明已提交并标记待保存。再执行 GX 重新分配、保存关闭和重开回读。首个程序的正文、声明和注释可用下面的草稿登记流程。

在同一 FX5U 恒定周期 MAIN1 与初始 MAIN2 并存布局，MAIN2 已有一个 ST 时可用 `daily st create --kind PRG --execution-target initial:MAIN2 --execution-order 2` 新建第二个 ST，并随命令提交正文、声明和注释。再用 `daily st move --kind PRG --execution-target initial:MAIN2 --execution-order 1` 移到第 1 位。`daily st delete --kind PRG --execution-target initial:MAIN2` 可删除已转换的第二个 ST，会拒绝移除唯一剩余程序。各命令指定准确工程、工作区、PID 和对象名。用默认剪贴板保护，并单独完成 GX 重新分配、保存关闭和重开回读。

在同一已登记 FX5U 布局且恒定周期 MAIN1、初始 MAIN2 均已有 ST 时，可用 `file registered fx5u prg add --new-standby-file MAIN3` 一次提交空闲文件名、首个 ST、正文、声明及注释。编辑器用 `daily st create-file --execution-target standby-new:MAIN3` 创建空文件，保存关闭并确认原生类别和文件 ID。重开后用 `daily st create --execution-target standby:MAIN3 --execution-order 1` 提交首个 ST、正文、声明与注释。创建空文件时传准确 PID、控制器、工程 SHA 和登记 SHA。两种模式均可通过 `catalog list`、`catalog labels` 和 `st read` 核对保存重开的结果。

build631 源码候选新增按原生 ID 提交待机 MAIN3 的首个 ST。在空文件保存关闭并用 `file registered catalog list` 回读后，重开同一独立副本。

```powershell
gx3 daily st create-first --workspace "<工作区>" --project "<登记副本>" --pid <实际PID> --gx-controller "<控制器DLL>" --execution-target standby:MAIN3 --execution-target-id "<空文件ID>" --expected-project-sha256 "<保存档SHA>" --expected-registration-sha256 "<登记SHA>" --name "<ST名称>" --clipboard-policy preserve --json
```

收到 `first_standby_st_submitted_pending_saved_readback` 后保存关闭，按最新 SHA 回读程序和顺序，再重开补局部标签与程序正文。验收使用 `daily label add --scope local --execution-target standby:MAIN3` 和 `daily st write --execution-target standby:MAIN3 --clipboard-policy native`，各自核对程序名。最后重新分配、保存关闭、重开复核。已占用的文件拒绝再次调用 `create-first`。

在 build579 已验证的原扫描 MAIN、恒定周期 MAIN1 与宏 FB 布局，可向关闭的已登记副本执行 `file registered fx5u prg add --new-event-file MAIN2 --execution-order 1 --name <PRG> --definition-file <声明JSON> --code-file <正文ST>`。传入最新工程 SHA、登记 SHA、项目路径、工作区、控制器及闭档参数。用 `catalog list` 取得 MAIN2 和程序 ID，再用 `st read`、`catalog labels` 完整回读。GX 重新分配及保存重开后，以最新 SHA 重读。该组合的默认 SM401 位 ON 通过原生参数逐字节对照。

同一布局的编辑器两步入口为 `daily st create-file --execution-target event-new:MAIN2` 与 `daily st create-first --execution-target event:MAIN2 --execution-target-id <MAIN2-ID> --name <PRG>`。两步均传准确 PID、工作区、工程、控制器、当前工程 SHA 及登记 SHA，使用默认剪贴板保护。空文件保存关闭后先读 `catalog list`，以空 MAIN2 的 ID 和该次保存的 SHA 重开后提交首个 ST。保存重开后，可用 `daily label add/update --scope local --owner <PRG>` 补写标签，按实测表头 `Chinese Simplified/简体中文` 写原生简中列。用 `daily st write --kind PRG --execution-target event:MAIN2 --clipboard-policy native` 写正文。GX 重新分配及保存重开后，用 `st read`、`catalog labels` 回读。

在这个非空混合事件 MAIN2 中，文件模式按文件和对象 ID 用 `prg add/order/delete-preflight/delete` 维护同伴，编辑器用 `daily st create/move/delete --execution-target event:MAIN2`。删除前核对同一工程保存档和实际执行位置。build581 已验同伴完成转换后删除，保留原首条 ST。排序和删除分别重新分配、保存重开和完整回读。

build582 在此混合档支持 `file registered fx5u event read/preflight/set` 和 `editor event read/set`，按 MAIN2 实际 ID 与目前工程指纹定位。参数示例 `--expected-device SM401 --device M72 --expected-clear-output-and-timer false --clear-output-and-timer true`。文件模式只读可加 `--saved-archive true`，读取 GX 占用期间的保存档。保存重开后使用最新 SHA 重读。该混合档已验 M／SM 位 ON。

build583 同一混合档支持 `file registered fx5u event switch-preflight/switch` 或 `editor event switch`。从位 ON 切至超时示例 `--expected-type bit-on --expected-device SM401 --expected-clear-output-and-timer false --type elapsed-time --unit ms --duration 427 --clear-output-and-timer true`。从该超时到中断用 `--expected-type elapsed-time --expected-unit ms --expected-duration 427 --expected-clear-output-and-timer true --type interrupt --pointer I17`。回读用对应的 `event elapsed read --unit ms`、`event interrupt read` 或 `event read`。每阶段保存重开后使用最新 SHA；编辑器按实际 PID 定位。

build584 在这个混合档按 MAIN1 原生 ID 使用 `file registered fx5u periodic read/assign-preflight/assign/preflight/set` 或 `editor periodic read/assign/set`。先按原值改绑，例如 `--expected-pointer I29 --pointer I30`，再按更新后的工程 SHA 和时长提交 `--expected-period-ms 20 --period-ms 247`。GX 保存关闭后重读周期，同时按实际 MAIN2 ID 读取事件条件。GX 持锁可给文件读取加 `--saved-archive true`。

build585 按原 MAIN2 ID 使用文件或编辑器的 `event elapsed set` 维护秒值。毫秒切秒示例 `--expected-unit ms --expected-milliseconds 427 --unit s --seconds 3`；同单位更新示例 `--unit s --expected-seconds 3 --seconds 4`；返回毫秒示例 `--expected-unit s --expected-seconds 5 --unit ms --milliseconds 427`。中断指针用 `event interrupt set --expected-pointer I17 --pointer I23`。文件提交前对应执行 `preflight`，GX 重新分配并保存重开后同时回读 MAIN2 和 MAIN1。build585 的跨触发类型命令使用毫秒过渡。build848 支持此布局的直接切换，见文末。

build548 在同一恒定周期 MAIN1、初始 MAIN2 与待机 MAIN3 的已验证布局中支持恒定周期 `read`、`assign` 和 `set`。文件模式先可用 `assign-preflight` 和 `preflight` 检查。编辑器改绑后保存关闭，读取最新 SHA 和当前周期，再重开改周期。两种模式均按原 MAIN1 ID 绑定并保留 MAIN2、MAIN3、宏及非目标周期。

在已存在且非空的待机 MAIN3，可复用 `file registered fx5u prg add/order/delete-preflight/delete` 或 `daily st create/move/delete --execution-target standby:MAIN3`。build550 验证编辑器删除后的树自动调整，并分别核对初始 MAIN2、待机 MAIN3 的执行顺序。删除后另做 GX 重新分配、保存关闭、重开和磁盘回读。 ·

### 事件执行程序文件

空事件类别且 GX 建议 `MAIN1` 时，用 `daily st create --kind PRG --execution-target event-new:MAIN1 --execution-order 1 --definition-file <声明> --comments-file <简中> --code-file <正文>` 创建文件和首个 ST。命令只确认已核对的默认 `SM401` 位数据 ON 登记。对已有文件使用 `event:MAIN1` 选择 `daily st order`、`st create`、`st move`、`st read` 或 `st delete`。删除后该执行文件仍须保留一个程序。

build331 验证已存在、文件名与 ST 名不同的 `MAIN2`。传 `--execution-target event:MAIN2` 做 `daily st create/order/move/read/delete`，新建时从 GX 下拉项核对并明确选择现有文件。若删除后 GX 仅改变 `MAIN1` 展开状态，需额外查两份原生顺序，保持单次删除。build332 可用下列命令创建第二个事件文件。已有唯一事件文件应是 `MAIN1`，首个 ST 名必须不同于 `MAIN2`。GX 先登记空程序文件，然后创建并读回首个 ST；CLI 不自动保存。命令如返回 `partial=true`，先读 `MAIN1`／`MAIN2` 的状态和保留证据，不重放；可能只完成了文件登记。文件模式入口见[限定 MAIN2 命令](fx5u-aoi.md#第二个事件文件-main2build331)。

```powershell
& $gx3 daily st create --workspace $workspace --project $project --pid $gxPid --kind PRG `
  --name BridgeEventFile2 --execution-target event-new:MAIN2 --execution-order 1 `
  --definition-file $definition --comments-file $comments --code-file $st --json
```

事件 ST 的组合新建中，build224 根据 GX 原生程序文件设置核对新程序归属。符合免剪贴板正文条件的输入，直接写入并回读完整正文。收到部分成功时，先核对 `daily st order`、原生正文和局部表，按已完成状态继续。

### 编辑器模式的事件位 ON 触发设备

在 GX 中打开已登记的 FX5U 独立副本后，用 `editor event read` 读取 `currentDevice`、`savedDevice` 和 `hasUnappliedCpuParameters`。用 `editor event set --expected-device M2048 --device M731` 按原值更改已核验事件 `MAIN1` 的设备，保留位 ON 和当前清除策略。两条命令均传 `--workspace`、`--project`、准确 `--pid`、`--gx-controller`、`--execution-target-id`、`--expected-project-sha256` 和 `--expected-registration-sha256`。

build245 支持 `M0–M7679`、`SM0–SM9999`、`L0–L7679`、`F0–F127`、八进制 `X0–X1777`／`Y0–Y1777`（build250 增加 `DX0–DX1777`）、十六进制 `B0–BFF`／`SB0–SB1FF`。build246 增加 `D0.0` 至 `D7999.F`，build247 增加 `SD0.0` 至 `SD11999.F`；D、SD 和 R 的字地址用十进制。build249 增加 `R0.0–R32767.F`。build248 增加十六进制字地址 `W0.0–W1FF.F`、`SW0.0–SW1FF.F`；位号均用一位大写十六进制。CLI 输入 `WFF.F` 或 `SWFF.7`，可读回 GX 保存的 `W0FF.F` 或 `SW0FF.7`。例如 `editor event set --expected-device SM401 --device D100.F`。CLI 传入并回读 `BFF`，GX 原生详情、调度和保存可显示 `B0FF`。编辑器使用 GX 前台，原生输入及回读保护剪贴板。已有待应用的 CPU 参数时会在写前拒绝。写入成功后以 GX 全部转换（重新分配）、保存并关闭为独立验证步骤，再读磁盘及重开 GX 回读。

### 事件「超出时间」的毫秒值

以下入口维护已存在的 FX5U `MAIN1` 事件文件，条件必须为「超出时间」，单位为毫秒。build174 起保留或按显式输入更改原清除策略。时长为 1–65535 的整数。执行文件 ID 以当前工程的目录为准，写入须指定实际旧值。编辑器返回的 `currentMilliseconds` 对应当前 GX，`savedMilliseconds` 对应保存文件。应用后另行重新分配并保存。

```powershell
gx3 file registered fx5u event elapsed read --workspace <workspace> --project <gx3> --gx-controller <dll> --execution-target-id <id> --expected-project-sha256 <sha> --expected-registration-sha256 <registration-sha> --project-closed true --json
gx3 file registered fx5u event elapsed preflight --workspace <workspace> --project <gx3> --gx-controller <dll> --execution-target-id <id> --expected-project-sha256 <sha> --expected-registration-sha256 <registration-sha> --project-closed true --expected-milliseconds 513 --milliseconds 1025 --json
gx3 file registered fx5u event elapsed set --workspace <workspace> --project <gx3> --gx-controller <dll> --execution-target-id <id> --expected-project-sha256 <sha> --expected-registration-sha256 <registration-sha> --project-closed true --expected-milliseconds 513 --milliseconds 1025 --json
gx3 editor event elapsed read --workspace <workspace> --project <gx3> --gx-controller <dll> --execution-target-id <id> --expected-project-sha256 <sha> --expected-registration-sha256 <registration-sha> --pid <pid> --json
gx3 editor event elapsed set --workspace <workspace> --project <gx3> --gx-controller <dll> --execution-target-id <id> --expected-project-sha256 <sha> --expected-registration-sha256 <registration-sha> --pid <pid> --expected-milliseconds 1025 --milliseconds 2049 --json
```

### 事件「超出时间」的秒值

build172 起对已有秒条件使用同一 `event elapsed` 入口，另传 `--unit s`。读取字段为 `currentSeconds`，编辑器同时返回 `savedSeconds`。写入和预检用 `--expected-seconds`、`--seconds`，接受整数 1–65535。工程、PID、登记、指纹及目标 ID 参数和毫秒示例相同。CLI 按当前原生单位验证。

```powershell
gx3 file registered fx5u event elapsed read --unit s --workspace <workspace> --project <gx3> --gx-controller <dll> --execution-target-id <id> --expected-project-sha256 <sha> --expected-registration-sha256 <registration-sha> --project-closed true --json
gx3 file registered fx5u event elapsed preflight --unit s --workspace <workspace> --project <gx3> --gx-controller <dll> --execution-target-id <id> --expected-project-sha256 <sha> --expected-registration-sha256 <registration-sha> --project-closed true --expected-seconds 513 --seconds 19 --json
gx3 file registered fx5u event elapsed set --unit s --workspace <workspace> --project <gx3> --gx-controller <dll> --execution-target-id <id> --expected-project-sha256 <sha> --expected-registration-sha256 <registration-sha> --project-closed true --expected-seconds 513 --seconds 19 --json
gx3 editor event elapsed set --unit s --workspace <workspace> --project <gx3> --gx-controller <dll> --execution-target-id <id> --expected-project-sha256 <sha> --expected-registration-sha256 <registration-sha> --pid <pid> --expected-seconds 19 --seconds 27 --json
```

### 事件毫秒与秒双向切换

跨单位写入时传入 `--expected-unit` 与 `--unit`，再提供两端对应的时长参数。输入 513 ms 和 513 s 会产生有变化的提交。CLI 按传入整数保存，无自动换算。文件模式 `preflight` 使用同样的参数，`unit` 表示当前单位，`requestedUnit` 表示候选单位。编辑器写入成功后以回执中的 `savedUnit` 和 `unit` 区分磁盘与当前 GX，保存后用目标单位 `read`。

```powershell
gx3 file registered fx5u event elapsed preflight --expected-unit ms --expected-milliseconds 513 --unit s --seconds 513 --workspace <workspace> --project <gx3> --gx-controller <dll> --execution-target-id <id> --expected-project-sha256 <sha> --expected-registration-sha256 <registration-sha> --project-closed true --json
gx3 file registered fx5u event elapsed set --expected-unit ms --expected-milliseconds 513 --unit s --seconds 513 --workspace <workspace> --project <gx3> --gx-controller <dll> --execution-target-id <id> --expected-project-sha256 <sha> --expected-registration-sha256 <registration-sha> --project-closed true --json
gx3 editor event elapsed set --expected-unit s --expected-seconds 513 --unit ms --milliseconds 2049 --workspace <workspace> --project <gx3> --gx-controller <dll> --execution-target-id <id> --expected-project-sha256 <sha> --expected-registration-sha256 <registration-sha> --pid <pid> --json
```

### 事件的输出及定时器清除策略

build174 的位 ON 和「超出时间」读取返回 `clearOutputAndTimer`。修改策略时同时传 `--expected-clear-output-and-timer` 和 `--clear-output-and-timer`，其值为 `true` 或 `false`。只改清除时两端设备或时长填写同一值。只改设备或时长时可省略成对选项以保留当前策略。编辑器回执的 `savedClearOutputAndTimer` 来自已保存工程，`clearOutputAndTimer` 来自当前 GX。

```powershell
gx3 file registered fx5u event set --expected-device M2048 --device M2048 --expected-clear-output-and-timer true --clear-output-and-timer false --workspace <workspace> --project <gx3> --gx-controller <dll> --execution-target-id <id> --expected-project-sha256 <sha> --expected-registration-sha256 <registration-sha> --project-closed true --json
gx3 editor event elapsed set --unit ms --expected-milliseconds 2049 --milliseconds 2049 --expected-clear-output-and-timer false --clear-output-and-timer true --workspace <workspace> --project <gx3> --gx-controller <dll> --execution-target-id <id> --expected-project-sha256 <sha> --expected-registration-sha256 <registration-sha> --pid <pid> --json
```

### 位 ON 与超出时间触发类型切换

位 ON 和超出时间互切时，使用 `bit-on` 和 `elapsed-time`，分别给出完整旧、新条件。位 ON 用 `--expected-device` 或 `--device`，超出时间用 `--expected-unit`、`--expected-duration` 或 `--unit`、`--duration`。清除策略在两端都要提供。按目标类型用对应 `event read` 或 `event elapsed read` 在 GX 保存后验证。中断端的条件见下一节。

```powershell
gx3 file registered fx5u event switch-preflight --expected-type bit-on --expected-device M2048 --expected-clear-output-and-timer false --type elapsed-time --unit ms --duration 513 --clear-output-and-timer false --workspace <workspace> --project <gx3> --gx-controller <dll> --execution-target-id <id> --expected-project-sha256 <sha> --expected-registration-sha256 <registration-sha> --project-closed true --json
gx3 file registered fx5u event switch --expected-type bit-on --expected-device M2048 --expected-clear-output-and-timer false --type elapsed-time --unit ms --duration 513 --clear-output-and-timer false --workspace <workspace> --project <gx3> --gx-controller <dll> --execution-target-id <id> --expected-project-sha256 <sha> --expected-registration-sha256 <registration-sha> --project-closed true --json
gx3 editor event switch --expected-type elapsed-time --expected-unit ms --expected-duration 513 --expected-clear-output-and-timer false --type bit-on --device M731 --clear-output-and-timer true --workspace <workspace> --project <gx3> --gx-controller <dll> --execution-target-id <id> --expected-project-sha256 <sha> --expected-registration-sha256 <registration-sha> --pid <pid> --json
```

### 事件中断指针

build176 读取或修改已有「发生中断」事件，修改使用 `--expected-pointer`、`--pointer`。有效地址格式为 I0–I23 和 I50–I177。文件回执以 `current.value` 返回指针，编辑器回执用 `currentPointer` 和 `savedPointer` 区分当前 GX 与已保存工程。触发类型切换中，中断端使用 `--type interrupt --pointer <指针>` 或 `--expected-type interrupt --expected-pointer <指针>`。其他端提供相应值及清除策略。硬件中断来源设置独立管理。

```powershell
gx3 file registered fx5u event interrupt read --workspace <workspace> --project <gx3> --gx-controller <dll> --execution-target-id <id> --expected-project-sha256 <sha> --expected-registration-sha256 <registration-sha> --project-closed true --json
gx3 file registered fx5u event interrupt preflight --expected-pointer I0 --pointer I23 --workspace <workspace> --project <gx3> --gx-controller <dll> --execution-target-id <id> --expected-project-sha256 <sha> --expected-registration-sha256 <registration-sha> --project-closed true --json
gx3 file registered fx5u event interrupt set --expected-pointer I0 --pointer I23 --workspace <workspace> --project <gx3> --gx-controller <dll> --execution-target-id <id> --expected-project-sha256 <sha> --expected-registration-sha256 <registration-sha> --project-closed true --json
gx3 editor event interrupt set --expected-pointer I177 --pointer I50 --workspace <workspace> --project <gx3> --gx-controller <dll> --execution-target-id <id> --expected-project-sha256 <sha> --expected-registration-sha256 <registration-sha> --pid <pid> --json
gx3 editor event switch --expected-type bit-on --expected-device M731 --expected-clear-output-and-timer false --type interrupt --pointer I1 --workspace <workspace> --project <gx3> --gx-controller <dll> --execution-target-id <id> --expected-project-sha256 <sha> --expected-registration-sha256 <registration-sha> --pid <pid> --json
```

### 单事件 MAIN1 与新增宏 FB 共存

已核验的 FX5U 单事件工程可交替维护事件和新增的宏 FB。两种模式均通过各阶段的 GX 重新分配及保存重开。文件模式用 `fx5u fb create-preflight/create` 和对应的 `fx5u event` 命令。编辑器模式用 `daily fb create` 和 `editor event set/switch/elapsed set`。事件命令提交前核对最新保存 SHA、登记 SHA 和实际事件文件 ID。编辑器同时传 PID，CPU 应用后另行转换和保存。新宏由候选 IEC 声明父文件。

### 待机文件和 ST 程序

build177 在已核验 FX5U 配置的空待机组创建首个 `MAIN1` 和首个 ST，初始位置为 1。文件模式沿用登记 SHA、最新工程 SHA 和关闭态凭据。已有文件用 `file registered catalog list` 查 `StandbyProgram` 的准确文件 ID，再传 `--execution-target-id` 新建、排序或删除。编辑器用 `standby:MAIN1` 定位现有文件。删除程序后须至少保留一个 ST。局部声明按原有格式提交，按请求运行的调用条件另行维护。

```powershell
gx3 file registered fx5u prg add --new-standby-file MAIN1 --execution-order 1 --name <程序名> --definition-file <声明.json> --comments-file <注释.json> --code-file <正文.st> --workspace <workspace> --project <gx3> --gx-controller <dll> --expected-project-sha256 <sha> --expected-registration-sha256 <registration-sha> --project-closed true --json
gx3 daily st create --kind PRG --execution-target standby-new:MAIN1 --execution-order 1 --name <程序名> --definition-file <声明.json> --comments-file <注释.json> --code-file <正文.st> --workspace <workspace> --project <gx3> --pid <pid> --json
gx3 daily st order --execution-target standby:MAIN1 --workspace <workspace> --project <gx3> --pid <pid> --json
```


待机 MAIN1 的首次链接前删除已由 build208 双模式验收。文件模式用 `file registered fx5u prg delete-preflight/delete`。预检返回 `cacheProfile=not_yet_linked` 后，按同一程序 ID、文件 ID、工程和登记 SHA 提交，保留至少一条 ST，再经 GX 重新分配和保存重开回读。

### 无执行类型指定的程序文件和 ST

build178 从已核验 FX5U 副本的空「无执行类型指定」组创建首个 `MAIN1` 和首个 ST。两份 CPU 调度参数保留原值。现有文件用 `file registered catalog list` 返回的 `NoExecutionType` 文件 ID，配合 `--execution-target-id` 新建、排序、预检删除和提交。编辑器用 `unspecified:MAIN1` 定位。build794 可删除已核验的已转换 MAIN1 末程序并保留父文件，重新分配并保存后可创建第 1 位。未登录草稿使用独立布局，当前选择器仅适用于 `NoExecutionType`。

```powershell
gx3 file registered fx5u prg add --new-unspecified-file MAIN1 --execution-order 1 --name <程序名> --definition-file <声明.json> --comments-file <注释.json> --code-file <正文.st> --workspace <workspace> --project <gx3> --gx-controller <dll> --expected-project-sha256 <sha> --expected-registration-sha256 <registration-sha> --project-closed true --json
gx3 daily st create --kind PRG --execution-target unspecified-new:MAIN1 --execution-order 1 --name <程序名> --definition-file <声明.json> --comments-file <注释.json> --code-file <正文.st> --workspace <workspace> --project <gx3> --pid <pid> --json
gx3 daily st order --execution-target unspecified:MAIN1 --workspace <workspace> --project <gx3> --pid <pid> --json
```

无执行类型指定 MAIN1 的首次链接前删除沿用 `file registered fx5u prg delete-preflight/delete`，以实际文件 ID 区分执行类别。build208 已按已核验 CPU 和 GX 参数验收 `not_yet_linked`，编辑器选择器为 `unspecified:MAIN1`。

### 未登录 ST 草稿

build577 可在 GX 占用已登记副本时后台读取保存档中的未登录草稿。先用 `catalog drafts` 和已核验的登记 SHA 取得返回的 `projectSha256`，再读目标。返回的 `readSource=saved_archive` 对应已保存正文和局部声明。修改仍按闭档门禁执行。

```powershell
gx3 file registered catalog drafts --workspace <workspace> --project <gx3> --gx-controller <dll> --saved-archive true --expected-registration-sha256 <登记SHA> --json
gx3 file registered catalog draft --workspace <workspace> --project <gx3> --gx-controller <dll> --saved-archive true --expected-registration-sha256 <登记SHA> --expected-project-sha256 <工程SHA> --name <草稿名> --object-id <草稿ID> --json
```

build179 用 `file registered catalog drafts` 列出保存关闭的已登记副本中的草稿。用 `catalog draft --name <程序名> --object-id <草稿ID>` 完整回读正文与局部声明并获取工程 SHA。文件模式写入使用同一登记、最新工程 SHA 及关闭态；删除先以相同身份和指纹调用 `delete-preflight`。编辑器模式使用 `--execution-target unregistered`，新建可同时传声明与简中注释。草稿没有执行位置，当前命令写入后保持草稿状态。

```powershell
gx3 file registered fx5u draft add --name <程序名> --definition-file <声明.json> --comments-file <注释.json> --code-file <正文.st> --workspace <workspace> --project <gx3> --gx-controller <dll> --expected-project-sha256 <sha> --expected-registration-sha256 <registration-sha> --project-closed true --json
gx3 file registered fx5u draft write --name <程序名> --object-id <草稿ID> --code-file <正文.st> --workspace <workspace> --project <gx3> --gx-controller <dll> --expected-project-sha256 <sha> --expected-registration-sha256 <registration-sha> --project-closed true --json
gx3 file registered fx5u draft delete-preflight --name <程序名> --object-id <草稿ID> --workspace <workspace> --project <gx3> --gx-controller <dll> --expected-project-sha256 <sha> --expected-registration-sha256 <registration-sha> --project-closed true --json
gx3 daily st create --kind PRG --execution-target unregistered --name <程序名> --definition-file <声明.json> --comments-file <注释.json> --code-file <正文.st> --workspace <workspace> --project <gx3> --pid <pid> --json
```

用 `daily st read/write` 对已有草稿读写正文时，同样传 `--execution-target unregistered`，可加 `--clipboard-policy native`。用 `daily st delete` 删除时先保留完整正文和声明证据，结果不明先只读确认。调用方负责依赖判断和显式登记。

在已核验恒定周期 MAIN1 与空初始 MAIN2 共存的 FX5U 登记副本，build535 可用 `daily st register-existing --kind PRG --execution-target initial:MAIN2 --execution-target-id <初始文件ID> --name <草稿名> --object-id <草稿ID> --execution-order 1`。用闭档目录取得两项 ID 和工程 SHA。带准确工程、工作区、PID 和控制器，默认保护剪贴板。CLI 按需临时扩大 GX 视口并在登记后恢复。等候工程保存，另做 GX 重新分配、保存关闭和重开，再用原对象 ID 回读。

build536 可先通过上面的 `daily st create --execution-target unregistered` 在 GX 新建待登记 ST。新建后执行 GX 重新分配并保存关闭，再获取工程 SHA 和原生草稿 ID，用上述命令登记。登记后再次重新分配、保存关闭及重开回读。这条流程已验正文、标量、数组及简中注释。



### 登记草稿到新建扫描文件

build180 在已验证 FX5U 配置中，将保存的未登录草稿登记为首个附加扫描文件 `MAIN1` 的唯一 ST。先用 `file registered catalog drafts/draft`取得草稿 ID 与最新 SHA。文件模式提交前调用 `register-preflight`。编辑器模式要求准确窗口 PID、保存 SHA 和草稿对象 ID，默认保护剪贴板。登记后 GX 全部转换（重新分配），保存关闭，再用 `file registered catalog list`、`st read` 和 `catalog labels` 回读；`MAIN1` 的单个程序保存后位置为 1。加入已有程序文件仍待验收。

```powershell
gx3 file registered fx5u draft register-preflight --new-scan-file MAIN1 --name <程序名> --object-id <草稿ID> --workspace <workspace> --project <gx3> --gx-controller <dll> --expected-project-sha256 <sha> --expected-registration-sha256 <registration-sha> --project-closed true --json
gx3 file registered fx5u draft register --new-scan-file MAIN1 --name <程序名> --object-id <草稿ID> --workspace <workspace> --project <gx3> --gx-controller <dll> --expected-project-sha256 <sha> --expected-registration-sha256 <registration-sha> --project-closed true --json
gx3 daily st register --kind PRG --execution-target scan-new:MAIN1 --name <程序名> --object-id <草稿ID> --workspace <workspace> --project <gx3> --gx-controller <dll> --expected-project-sha256 <sha> --pid <pid> --json
```



### 从 MAIN1 解除草稿登记

在已核验的 FX5U 扫描文件 `MAIN1` 中解除指定已转换 ST 的登记。build181 已验唯一程序，build186 双模式已验三项中的中间程序。用 `file registered catalog list` 取得 MAIN1 和 ST 的对象 ID、工程及登记 SHA。保留扫描文件和调度参数，其余程序按原相对顺序重新编号。GX 全部转换（重新分配）并保存关闭后，用 `catalog drafts/draft` 核对草稿及完整局部表，用 `catalog list` 核对两份扫描文件。编辑器也已验对非空 MAIN1 用 `daily st create` 一次提交正文、局部声明、注释和新增位置。 build189 支持解除已核验原扫描 `MAIN` 中的普通 ST 登记。文件模式传入实际 MAIN ID，编辑器指定 `--execution-target MAIN`。`ProgPou` 锚点必须留在原扫描文件。

build190 支持已核验的初始 `MAIN1` 多程序解除登记。build192 实测解除唯一普通 ST 并保留原空文件。用目录返回的 `InitialProgram` 文件实际 ID 执行文件预检及提交，编辑器指定 `--execution-target initial:MAIN1`。核对原扫描 `MAIN` 和初始程序设置后，执行 GX 重新分配并保存重开，回读解除对象与剩余程序。

```powershell
gx3 file registered fx5u draft unregister-preflight --name <程序名> --object-id <程序ID> --execution-target-id <MAIN1文件ID> --workspace <workspace> --project <gx3> --gx-controller <dll> --expected-project-sha256 <sha> --expected-registration-sha256 <registration-sha> --project-closed true --json
gx3 file registered fx5u draft unregister --name <程序名> --object-id <程序ID> --execution-target-id <MAIN1文件ID> --workspace <workspace> --project <gx3> --gx-controller <dll> --expected-project-sha256 <sha> --expected-registration-sha256 <registration-sha> --project-closed true --json
gx3 daily st unregister --kind PRG --execution-target MAIN1 --name <程序名> --object-id <程序ID> --workspace <workspace> --project <gx3> --gx-controller <dll> --expected-project-sha256 <sha> --pid <pid> --json
gx3 daily st unregister --kind PRG --execution-target MAIN --name <程序名> --object-id <程序ID> --workspace <workspace> --project <gx3> --gx-controller <dll> --expected-project-sha256 <sha> --pid <pid> --json
gx3 daily st unregister --kind PRG --execution-target initial:MAIN1 --name <程序名> --object-id <程序ID> --workspace <workspace> --project <gx3> --gx-controller <dll> --expected-project-sha256 <sha> --pid <pid> --json
```



### 附加扫描 MAIN1 的普通 ST 生命周期

已有非空附加扫描 `MAIN1` 的普通 ST 可以新增、排序和删除。文件模式用 `file registered catalog list` 取得实际 MAIN1 ID，再用 `file registered fx5u prg add/order/delete-preflight/delete` 提交，写入仍要求准确文件 ID、工程和登记 SHA。编辑器用 `daily st create/move/delete --execution-target MAIN1`。新建可同时提供 `--execution-order`、`--definition-file`、`--comments-file` 和 `--code-file`。完成 GX 重新分配、保存重开后再次回读原 MAIN 及附加文件的顺序。build789 对已转换的附加扫描 MAIN1 可删除唯一的普通 ST。文件预检返回 sole_compiled_additional_scan，提交后 MAIN1 保留且顺序为空。编辑器用 daily st delete --kind PRG --execution-target MAIN1，并用 daily st order 读取空顺序。原扫描 MAIN 及其他未验目标沿用末程序保护。build790 从已经过 GX 重新分配并保存的空附加扫描 MAIN1 新建首个 ST 时，继续使用现有文件 ID，传入一基位置 1、局部声明、简中注释和正文。文件模式的待重新分配档和位置 2 请求均在写前拒绝。

首次生成链接前，build204 预检已核验的附加扫描 MAIN1 普通 ST 返回 `cacheProfile=not_yet_linked`。此时仍用相同 ID、当前工程 SHA 和登记 SHA 提交。GX 保存重开后回读剩余 ST 和首次生成的 MAIN1 链接。

初始、待机及无执行类型指定的单一 `MAIN1` 也可直接删除唯一已转换的普通 ST，并保留父文件。文件模式从 `file registered catalog list` 获取实际父文件 ID、程序名与程序 ID。关闭工程，以同一组身份、当前工程 SHA 和登记 SHA 执行 `file registered fx5u prg delete-preflight`，预期返回 `sole_compiled_initial`、`sole_compiled_standby` 或 `sole_compiled_unspecified`，再提交 `delete`。用 GX 重新分配、保存关闭后，以原文件 ID、更新后的工程 SHA 和 `--execution-order 1` 执行 `file registered fx5u prg add`，同传 `--code-file`、`--definition-file` 和 `--comments-file`。

编辑器模式用 `daily st delete` 和 `daily st create`，明确传入 `--kind PRG`、`--clipboard-policy preserve` 和 `--execution-target initial:MAIN1`、`standby:MAIN1` 或 `unspecified:MAIN1`。在删除及新建之后分别重新分配、保存重开。用 `daily st order` 核对目标文件和原扫描 MAIN 顺序，配合 `file registered catalog labels`、`file registered st read` 逐项回读。需要保留旧 ST 时使用解除登记和回登流程。

### 将草稿登记到已有扫描文件

build182 支持文件模式把未登录 ST 草稿移入已核验的 FX5U 原扫描 `MAIN`。build183 使用同一命令将已解除登记并经 GX 重新分配的 ST 回登到已核验的空扫描 `MAIN1`。空文件指定现有 `MAIN1` 的 ID 和位置 `1`。build187 支持已有同伴的扫描 `MAIN1`，传入实际 ID 和请求的一基位置。文件事务更新归属和顺序，保留原调度参数。使用 `file registered catalog drafts/draft` 核对草稿 ID，使用 `catalog list` 核对目标扫描文件 ID、最新工程 SHA 与登记 SHA。显式给出从 1 开始的文件内插入位置。预检通过后只提交一次，GX 全部转换（重新分配）、保存关闭，再回读实际归属、顺序、正文和声明。

```powershell
gx3 file registered fx5u draft register-existing-preflight --name <草稿名> --object-id <草稿ID> --execution-target-id <MAIN文件ID> --execution-order <位置> --workspace <workspace> --project <gx3> --gx-controller <dll> --expected-project-sha256 <sha> --expected-registration-sha256 <registration-sha> --project-closed true --json
gx3 file registered fx5u draft register-existing --name <草稿名> --object-id <草稿ID> --execution-target-id <MAIN文件ID> --execution-order <位置> --workspace <workspace> --project <gx3> --gx-controller <dll> --expected-project-sha256 <sha> --expected-registration-sha256 <registration-sha> --project-closed true --json
```

编辑器模式使用下面的命令将已解除登记并经过 GX 重新分配的 ST 回登到已有的空扫描 `MAIN1`。命令提交前核对目标文件及草稿 ID、保存 SHA 和实际 GX 窗口。默认保护剪贴板，正文走原生读法。成功后通过 GX 全部转换（重新分配）、保存关闭及重开回读核对对象身份。当前已验 192 DPI。build185 也支持已有的原扫描 `MAIN`，该目标必须指定一基位置。build187 支持非空 `MAIN1`，用相同命令传递 `--execution-order <位置>`，CLI 在回读其余程序相对顺序后定位草稿。

```powershell
gx3 daily st register-existing --kind PRG --name <草稿名> --object-id <草稿ID> --execution-target MAIN1 --execution-target-id <MAIN1文件ID> --expected-project-sha256 <sha> --gx-controller <dll> --workspace <workspace> --project <gx3> --pid <GX进程ID> --json
gx3 daily st register-existing --kind PRG --name <草稿名> --object-id <草稿ID> --execution-target MAIN --execution-target-id <MAIN文件ID> --execution-order <位置> --expected-project-sha256 <sha> --gx-controller <dll> --workspace <workspace> --project <gx3> --pid <GX进程ID> --json
```

### 将草稿回登已有初始 MAIN1

build191 支持把已通过 GX 重新分配清除旧 P-code 的未登录普通 ST，插回有普通 ST 同伴的初始 `MAIN1`。build192 支持回登到已核验的空初始 `MAIN1`，指定该文件原 ID 及位置 `1`。文件模式使用上节 `register-existing-preflight/register-existing`，将 `--execution-target-id` 设为目录返回的 `InitialProgram` 文件 ID，传入最新工程和登记 SHA 及明确的一基位置。编辑器模式用下列命令。两种模式均须重新分配、保存关闭并重开，核对原 ID、完整声明、正文和顺序。

```powershell
gx3 daily st register-existing --kind PRG --name <草稿名> --object-id <草稿ID> --execution-target initial:MAIN1 --execution-target-id <初始文件ID> --execution-order <位置> --expected-project-sha256 <sha> --gx-controller <dll> --workspace <workspace> --project <gx3> --pid <GX进程ID> --json
```

### 解除事件或恒定周期 MAIN1 的 ST 登记

build193 文件模式仍使用 `fx5u draft unregister-preflight/unregister`，用目录返回的真实事件或恒定周期 MAIN1 ID 及目标 ST ID。编辑器模式使用上节 `daily st unregister`，将 `--execution-target` 设为 `event:MAIN1` 或 `periodic:MAIN1`。build193 事件文件验收已核验位 ON 参数和多程序解除，build195 补验唯一项及空事件文件。恒定周期文件校验 CPU 与 GX 侧 I31 周期一致，可保留已核验空文件。重新分配、保存重开后核对草稿、源文件与调度参数。

### 草稿回登已有事件或恒定周期 MAIN1

build194 对已核验的非空位 ON 事件文件及恒定周期文件，复用 `fx5u draft register-existing-preflight/register-existing`。使用 `catalog list` 返回的准确文件 ID、最新 SHA 和一基位置。要回登的草稿应已通过 GX 重新分配清除旧 P-code。编辑器使用 `daily st register-existing`，将 `--execution-target` 设为 `event:MAIN1` 或 `periodic:MAIN1`，并指定工程保存 SHA、准确 GX PID、草稿 ID、目标文件 ID 和 `--execution-order`。空恒定周期文件的位置为 `1`。GX 重新分配并保存重开后，核对原调度、执行顺序和正文声明。

### 解除并回登事件 MAIN1 的唯一 ST

build195 使用同一事件文件 ID，在已核验的 `event:MAIN1` 解除唯一 ST 后保留原空事件文件。重新分配、保存关闭确认旧 P-code 清理，再通过 `register-existing` 回登第 `1` 位。文件预检及写入用实际文件 ID 和最新工程及登记 SHA，编辑器继续使用 `event:MAIN1`、准确 GX PID 和保存 SHA。SM401 位 ON、2049 ms 清除和 27 s 不清除已完整往返验收。M731 位 ON、不清除和中断 I17／I177 也通过完整双模式往返。调度保持原字节，设备实际触发独立验收。

build426 已验同一工程内两个非空事件文件 `MAIN1`、`MAIN2` 之间的双向迁移，解除后源文件仍有 ST 同伴。文件模式先用 `catalog list` 取源文件、目标文件、程序和最新指纹，按源文件 ID 运行 `draft unregister-preflight/unregister`。GX 重新分配并保存关闭后，用 `catalog draft` 核对同一程序 ID 与新 SHA，再以目标文件 ID 和 `--execution-order` 执行 `draft register-existing-preflight/register-existing`。编辑器模式分阶段用 `daily st unregister` 和 `daily st register-existing`，选择准确的 `event:MAIN1` 或 `event:MAIN2`，其中回登同时指定目标文件 ID 和位置。最后重新分配、保存重开并回读两个文件的顺序、ST 和局部声明。build428 另验同一普通 ST 从 MAIN3 迁至已有 MAIN1 第 2 位，再回迁至保留的空 MAIN3 第 1 位。文件及编辑器均按该流程执行，回登前核对最新保存指纹、草稿和目标文件 ID。

build428 已验三个事件文件同时存在时，解除 `event:MAIN3` 的唯一 ST，保留空 MAIN3，再将同一程序按位置 1 回登。两种模式均在解除后执行 GX 重新分配、保存关闭，再以草稿回读的程序 ID 和原 MAIN3 文件 ID 回登。回登后再次重新分配、保存重开并核对正文、局部声明和三个事件条件。build431 另验接收既有草稿的新建空 MAIN3。先在 GX 对空文件重新分配、保存关闭，再用与上述相同的登记入口，指定原目标文件 ID 和第 1 位。保存的空文件保留 2050，登记后按已核验的原生顺序结构回读。常规分步创建首个 ST 可使用 `daily st create-first`。

build639 的 `daily st inspect-menu --kind PRG --name <程序名> --clipboard-policy preserve` 使用原生正文读回并观察菜单。对未登录程序可加 `--execution-target unregistered`。该命令只观察，不登记。

在已存在宏 FB、MAIN1 与 MAIN2 各有 ST 的已验 FX5U 样本，空 `event:MAIN3` 的首个 ST 可分步创建。先用 `daily st create-file --execution-target event-new:MAIN3` 保存关档并核对空目标。再用 `daily st create --execution-target unregistered` 提交完整正文和局部声明，GX 重新分配并保存关闭。读 `file registered catalog drafts`、`catalog draft` 和 `catalog list`，取得最新保存 SHA、草稿 ID 和空 MAIN3 的文件 ID。重开同一独立副本，执行 `daily st register-existing --kind PRG --execution-target event:MAIN3 --execution-target-id <MAIN3-ID> --object-id <草稿ID> --execution-order 1`，同时给出工程、工作区、ST 名、控制器、准确 PID 和最新保存 SHA。再做 GX 重新分配、保存重开及完整磁盘回读。build624 另验直接 `daily st create-first --execution-target event:MAIN3 --execution-target-id <MAIN3-ID> --name <ST名>`。使用原生目录读出的准确空文件 ID 与最新保存 SHA，传登记 SHA、控制器、工程和 PID。直接创建会在新 ST 页面稳定后回读，保存关闭重开后再补正文及局部标签。已验紧凑窗口恢复、剪贴板保护及 GX 重新分配。分步登记在空剪贴板下实测通过。build637 复现 GX 原生拖放清空非空剪贴板。build638 的 `daily st register-existing` 在所有复用该拖放入口的既有执行文件上，先检查剪贴板是否为空。检测到已有格式或所有者时返回 `DailyDraftRegistrationClipboardOccupied`，停止发送拖放。状态变化也会在输入前停止。本命令沿用 `--clipboard-policy preserve`，由调用方保留同一工作流状态。新建首条 ST 时可按适用条件使用 `daily st create-first`。

build711 可给上述 `daily st register-existing --execution-target event:MAIN3` 显式追加 `--clipboard-policy preserve-text`。只接受已核验的标准 Unicode、ANSI、OEM 文本及区域格式。Bridge 在拖放前临时清空，等待 GX 释放内部格式，再逐字节恢复，系统序号和所有者可能变化。默认 `preserve` 继续要求空剪贴板。其他格式在拖放前拒绝。恢复结果不明时，先检查原位置和目标执行文件，避免重放。

同一入口可显式使用 `--clipboard-policy preserve-native`。build774 在独立 Windows 窗口站验证增强图元、Windows 派生的旧图元，以及与图元共存的 HGLOBAL `Link Source` 和 `Link Source Descriptor` 成对恢复。此策略也包含已核验的标准文本、HTML、RTF、PNG、真彩色截图和带复制效果的 Unicode 文件列表。遇到缺少配对格式、不受支持的 OLE 容器或内容变化时按诊断保留现场。build779 已在 GX 1.128J 实测增强图元和内存链接组合下的拖放、保存重开及跨进程逐字节恢复，涉及 96 和 192 DPI。实测对象为已登记独立副本的现有 `event:MAIN3` 草稿回登。其他 OLE 负载按独立证据判定。阶段证据见同包 `VALIDATION.json`。

build782 的 `preserve-native` 增加可核验的 `CF_PALETTE`，保留调色板条目顺序、颜色、标志以及配套打包 DIB 和伴随格式。覆盖有实际可读句柄的 24 位 DIB 和 8 位索引 DIB 组合，不能据此视为支持直接发布且跨进程不可读的 24 位 HBITMAP。默认 `preserve` 的空剪贴板要求继续适用。 延迟 OLE 虚拟文件仍在取数前拒绝；原生延迟 HTML 的读取可能触发宿主渲染，即使剪贴板序号未变。显式快照不能保证保留延迟状态。

build807 候选为既有 `event:MAIN1` 和 `event:MAIN2` 开放显式 `preserve-text`、`preserve-native`。两目标的参数门禁和隔离窗口站的格式恢复已验证，GX 拖放和保存重开仍待验。按同包 `VALIDATION.json` 选择已实测范围。

build826 独立候选的 `daily st register-existing` 可对以下既有执行文件显式使用 `--clipboard-policy preserve-text` 或 `--clipboard-policy preserve-native`：

- 扫描 `MAIN`、`MAIN1`
- 初始 `initial:MAIN1`、`initial:MAIN2`、`initial:MAIN3`
- 恒定周期 `periodic:MAIN1`
- 事件 `event:MAIN1`、`event:MAIN2`、`event:MAIN3`
- 待机 `standby:MAIN1`、`standby:MAIN3`
- 无执行类型 `unspecified:MAIN1`

默认 `preserve` 仍要求拖放前剪贴板为空。初始 MAIN3 实机已验含 `DataObject` 和 `Ole Private Data` 时，两种显式策略在拖放前退出，GX 工程和剪贴板未变。该构建的非事件原生拖放成功路径仍待验。遇到 `DailyDraftRegistrationClipboardOccupied` 时保留剪贴板，按用户选择的模式继续。该能力须以实际 CLI 构建和同版验收为准。

build828 在 GX Works3 1.128J 独立副本实测 `initial:MAIN3`。已刷新的六格式 OLE 文本在无所有者、完整私有标记匹配 Unicode、Locale、ANSI、OEM 声明顺序时，可为 `daily st register-existing` 显式选择 `--clipboard-policy preserve-native`。按实际保存档核对草稿 ID、空目标文件 ID 和位置 1。CLI 完整回读正文和声明，并核对捕获的六种格式字节已恢复。随后执行 GX 重新分配、保存关闭，并在重开后按相同程序 ID 从磁盘复核。保留默认 preserve 的空剪贴板要求。活跃或延迟 OLE 提供者以及未识别的布局在拖放前拒绝。按同包 VALIDATION.json 核对实测范围。

build829 在 GX Works3 1.128J 补齐上述 12 个选择器的实机证据，当中九案使用该构建。现有程序文件草稿回登使用 `daily st register-existing` 和 `--clipboard-policy preserve-native`。该策略在 Win10 22H2 x64 接纳 49 种已刷新、无所有者的文本声明顺序。必须明确声明 Unicode，可带各一项 ANSI、OEM、Locale，私有结构和全部公开格式须匹配。默认 preserve 仍要求空剪贴板。碰到活跃、延迟或未知布局时，工具在拖放前拒绝。保存重开后按原程序和标签 ID 核对。适用构建和真实 GX 覆盖请查同包 VALIDATION.json。

build898 增加 Win10 22H2 x64 上一类已刷新、无所有者的 OLE Unicode 文件列表。使用已有 `daily st register-existing --clipboard-policy preserve-native`，匹配 `CF_HDROP`、明确复制效果和两项已取证的完整 OLE 标记。项目、程序及目标文件身份和保存 SHA 的参数继续适用。CLI 暂时腾空剪贴板供 GX 原生拖放，随后恢复匹配的全部格式。移动、未知格式和仍在运行的提供者于拖放前拒绝。实际 GX 目标及生产者范围见同包 `VALIDATION.json`。

### 在非空初始 MAIN2 和待机 MAIN3 之间迁移既有 ST

适用于已登记、已通过 GX 转换，且恒定周期 MAIN1、初始 MAIN2 和待机 MAIN3 共存的已核验 FX5U 布局。解除后源文件须保留至少一个程序。用 `catalog list` 核对源和目标的实际文件 ID、当前工程 SHA、登记 SHA 及 ST ID。文件模式按源文件 ID 执行 `draft unregister-preflight/unregister`。GX 重新分配并保存关闭，再用 `catalog draft` 核对同一程序 ID、完整声明和正文。使用新工程 SHA、目标文件 ID 和一基执行位置执行 `draft register-existing-preflight/register-existing`。登记后再次执行 GX 重新分配、保存重开，核对归属和顺序。回迁重复同一流程并交换源和目标。

编辑器模式使用 `daily st unregister --execution-target standby:MAIN3` 或 `initial:MAIN2` 解除。使用 `daily st register-existing` 指定目标选择器、对应 `--execution-target-id` 及 `--execution-order` 回登。每次操作传准确工程、PID、控制器和最新保存 SHA。默认保护剪贴板，CLI 依据实际 GX 窗口维持视口，定位完成后随本次操作恢复。登记到初始 MAIN2 返回已核对的实际位置，完整正文和声明在 GX 重新分配、保存关闭及重开后核对。两种方向均须在解除和登记之间完成一次重新分配和保存。

### 解除和回登待机或无执行类型指定 MAIN1 的唯一 ST

build196 对已核验的待机、无执行类型指定文件复用 `fx5u draft unregister-preflight/unregister` 和 `register-existing-preflight/register-existing`。通过 `catalog list` 获取真实程序文件 ID，用目标 ST ID、最新工程和登记 SHA 提交。编辑器模式用 `daily st unregister` 或 `daily st register-existing`，将 `--execution-target` 设为 `standby:MAIN1` 或 `unspecified:MAIN1`，核对保存 SHA 和实际 GX PID。解除后经过 GX 重新分配清除旧 P-code，再回登同一个文件 ID 的第 `1` 位。保存重开后核对原始参数、正文、局部声明和执行文件归属。

### 恒定周期、待机及无执行类型指定的多程序补验

build196 另在已有两条普通 ST 的三个 `MAIN1` 验证解除第 2 项，再回登原文件第 1 位。命令继续使用对应的 `periodic:MAIN1`、`standby:MAIN1` 或 `unspecified:MAIN1`，文件模式指定实际对象 ID。重新分配后同时核对原同伴、归属、相对顺序和原调度参数。

### 文件模式新建 PRG 的混合标量（build227）

用 file registered fx5u prg add 的扩展类型路径可在新建 PRG 同笔提交普通 WORD、DWORD、REAL 局部变量，以及原有标量、数组和 FB 实例。已实测完整正文、11 条简中和实际 MAIN 调用，GX 重新分配和保存重开通过。既有局部表仍使用对应的 local patch 入口。

### 按执行文件定位 PRG 局部标签（build238）

使用 `daily label list --scope local --owner-kind PRG --owner <程序> --execution-target <执行文件>`。扫描例为 MAIN，事件例为 event:MAIN1。单行 add/update/delete、patch-preflight/patch 和局部 CSV import 可带同一执行目标。批量写入使用本次完整表的 `--expected-table-sha256`。目标标签页已打开时仍核对执行类别与程序归属。

### 编辑器普通 Global 双字保址改型（build239）

用 `daily label update --scope global --owner Global --name <标签> --definition <类型字段JSON>`。候选只含 `{"数据类型":"REAL"}`。已实测普通 DWORD 在 D954–D955 改为 REAL，命令使用原生类型编辑及完整 Global 表回读并保护剪贴板。写入前由调用方核对使用该变量和地址的程序。 build240 实测同一声明由 REAL 改回 DWORD，候选只含 `{"数据类型":"DWORD"}`。 build241 另验 REAL 和 DWORD 各自双向改为 DINT，表达式仍由调用者核对。

### 编辑器模式维护普通 Global 数组

依次用 daily label list、daily label add/update/delete，均带 --scope global --owner Global、准确 GX PID 和默认剪贴板策略。新增定义用 {"类":"VAR_GLOBAL","数据类型":"ARRAY [2..5] OF INT"}。改界定义只提供新数据类型。简中使用 {"Chinese Simplified/简体中文":"采样窗口"}。每次原生编辑后重新打开准确 Global 标签页并逐项比对整表。以不同批次分别完成 GX 重新分配和保存关闭，重开与磁盘再次回读。build269 实测 INT 一维及 REAL 二维。build270 另验 BOOL、WORD、DWORD 和 DINT，含跨字 BOOL、三维 DWORD 及页内旧维界校验。由调用方检查使用方和影响。

build588 文件模式用 `file registered fx5u global array-preflight/array` 的 `reshape` 更新未绑定普通或保持数组的完整形状。候选示例 `{"operation":"reshape","name":"aBridgeGlobalShape","expectedRowId":34,"expectedType":"ARRAY [0..1,1..2] OF INT","dataType":"ARRAY [0..1,1..2,2..3] OF REAL","declarationClass":"VAR_GLOBAL"}`。RowID 取本次回读；保持数组传 `VAR_GLOBAL_RETAIN`。已有手工分配或引用时会拒绝。编辑器按准确 Global 页用 `daily label update` 修改原生数据类型格。两种模式均需在 GX 重新分配和保存重开后复核原生自动地址。

build617 普通 Global 的自动分配数组支持 TIME 和有界 STRING／WSTRING。文件模式沿用 `file registered fx5u global array-preflight/array`，新增例为 `{"operation":"add","name":"aDelay","dataType":"ARRAY [0..1,1..3] OF TIME","commentZhCN":"全局采样时延"}`，提交时用实际 Global 对象 ID、工程 SHA、登记 SHA 和关闭状态。仅改同维数边界用 `resize`，变更字符串容量用 `reshape`，提供完整 `expectedType`、`dataType` 和准确 `expectedRowId`。删除同样提供完整旧声明和行 ID。编辑器用 `daily label add/update/delete --scope global --owner Global`，简中注释独立提交，按默认策略保护剪贴板。保存重开后用 `catalog labels --kind GLOBAL --name Global` 核对列 3 类型和容量、列 16 注释、逐维边界及 GV 分配。

build618 将 Global 自动分配的 TIME、STRING 和 WSTRING 数组纳入保持类别流程。文件模式的 `migrate-class` 例为 `{"operation":"migrate-class","name":"aDelay","expectedRowId":37,"expectedType":"ARRAY [0..1,1..3] OF TIME","expectedClass":"VAR_GLOBAL","declarationClass":"VAR_GLOBAL_RETAIN"}`。反向对调两个类别字段。持有保持类时扩容或删除仍提供 `declarationClass:"VAR_GLOBAL_RETAIN"` 以及完整旧声明和准确行 ID。编辑器用 `daily label update --scope global --owner Global` 单独修改 `类`，扩容单独修改 `数据类型`。保存重开后核对实际类别和 GV，手工设备绑定另行处理。

零保持 Global 表可用 build619 直接新增首项 TIME、STRING 或 WSTRING 保持数组。文件模式 `global array-preflight/array` 的 `add` 明确提供 `declarationClass: "VAR_GLOBAL_RETAIN"`，首项需要已核验 CPU 配置。编辑器用 `daily label add --scope global --owner Global`，声明 JSON 提供 `类` 和完整 `数据类型`，另用 `daily label update` 提交简中注释。保存重开后回读唯一保持声明、列 3 容量和自动 GV。

build619 `global bind-preflight/bind` 接受普通和保持 Global TIME、STRING、WSTRING 数组。提供准确 `expectedRowId`、带各维和容量的 `expectedType`、`expectedClass`、`expectedAddress` 和 `address`。例如 `{"name":"aBridgeOrdText","expectedRowId":41,"expectedType":"ARRAY [0..1,1..3] OF STRING[16]","expectedClass":"VAR_GLOBAL","expectedAddress":"","address":"D420"}`。此样本占用 D420–D473。用实际登记及工程 SHA 和 Global 对象 ID 预检，分别核对目标的 `before`／`after` 首尾。解绑把 `address` 设为空字符串。编辑器用 `daily label update --scope global --owner Global` 单独写 `分配(软元件/标签)`，原生整表回读并保护剪贴板。转换保存重开后用 `catalog labels` 核对声明、实例和手工首址。

保持类数组新增定义用 `{"类":"VAR_GLOBAL_RETAIN","数据类型":"ARRAY [3..19] OF BOOL"}`，并回读原生类别。改界仅提交数据类型字段，注释单独提交。build271 在已有保持声明的 FX5U 副本验证 BOOL、INT、DINT 三种布局。GX 重新分配后核对自动地址及其他标签。

保持数组类别迁移用同一 `daily label update`，候选只给 `{"类":"VAR_GLOBAL_RETAIN"}` 或 `{"类":"VAR_GLOBAL"}`。build272 验收首个保持数组、迁出唯一保持数组及从零保持声明迁入两项数组。GX 原生表回读类别后，重新分配并保存重开再次核对自动地址。

普通 Global 数组手工分配用 `daily label update --scope global --owner Global`，在定义中只提交 `{"分配(软元件/标签)":"M1470"}`。当前 GX 操作按默认策略保护剪贴板。新绑、改绑、解绑后会重开标签页并核对整表，空字符串用于清空手工首地址。GX 重新分配、保存关闭和重开后再核对完整占用。build273 实测一维 BOOL 和三维 DWORD。

保持数组也可用同一 `daily label update` 单独维护分配列。选择整个地址范围位于锁存区的 M 或 D 首地址。build274 实测 BOOL、DINT 两种布局的绑定、改绑和解绑。GX 重新分配后复核类别、完整范围和自动地址，手工分配在锁存区的实际掉电结果另验。

### build315 IEC 替换进度观察

精确识别 GX 原生导入进度窗后，build665 单次确认的观察上限为 600 秒。无可核对的进度仍为 60 秒。收到了部分结果或超时时，先只读核对目标结构是否已更新，保留候选和原始回执，再按已证阶段续办。

### 同一 Global 表内多个直接结构体实例的尾追加

build316 实测同一已登记 FX5U 副本中，两个 `VAR_GLOBAL` 直接实例引用同一扁平标量结构，且两根都无手工设备分配。

- 文件模式用 `file registered fx5u struct append`，传准确结构体名称与对象 ID、已关闭、当前工程 SHA、登记 SHA 和候选 JSON。候选例如 `[{"name":"bMultiGlobalTail","dataType":"BOOL","comment":"双全局实例共用成员"}]`。提交后用 `file registered catalog labels` 读取结构定义和 Global 表，GX 重新分配及保存重开后再次读取。
- 编辑器模式用 `daily structure append`，传实际工程、PID、控制器路径、结构体名称、`--clipboard-policy preserve` 和原生候选。候选例如 `{"name":"bMultiGlobalTail","dataType":"BOOL","commentZhCn":"双全局实例共用成员"}`。命令核对两根并回读结构，返回 `globalUses`。随后单独执行 GX 重新分配、保存关闭及重开回读。
- 跨表、多根含手工分配、保持类和数组根仍需精确证据。

在同一双根布局重排时，文件用 `file registered fx5u struct order --order-file <TSV>`，TSV 要给出每个成员的当前行、目标行、名称和类型。编辑器用 `daily structure update --definition <IEC XML>`，候选包含完整结构成员及注释。两种模式保存重开后校验成员、Global 根及叶实例；文件保留定义 InstanceID，GX IEC 原生替换会重建内部定义 InstanceID。

同一无手工分配双根布局的标量改名、改型和删除，使用 `file registered fx5u struct patch-member-preflight` 和 `patch-member`，或 `daily structure rename-member/retype-member/delete-member`。候选需给出精确旧名称、旧类型以及按操作所需的新名称或类型。文件模式输入还包含 `operation`，用 `rename`、`retype` 或 `delete`。两种模式检查保存的 ST／梯形图成员和整实例引用。改型重建目标叶，删除清理该成员的全部叶和旧自动地址，保存后用 GX 重新分配并回读。

同一扁平标量结构兼有同表普通 Global 变量与直接 PRG 局部 VAR 时，build319 的文件入口为 `file registered fx5u struct append-local-preflight` 和 `append-local`，编辑器入口为 `daily structure append`。两种模式使用对象形如 `{"name":"bMixedUseTail","dataType":"BOOL","commentZhCn":"全局及局部实例共用成员"}`。核对工程及登记 SHA、结构对象 ID 和实际使用方；提交后核对 `directUses`、`globalUses` 及完整结构定义，再用 GX 重新分配、保存重开和磁盘回读。

两个普通 Global 及一个 PRG 局部 VAR 共用同一扁平标量结构时，重排用 `file registered fx5u struct order --order-file <TSV>` 或 `daily structure update --definition <完整 IEC XML>`。文件 TSV 给出每个成员的当前行、目标行、名称和类型。保存重开后核对三个外部使用方及自动分配；文件保留定义 InstanceID，GX 原生 IEC 替换重建内部定义编号。

build321 将 `file registered fx5u struct patch-member-preflight / patch-member` 与编辑器 `daily structure rename-member/retype-member/delete-member` 扩展到同一扁平标量定义被上述两个普通 Global 和一个直接 PRG 局部 VAR 共用的布局。引用检查涵盖目标成员及三个整实例名称。文件返回 `globalInstanceNames`、`localInstanceNames` 和旧自动分配清理数；再按正常 GX 重新分配、保存重开流程逐个核对三个使用方。

#### 保持型直接 Global 结构实例和普通／保持根共用类型

已有保持声明的已登记 FX5U Global 表，使用 `file registered fx5u global structure-preflight`、`structure`，指定 Global 对象 ID 和最新工程、登记 SHA。定义 JSON 包含 `operation: "add"`、`name`、`dataType`、`typeObjectId`、`declarationClass: "VAR_GLOBAL_RETAIN"` 及可选的 `commentZhCN`。这是已有扁平标量定义的直接实例。用 `file registered catalog labels --kind GLOBAL --name Global` 核对所有旧行及新行类别、类型、简中注释。

编辑器用 `daily label add --scope global --owner Global --name <实例> --definition <JSON>`，字段为 `类: "VAR_GLOBAL_RETAIN"` 和 `数据类型: "<结构名>"`。用 `daily label update` 单独指定 `Chinese Simplified/简体中文`，并以 `daily label list` 回读实际值。GX 插行可能继承前行的备注，读取新增行的原生字段后再核对显式注释。剪贴板策略用默认 `preserve`。

同表普通和保持直接 Global 实例共用扁平结构、均无手工分配时，文件用 `file registered fx5u struct append` 和 `--definition-file`，候选数组元素形如 `{"name":"bRetainProbeTail","dataType":"BOOL","comment":"普通与保持实例共用成员"}`。编辑器用 `daily structure append --name <结构名> --definition <JSON>`。结构行、实例身份及原分配回读后，在 GX 重新分配、保存关闭、重开并再次从磁盘读取。已验两个普通和一个保持根。手工绑定、嵌套和成员重排或改删按各自的已验证入口。

同表两个普通直接 Global 和一个保持直接 Global 根共用扁平标量结构且均无手工绑定时，build323 文件模式使用 `file registered fx5u struct order --order-file <TSV>`。提供所有成员的当前行、目标行、名称及类型。编辑器使用 `daily structure update --definition <完整 IEC XML>`，携带每项原注释。经 GX 重新分配、保存重开后核对保持类别、RowID、三个根的成员关系及实际自动地址。编辑器导入会重建结构定义自身的 InstanceID。

同一结构由同表两个普通和一个保持型直接 Global 实例使用、均无手工绑定时，使用 `file registered fx5u struct patch-member-preflight/patch-member` 或 `daily structure rename-member/retype-member/delete-member`。指定精确旧名、旧类型及新名称或新类型，文件候选增加 `operation: "rename" | "retype" | "delete"`。核对三个使用位置、保持类别及完整成员。已保存源中的成员或整实例引用会在写前拒绝。改型或删除后由 GX 重新分配，保存重开再读磁盘。

维护现有保持型直接 Global 实例的简中注释或删除时，文件使用 `file registered fx5u global structure-preflight/structure`。候选带 `operation: "comment"` 或 `"delete"`、`name`、`dataType`、`typeObjectId`、`expectedRowId`、`expectedClass: "VAR_GLOBAL_RETAIN"`，注释另传 `commentZhCN`。删除前拒绝已保存引用和手工分配。编辑器用 `daily label update/delete --scope global --owner Global`，删除前用同一关闭档的文件预检核对引用和分配。编辑器删除后自动重开 Global 页，对照整表；再执行重新分配、保存重开和磁盘回读。

保持型直接扁平结构实例更名用 `file registered fx5u global structure-preflight/structure` 和 `operation: "rename"`，提供旧 `name`、新 `newName`、`dataType`、`typeObjectId`、`expectedRowId`、`expectedClass: "VAR_GLOBAL_RETAIN"`。只修改已保存源码无引用的实例。普通与保持双向迁移用 `operation: "migrate-class"`、`expectedClass` 和 `declarationClass`，其余身份字段同上，现有根为直接实例时省略数组维度。编辑器用 `daily label update` 各次只指定 `标签名` 或 `类`，更名前对同一关闭档做只读引用预检。两种模式均仅验无手工地址的扁平实例，保留旧自动分配至 GX 重新分配。保存重开后以新类别的实际地址为准。

build327 的 `file registered fx5u struct append-local-preflight/append-local` 与 `daily structure append` 扩展到两个普通 Global、一个保持 Global 和一个直接 PRG 局部 VAR 共用扁平定义且均无手工地址的布局。输入仍为单个 `name`、`dataType` 和可选 `commentZhCn`。回读 `globalUses.retained` 与 `directUses`，核对结构和局部表，再重新分配、保存重开并分别核对 GV 与 LV。

build328 支持两个普通 Global、一个保持 Global 和一个普通 PRG 局部 VAR 共用扁平结构且均无手工地址时的重排和成员维护。重排用 `file registered fx5u struct order --order-file <TSV>` 或 `daily structure update --definition <完整 IEC XML>`。更名、改型、删除用 `file registered fx5u struct patch-member-preflight/patch-member` 或 `daily structure rename-member/retype-member/delete-member`。核对保留类、GV 与 LV，保存源码有整实例或目标成员引用时写前拒绝。GX 重新分配、保存重开后再次读完整定义和分配。

build329 文件模式通过 `file registered fx5u local patch-preflight/patch --kind FB` 向未实例化 ST FB 追加显式普通 VAR 标量数组。例如 `[{"operation":"add","name":"aSamples","dataType":"ARRAY [1..2,0..1,2..3] OF INT"}]`。编辑器通过 `daily label add --scope local --owner-kind FB --owner <FB> --fb-file <父文件>` 指定同一类型。文件从 `declaration.arrays` 核对每条轴，`rows.dataType` 返回元素类型。再用 GX 重新分配、保存重开。FX5U 实测可保存未被调用的普通局部四维 INT，但有调用和第四维访问时转换报 `0x11021008`，生产流程使用已验一至三维。

build587 支持同一未实例化 ST FB 的普通私有 VAR 数组整形状更新。用 `local patch-preflight/patch --kind FB` 提供完整旧、新数组声明，例如 `{"operation":"update","name":"aBridgeRankThree","expectedType":"ARRAY [1..2,0..1,2..3] OF INT","dataType":"ARRAY [1..2,0..1] OF REAL"}`。按实际 ID、工程 SHA、登记 SHA 和关闭状态校验，配套正文由 `--code-file` 同次提交。已调用目标返回 `FileDirectFbCallerScopeUnsupported`。编辑器按真实父文件和局部表指纹用 `daily label patch`，再用 `daily st write` 更新正文。用 GX 重新分配并保存重开，回读完整标签及正文。

调整已转换 PRG 局部数组前，用同一完整候选运行 `file registered fx5u local patch-preflight`，核对工程 SHA 后再调用 `patch`。build735 会检查已核验的普通直接自动 LV 字分配是否从目标首址前向内重叠。`FileDirectLocalArrayAllocationShared` 的 `firstWord`、`lastWord` 表示十进制目标字范围，已核验的冲突记录同时返回 `shared.firstWord`、`shared.lastWord`。遇到 `FileDirectLocalArrayAllocationUnverified`，先核对保存档分配及候选。

build736 同一入口核对已验证 FB 和结构体实例成员的自动 LV 字范围。嵌套成员的 `shared.address` 可能保留模板地址，回执的 `shared.firstWord` 和 `shared.lastWord` 是经核验的实例实际字坐标。冲突时先核对根行、成员身份和这两个范围。

build741 可新增普通和保持 Global 标量 TIME，候选每项提供 `name`、`dataType: TIME`、`declarationClass` 和 `commentZhCN`。普通类用 `append-scalar`，保持类用 `append-retain-preflight` 和 `append-retain`。使用已登记闭档副本、当前工程 SHA、登记 SHA 和实际 Global 对象 ID。GX 重新分配并保存重开后，回读两字自动分配和已保存类别。此次保持 TIME 验收使用已存在保持标量的工程。

build740 允许对已存在的普通或保持 Global 标量 TIME 使用 `global bind-preflight/bind`。从 `catalog labels` 取实际行 ID、类别和已存首址。普通类完整双字避开锁存区，保持类完整双字位于锁存区内。绑定、更改及清空后，做 GX 重新分配并保存重开。清空的 address 是空字符串。

build740 支持普通和保持 Global TIME 的手工 D 双字作为标量公开输入实参。预检要求原生首址及完整字对与 CPU 锁存规则一致。用原命令和完整 IEC、调用方清单提交，保存重开后核对手工地址、源标签、实例身份和所有相关正文。

build739 补齐 TIME 实参来自 `VAR_GLOBAL` 或 `VAR_GLOBAL_RETAIN` 的自动双字 GV。沿用同一份调用方清单和完整 IEC。文件预检从保存的声明、类别和原生地址核对完整字对。GX 重新分配和保存重开后，回读目标 FB、所有相关正文和 Global 源标签。手工 D 地址另按已验布局处理。

build738 扩展 FB 公开输入的文件改型和编辑器原位写入验收。实测直接 PRG 的局部变量、两个外层 FB 实例各自的局部变量与字面量同批使用。文件预检要求自动双字首址归属同一外层实例。GX 重新分配并保存重开后，回读目标标签、完整正文和调用关系。

build737 已验带直接调用及嵌套调用的 ST FB 公开标量 `VAR_INPUT` 在 DINT ↔ TIME 间改型，源输入无初值、常量及手工地址。文件用 `file registered fx5u retype-fb-input-preflight` 和 `retype-fb-input`，核对 `--expected-type`、完整 FB XML、`--callers-file` 及各调用方旧正文 SHA，再同次提交。编辑器用 `daily label patch-preflight/patch --local-write-route native-type` 修改数据类型，按原生整表 SHA 预检，再用 `daily st write --clipboard-policy native` 更新所有相关全文。验收候选用 TIME 字面量及 DINT 实参，实参语义与调用内容由调用方提供。

build616 同一入口可一次维护未调用 ST FB 的普通私有 TIME、STRING 和 WSTRING 数组。例如附加 `{"operation":"add","name":"aDelay","dataType":"ARRAY [0..1,1..3] OF TIME","commentZhCn":"定时采样"}`。同一批可加入 `ARRAY [0..1,1..3] OF STRING[16]` 与 `ARRAY [0..1,1..3] OF WSTRING[16]`。扩容传完整 `expectedType` 和 `dataType`，删除传完整 `expectedType` 并随 `--code-file` 移除引用。跨元素类型改型会拒绝。编辑器用 `daily label patch` 维护同一混合表，添加或扩容后写正文，删除前先移除引用。保存重开后从 `catalog labels` 核对原生类型和每一维、从 `registered st read` 核对正文。

build621 对已调用的 ST FB 使用相同的 `local patch-preflight/patch --kind FB`，另加 `--callers-file <JSON>`。候选限私有普通 VAR 二维 TIME、STRING 或 WSTRING 数组。清单列出所有直接 ST PRG 的 `name`、`objectId` 和 `instances`，例如 `[{"name":"PRG_BridgeFbRank","objectId":"156b297413e54fab","instances":["fbRankProbe"]}]`。实际 ID 以当前工程目录为准。确认原实例清单、局部表、候选正文与完整旧类型后提交一次。事务只在新建或删除时增减对应运行叶，扩容保留原 RowID 和实例编号。GX 重新分配后再次完整回读。发现手工分配、别名或间接调用时，在写前拒绝。

build622 扩展已调用 ST FB 私有扩展数组的清单，可列出直接声明该实例的 ST FB。用原来相同的 `--callers-file`，条目例如 `[{"kind":"FB","name":"BridgeSharedParentProbe","objectId":"31f23b5d0e672fcf","instances":["InnerProbe"]}]`。对象名称及 ID 以实际保存档为准。省略 `kind` 仍表示 `PRG`。清单按声明方列全实例名。CLI 会沿保存的原生调用图核对每个上游根和每级实例映射，并用同一事务维护目标数组。扩容或删除只处理对应运行叶的已核对自动 LV 分配。标量补丁仍使用 PRG 清单。 同一 FB 有多个直接调用 PRG 时，每个 PRG 分别列一项，并列全其声明的实例。漏列时预检或提交会给出保存档中的预期清单。 build623 扩展到一至三维的完整声明。扩容时提供旧、新的全部轴和字符串容量，删除时提供完整旧声明并核对待修改正文。

build330 默认 `preserve` 时，`daily st delete --kind PRG --name <程序> --execution-target event:<实际文件名>` 的两次正文读取优先使用原生文本，保留原有备份、执行位置与确认检查。原生文本无法验证时继续使用已有的受保护读取。FX5U 实测剪贴板序号和格式在删除、重新分配及保存重开后保持一致。


### 两个事件文件的独立位触发（build333）

`editor event read/set` 可针对已验证的 `MAIN1`／`MAIN2` 两事件存档。设备限 M／SM 位 ON；build334 使用成对清除参数分别切换策略，例如 `--expected-clear-output-and-timer false --clear-output-and-timer true`，保留设备时传相同的旧、新设备值。传当前保存 SHA、登记 SHA、GX PID 及目标的原生执行文件 ID。先按两个 ID 读取，再对单个目标执行 `editor event set --expected-device SM401 --device M2171`。GUI 应用后未自动保存；分别复读两个事件，再执行 GX 重新分配、保存重开和文件回读。结果不明不重放。详见[文件模式](fx5u-aoi.md#事件位-on-触发设备)。


### 双事件 MAIN2 的毫秒超时（build335）

`editor event switch` 使用[同样的源与目标条件](fx5u-aoi.md#双事件-main2-的毫秒超时build335)，提交前核对实际 GX PID、目标原生 ID、当前磁盘及登记 SHA。`editor event elapsed read/set --unit ms` 用于 MAIN2 的毫秒时长；同时用 `editor event read` 按 MAIN1 ID 核对兄弟位条件。确认应用不等于保存，随后单独转换、保存重开。build336 的同一入口也支持 MAIN2 的秒与毫秒双向切换，使用成对单位和数值，参数见上述文件模式参考。build336 的该场景限定 MAIN2 超时。其他双事件超时范围见下节。


### 双事件 MAIN1 的毫秒超时（build337）

`editor event switch` 及 `editor event elapsed read/set --unit ms` 可按准确 MAIN1 执行文件 ID 操作，参数参见[文件参考](fx5u-aoi.md#双事件-main1-的毫秒超时build337)。MAIN2 仍须为位 ON 并单独回读确认。明确核对当前保存 SHA、登记 SHA、PID，再分别验证 GX 转换和保存重开。


### 两个事件同时毫秒超时（build338）

对目标执行 ID 使用 `editor event switch`、`editor event elapsed read/set --unit ms`。分别回读两文件条件，继续按 PID、保存 SHA 和登记 SHA 绑定同一项目；应用后另做 GX 重新分配、保存重开。参见[文件参考](fx5u-aoi.md#两个事件同时毫秒超时build338)。

### 双事件秒与毫秒混用（build339）

用 `editor event elapsed set --expected-unit ms --unit s --expected-milliseconds 2879 --seconds 17` 更新 MAIN1。保持已核对的 PID、执行文件 ID、工程和登记 SHA。按两文件各自单位用 `editor event elapsed read --unit s` 或 `--unit ms` 核对。随后单独重新分配及保存重开。秒与位 ON 互切的步骤见[文件模式参考](fx5u-aoi.md#双事件秒与毫秒混用build339)。

### 双事件中断指针（build340）

`editor event interrupt read/set` 在已打开的登记副本中按 PID、执行文件 ID、保存 SHA 和登记 SHA 核对目标。修改示例 `--expected-pointer I23 --pointer I177`。类型切换用 `editor event switch`，参数见[文件模式参考](fx5u-aoi.md#双事件中断指针build340)。应用后核对另一事件，再独立执行 GX 重新分配和保存重开。

### 编辑器分步创建 MAIN3（build342）

在已登记的独立 FX5U 副本中使用 `daily st create-file --execution-target event-new:MAIN3`，传入 `--workspace`、`--project`、`--pid`、`--gx-controller`、`--expected-project-sha256` 和 `--expected-registration-sha256`。已有 MAIN1 和 MAIN2 须是已核验的 M／SM 位触发。创建后 GX 中只增加默认 SM401 的空文件，另行保存关闭。用 `file registered catalog list` 读取 `MAIN3` 的准确文件 ID 及最新保存 SHA。

重开同一副本，执行 `daily st create-first --execution-target event:MAIN3 --execution-target-id <MAIN3-ID> --name <ST名称>`，携带上述身份参数和最新保存 SHA。创建第一条 ST 后再次保存关闭和重开。随后使用带 `--execution-target event:MAIN3` 的 `daily label add` 和 `daily st write` 补声明及正文，并执行离线全部转换（重新分配）、保存关闭和回读。合并创建入口会在写入前拒绝。若结果为部分成功，先核对实际工程及保存 SHA。

### 三事件 M／SM 位触发（build343）

在已核验的 MAIN1／MAIN2／MAIN3 位 ON 项目中，用 `editor event read/set` 和执行文件 ID、PID、工程保存 SHA 和登记 SHA 定位。写入可同时指定新的 M／SM 与清除策略，参数见[文件模式示例](fx5u-aoi.md#三事件-msm-位触发build343)。应用后核对三文件，再另行转换和保存重开。

### 三事件混合超时（build344）

在登记副本中按保存 SHA、登记 SHA、PID 和准确文件 ID，使用 `editor event switch` 在位 ON 与毫秒超时之间切换，再用 `editor event elapsed set` 在毫秒和秒之间更改。参数同文件模式，省略 `--project-closed`。以 `editor event elapsed read --unit ms` 或 `--unit s` 对保存后的超时条件回读，并在 GX 重新分配和保存重开后复核全部三槽。

### 三事件中断（build345）

按准确工程路径、PID、当前保存 SHA、登记 SHA 和文件 ID，使用 `editor event interrupt read` 读取指针及定位证据，使用 `editor event interrupt set --expected-pointer I17 --pointer I177` 修改。改触发类型用 `editor event switch`，毫秒和秒之间的切换用 `editor event elapsed set`。分别回读三个文件，GX 重新分配、保存重开后再核对磁盘参数。

### 已有 MAIN3 的 ST 追加、排序和删除（build346）

编辑器模式在登记副本按 PID 和工程路径执行 `daily st create --kind PRG --execution-target event:MAIN3 --execution-order 1`，提供名称、正文、声明和简中注释，再用 `daily st move --execution-target event:MAIN3 --execution-order 2` 移位。使用 `daily st order --execution-target event:MAIN3` 回读顺序。重新分配及保存重开后，可用 `daily st delete --kind PRG --execution-target event:MAIN3` 删除目标。首条 ST 的分步登记仍使用 `create-file` 和 `create-first`。若收到部分成功，先核对原生对象与磁盘 SHA。

### 编辑器改绑恒定周期 I28–I31（build348）

已登记 FX5U 的单一恒定周期 MAIN1 用 `editor periodic read` 核对当前指针及实际时长。提供准确 PID、执行文件 ID、工作区、项目、控制器及两个 SHA。用 `editor periodic assign --expected-pointer I31 --pointer I28` 改绑。应用后须保存，再以新 SHA 调 `editor periodic set --expected-period-ms 100 --period-ms 137` 改当前指针的时长。保存关闭后用文件模式回读，GX 重新分配后再次核对。

### 未绑定结构体成员的宽标量改型（build349）

在已登记 FX5U 独立副本用 `daily structure retype-member`，按工程、PID、结构名和控制器定位对象。UTF-8 JSON 使用 `name`、`expectedType`、`dataType`。四个直接使用方的扁平结构已验 BOOL、WORD、INT、DWORD、DINT、REAL。目标须无手工绑定及保存引用。核对原行、五个目标叶和新的自动地址。分别保存、重新分配并重开复查。

### 已实例化扁平结构的宽标量改名及删除（build350）

在登记并打开的独立副本，`daily structure rename-member` 使用成员名、`expectedType` 和 `newName`，`daily structure delete-member` 使用成员名及 `expectedType`。验收覆盖非 stComm、未绑定的 WORD、INT、DWORD、REAL，结构由普通 Global、保持 Global 及 PRG 局部共同使用。命令核对保存引用、目标行和剪贴板。应用后保存，GX 重新分配并重开核对。

### 排序视图中的原生成员定位（build479）

仍使用 `daily structure rename-member/retype-member` 和同一候选格式。列头排序可能改变可见位置。已有标量的名称与原生声明位置不匹配时，CLI 逐行核对实况表与原声明的名称集合，再按准确成员名和原值提交。已实测带 D/M 两组手工绑定的 DINT 更名及 DINT↔REAL。编辑器分别复验升序和降序视图，反向保存后的 19 张标签表与原 DINT 起点一致。改型候选沿用 `preserveBindings=true`，重新分配并保存重开后检查全部原分配。涉及插入或相邻位置的操作继续核对准确顺序。

### 编辑器追加未绑定结构体标量（build351）

在 GX 打开的已登记独立 FX5U 副本中，`daily structure append --name <结构名> --definition <JSON> --gx-controller <控制器DLL> --clipboard-policy preserve` 可追加 WORD、INT、DWORD、REAL 至已核验的非 stComm 扁平结构。JSON 字段为 `name`、`dataType`、`commentZhCn`。命令返回原生全表回读；保存及 GX 重新分配另由验证命令执行。

### 已有 PRG 追加显式标量数组（build354）

关闭并登记的 FX5U ST PRG 使用 `file registered fx5u local patch-preflight/patch`。定义可写 `{"operation":"add","name":"aReceivers","dataType":"ARRAY [1..2,0..1] OF REAL","commentZhCn":"接收数组"}`。可同笔提供 `--code-file`。按最新工程 SHA 与准确 PRG 身份提交后，回读标签表及正文，再做 GX 重新分配与保存重开。实测一维 WORD 与二维 REAL 和已有混合局部表。

### 保留行身份的局部简中注释（build447）

先用 `daily label list` 取得同一个局部表的 `data.table.sha256`，从已关闭的登记工程目录取得当前工程 SHA、对象 ID 和父文件。用普通标量行及可见的简中列。定义 JSON 示例为 `{"Chinese Simplified/简体中文":"轴号说明"}`，空字符串用于清空。使用同一个 GX PID 和完全相同的目标范围。

```powershell
& $gx3 daily label update --workspace $workspace --project $project --pid $gxPid --scope local --owner-kind FB --owner FB_AxisBasic --fb-file FBFILE_AXIS --name AxisNo --definition $definition --local-write-route native-comment --gx-controller $controller --object-id $objectId --expected-project-sha256 $savedSha --expected-table-sha256 $tableSha --clipboard-policy preserve --json
```

build452 的英文单格使用同一条命令，定义文件只含一个字段，例如 `{"English":"Axis number"}`。支持中文 GX 1.128J 的 192 DPI 显示窗口，要求当前 GX 工程处于已保存状态、原先只启用简中显示、GX 默认注释标题已经初始化。CLI 临时启用 English，在局部标签主表核对行名与原值后写入，恢复原显示并回读整表。用项目保存档与复核过的整表导出 SHA 定位操作。命令返回后再显式执行 GX 重新分配、保存及重开核对。标题为空时会返回 `DailyLocalCommentDisplayUnsupported`，保留本次证据。

build453 在同一显示配置下识别下列原生列名。每次请求的定义仍只包含一个字段，取名以实际导出为准。

| 语言 | 定义字段 |
| --- | --- |
| 日语 | `Japanese/日本語` |
| 英语 | `English` |
| 韩语 | `Korean/한국어` |
| 繁中 | `Chinese Traditional/繁體中文` |
| 德语 | `German/Deutsch` |
| 意大利语 | `Italian/Italiano` |

英文清空用 `{"English":""}`。填写原空白格时，要求表中至少一条注释能唯一校准同语言列。若输出 `ClipboardChangedExternally` 且 `partial=true`，先保留当前剪贴板并核对 GX 的显示状态、整表和保存 SHA，再确认后续操作。

PRG 使用 `--owner-kind PRG --execution-target MAIN` 替换 FB 的所属参数，并传入 PRG 对象 ID。命令核对源档和整表指纹，将完整当前表与单格修改后的预期表逐项比对。支持最多 32 个单行字符。目标原为空白或重复内容时，同列需要一项可唯一定位的已有值。保存、重新分配和关档由调用方显式执行。收到部分成功时先回读当前表及保留的候选。

### Global 多语言注释单格写入（build460）

副本关闭时用 `file registered catalog list` 取得 Global 的对象 ID 及保存工程 SHA。打开该副本后核对 PID，并用 `daily label list --scope global --owner Global` 取得本次原生表 SHA。定义 JSON 只包含一个实际列头和单行文本，例如 `{"English":"Allow manual roller"}`。

```powershell
& $gx3 daily label update --workspace $workspace --project $project --pid $gxPid --scope global --owner Global --name bRollerManualEnable --definition $definition --global-write-route native-comment --gx-controller $controller --object-id $objectId --expected-project-sha256 $savedSha --expected-table-sha256 $tableSha --clipboard-policy preserve --json
```

中文 GX Works3 1.128J、192 DPI、已初始化标题且原来仅启用简中的布局已验。命令恢复显示并重开 Global 标签页，返回整表 CSV、XML 原始证据及已证明的视口差异。首次填写整列为空的语言时，要求同表存在可独立核对的简中锚点。保存、GX 转换、关闭和磁盘回读由调用方按已授权流程执行。每次保存后重新读取指纹；遇到部分成功先核对实际结果。

### FB／PRG 空语言列首次填写（build460）

build460 补验 `--local-write-route native-comment` 首次填写整列为空的隐藏语言。适用于已验证的标准标题、仅显示简中、同表有唯一简中校准值的布局。build474 已在普通 ST FB 和扫描 ST PRG 中逐种验证日语、英语、韩语、繁中、德语和意大利语的空整列首次填写，并完成 GX 重新分配、保存重开。命令仍以本次原生导出中的列头、整表 SHA 及准确对象身份为准。

从 build641 起，局部注释表头裁切时，编辑器会在输入前取消当前单元格编辑，并在同一 GX 窗口临时扩大视口、重新定位一次。仍需通过原生列头、原值、保存指纹及剪贴板序号核对。操作结束后恢复窗口尺寸与临时语言显示。状态不明时先回读工程。

build476 对标准简中显示下整列为空的普通 ST FB 或扫描 ST PRG，可直接使用同一单格命令填写第一条。Bridge 对已取证的两种 192 DPI 布局核对当前行、原生空值与「简体中文(显示对象)」标题。使用默认剪贴板保护。文件模式可按同一目录对象和变量用 `file registered comment read/set/clear --language zh-CN`，首设传 `--expected-comment-sha256 absent`。

build478 支持日常 FB／PRG 局部 CSV 在格式「执行」前的单次恢复。CLI 首先确认已取消属于本次操作的准确对话框、工程与标签页一致、原 GX 仍在前台、无其他弹窗且未创建输出。恢复只覆盖相应读取步骤。诊断中的 `formatExecuteRequested`、`saveRequested`、`cancelledExactFormatDialog` 可用于区分请求阶段。发生可疑写入或结果不明时按现场核对流程处理。

build477 在同一标准简中布局下支持不存在唯一旧值的非空注释，例如内容与标签名一致。仍使用同一单格命令，输入前核对准确行、该行旧值及简中真实表头。开发验收以 FB 注释替换和 PRG 注释清除覆盖两种局部表。 GX 编辑器清空后可保留空字符串原生记录，文件模式清除会删除记录。两种模式重开时表内都显示为空。后续文件写入按 `read` 返回的 `textSha256` 提交。

build475 在没有可唯一核对的简中定位值时按当前原生输入框核对目标语言和简中列头。沿用现有命令和 SHA 门禁。已验标准显示下两种 192 DPI 局部表，目标语言整列必须为空。遇到列头缺失、裁切或与实际格位置不符时停在标签输入前。

### 结构体成员注释单格（build467–469）

build714 支持已核对的局部实例结构元素数组单格简中注释。关闭的登记副本可用 `file registered comment read/set/clear --kind STRUCT --language zh-CN`，按实读 `textSha256` 写入。清空文件原生格后，首次填写使用 `absent`。编辑器用下述 `comment-read/comment`，测试成员为三维数组 `ExtraAxisReadings`。清空用 `{"member":"ExtraAxisReadings","language":"zh-CN","text":""}`。编辑器还验证整列清空后的首次填写。build715 在同一已验布局支持 `ja`、`en`、`ko`、`zh-TW`、`de`、`it`。文件命令指定对应 `--language`，编辑器候选的 `language` 使用相同值。已验 192 DPI 标准多注释显示下临时显示并恢复。

build716 补验同一三维结构元素数组的首次简中填写。适用已核对的未实例化定义，以及一个普通 Global 外层数组与四个局部声明共用、分配为全自动或手工 D／M 的已转换布局。文件模式先读当前值和摘要，首次填写的原生空格可能返回 `absent`。编辑器传准确对象 ID、保存 SHA 和完整表 SHA，用 `--clipboard-policy preserve` 保护剪贴板。包含 Global 使用时自动对照写前、写后的原生 Global XML。

build717 沿用同组命令，允许已转换的普通与保持 Global 根共用定义。普通根为全自动两元素，保持根已验两元素全自动、仅 D、仅 M 及混合手工分配，以及三元素全自动。命令核对各根分配，编辑器同时比对原生 Global XML。尚待转换的根触发写前拒绝。在已验 D/M 混合布局，文件用 `clear`，编辑器用候选 `text: ""` 清空。均按原摘要提交。

build718 给结构编辑器原生导出的单次编辑菜单请求最多 15 秒观察时间。窗口、输入或剪贴板上下文变化时退出，回读失败时先核对当前保存指纹和实际操作阶段。

build720 在已绑定结构编辑器的最终 XML 保存框内核对原生 ID 1、窗口归属和「保存」按钮。工程、文件名及剪贴板复核通过后发送一次原生请求，随后观察本次导出的文件与窗口。

build719 在结构注释有 Global 使用方时，以原生 MDI 校验切回目标页。一次实测提交保留写前和写后两次完整结构导出，以及两个阶段的 Global 分配比较。

GX 保存的空注释可留空字符串记录，文件模式转接时先按实读摘要核对。

先以关闭副本的 `file registered catalog list` 取得结构对象 ID 和保存档 SHA。打开同一副本后运行 `daily structure comment-read --name ST_AOI_COMM`，记录 `tableSha256` 及完整 TC6 导出。准备严格三个字段的 JSON，例如 `{"member":"bRun","language":"de","text":"Anforderung Start"}`。清除时传空字符串。

```powershell
& $gx3 daily structure comment --workspace $workspace --project $project --pid $gxPid --name ST_AOI_COMM --definition $definition --gx-controller $controller --object-id $objectId --expected-project-sha256 $savedSha --expected-table-sha256 $tableSha --clipboard-policy preserve --json
```

已验 GX Works3 1.128J 中文 192 DPI，标准标题且原来仅显示简中。CLI 返回写后完整结构核对以及分配是否比较。手工绑定样本已验日语、韩语、繁中、意大利语整列为空时的首次填写，首次填写以整表中可唯一定位的简中注释校准。标准显示下的四层局部结构也已验日语及德语空列填写，简中现有值可直接替换。 · 修改后单独保存、转换和重开回读。若结果部分成功，以原生 TC6 和实际保存指纹核对，禁止盲目重放。

### 共用结构体的原生注释单格（build471）

已核验双 Global 及 Global 与普通局部 PRG 混合使用的扁平结构。沿用 `daily structure comment-read` 和 `daily structure comment` 的保存档及完整结构摘要门禁。使用已标准化的语言显示配置，现有 Global 声明与分配通过原生 XML 完整核对。

### 未实例化与嵌套结构的原生注释（build472）

`daily structure comment-read` 和 `daily structure comment` 使用结构定义名称与保存档身份。已验未实例化扁平定义、局部六层展开、含已验证手工绑定的 Global 三维宿主。与其他隐藏语言布局一样，首次填写整列需原标准显示和可唯一核对的简中注释。含 Global 宿主时原生导出对照完整分配。

### 全自动或带手工地址的 Global 共享结构注释（build473）

使用 `daily structure comment-read` 核对定义及全表摘要，再用 `daily structure comment` 写准确成员。全自动三维数组和包含手工地址的共享双根均比较完整 Global 声明与地址。试验使用原标准标题及简中锚。保存及转换通过原有验收命令。

#### 保留 Global 双字数组的手工 D 地址

文件模式用 `file registered fx5u global array-preflight` 预检，再用 `file registered fx5u global array` 提交同一候选。示例数组项为 `{"operation":"retype-bound","name":"aBridgeGlobalDWords","expectedRowId":36,"expectedType":"ARRAY [0..1,2..3,4..5] OF DWORD","dataType":"ARRAY [0..1,2..3,4..5] OF REAL","expectedAddress":"D960","declarationClass":"VAR_GLOBAL"}`。按本次 `catalog labels` 的工程及登记 SHA、Global ID、目标 RowID、原类型和 D 首地址准备候选。保持数组传 `VAR_GLOBAL_RETAIN`。一至三维，所有原轴完全相同，且两侧均为 DWORD、DINT 或 REAL。预检核对全部 D 字、锁存区域及保存程序中的目标或设备引用。确认后按写后 SHA 回读完整 Global 表，再在 GX 重新分配、保存关闭和重开回读。

编辑器模式用 `daily label update --scope global --owner Global --name aBridgeGlobalDWords --definition <JSON> --clipboard-policy preserve`，JSON 填 `{"数据类型":"ARRAY [0..1,2..3,4..5] OF REAL"}`。按准确工程、PID 和原生 Global 表核对目标。保留原首地址，重开该表完整回读，之后在 GX 重新分配、保存并重开检验。调用方先核对使用该标签或 D 范围的程序。

### 已登记目标被占用

登记副本的文件模式预检与提交在目标工程有 Windows 共享冲突或锁冲突时返回 `FileDirectProjectBusy`、准确目标路径及对应 Win32 错误。预检可在目标保存关闭后按最新 SHA 重新执行。需要核对磁盘上最后保存的版本时，可用支持 `--saved-archive true` 的只读入口，并核对 `readSource=saved_archive`。事务若在替换后返回 `FileDirectPostWriteUnverified`，按事务日志和实际工程指纹查明结果后再决定是否提交。

用 `file project recovery-status --workspace <工作区> --project <登记副本>` 读取事务诊断。`state=unfinished` 时，`observed=old`、`candidate` 或 `unknown` 表示实际读到的内容。`target_in_use` 表示目标占用，`target_unavailable` 表示目标不存在或文件不可读取。`state=invalid` 表示日志无法核验。以上情况均需查清后才能继续写入。


### 编辑器维护已绑定 Global TIME 和有界字符串数组

build633 源码候选支持保留 D 首地址、声明类、元素族、维数和每轴下界。将 `reshape-bound` 候选限制为一个元素的 JSON 数组，字段与文件模式一致。工程保存、关闭并重新打开，传实际 PID、Global 对象 ID、登记 SHA 和保存档 SHA。使用 `daily label bound-array-reshape-preflight` 复核当前及目标 D 范围，通过后运行 `daily label bound-array-reshape`。共用参数如下，文件路径与身份使用本次实际回读值。

```powershell
gx3 daily label bound-array-reshape --workspace "<工作区>" --project "<登记副本>" --pid <实际PID> --gx-controller "<控制器DLL>" --object-id "<Global ID>" --expected-project-sha256 "<工程SHA>" --expected-registration-sha256 "<登记SHA>" --definition "<单项数组候选.json>" --clipboard-policy preserve --json
```

成功回执意味着已修改并完整回读原生表。再执行 GX 重新分配、保存关闭和重开磁盘回读。下一项使用新的保存档 SHA。 · [文件模式候选字段](file-direct.md#已绑定-global-time-或有界字符串数组改界和改容量)


build634 的同一编辑器入口可按保持原元素类型的标准标量数组改界。BOOL 传实际 M 首址，其余标准标量传实际 D 首址。按当前保存档预检，再核对原生整表。实测普通 BOOL 和保持 DINT 保存重开。

### FX5U Global INT／REAL 常量

build662 增加 TIME、STRING[n] 和 WSTRING[n]。TIME 用 `T#`，可带负号，单位按 d、h、m、s、ms 的顺序填写至少一项，换算到有符号 32 位毫秒。字符串容量沿用显式 `[n]`。STRING 使用单引号及可打印 ASCII，WSTRING 使用双引号和 BMP 文本，两者支持不含转义的字面量。三个示例的 `value` 分别是 `"T#1d2h3m4s5ms"`、`"'READY'"` 和 `"\"工件就绪\""`。实际 GX 验收用容量 16，文件模式拒绝错误单位顺序、溢出、容量和引号。 ·

build661 的两种模式也支持 BOOL、WORD、DWORD。BOOL 以大写 `TRUE` 或 `FALSE` 字符串提交。WORD 接受无符号十进制 `0` 至 `65535`，DWORD 接受 `0` 至 `4294967295`。文件模式使用原命令和数组候选，编辑器在「数据类型」和「常数」填写实际类型和值。 ·

build660 沿用同一入口维护十进制 DINT。值为字符串，范围从 `-2147483648` 到 `2147483647`。文件新增示例为 `{"operation":"add","name":"cInspectionCount","dataType":"DINT","value":"70001","commentZhCN":"检查次数"}`。编辑器新增的「数据类型」填写 DINT，「常数」填写十进制值。

build656 候选的文件入口为 `file registered fx5u global constant-preflight` 和 `file registered fx5u global constant`。关闭已登记副本后，从 `file registered catalog labels --kind GLOBAL --name Global` 核对 Global 对象 ID、工程 SHA、登记 SHA，以及改值或删除所用的 `rowId` 和列 5 的旧值。预检和提交使用相同 `--definition-file`、`--object-id`、`--expected-project-sha256`、`--expected-registration-sha256` 和 `--project-closed true`。JSON 为数组，新增示例如下。

```json
[
  {"operation":"add","name":"cInspectionStep","dataType":"INT","value":"17","commentZhCN":"检查步号"},
  {"operation":"add","name":"cInspectionScale","dataType":"REAL","value":"2.5","commentZhCN":"检查系数"}
]
```

改值提供 `operation: "set"`、`name`、`dataType`、整数 `expectedRowId`、原字面量 `expectedValue` 和新字面量 `value`。删除提供相同旧值及身份，用 `operation: "delete"` 并省略 `value` 和注释。写入后按回执的新 SHA 完整读取 Global 表。GX 转换、保存关闭和重开后再读一遍。常量占用为零，原生列 5 为字面量，列 16 为简中注释。

编辑器使用 `daily label add --scope global --owner Global --name <名称> --definition <JSON>`。定义为 `{"类":"VAR_GLOBAL_CONSTANT","数据类型":"REAL","常数":"2.5"}`。现有常量改值用 `daily label update` 并提供 `{"常数":"-4.25"}`。简体中文注释单独用 `daily label update` 提交 `{"Chinese Simplified/简体中文":"检查系数"}`。删除前核对引用，使用 `daily label delete --scope global --owner Global --name <名称>`。沿用准确的独立工程、GX PID 及默认剪贴板保护。命令返回完整标签表，随后用 GX 重新分配、保存重开，再验证原生值。FX5U 运行标签「初始值」沿用 CPU 预检。具体实测范围以同包 `VALIDATION.json` 为准。

### 普通扫描 PRG 的 BOOL 位数组和数值数组改型

目标为已登记 FX5U 普通 ST 扫描 PRG 的自动分配 VAR。把一至三维 BOOL 与 WORD、INT、DWORD、DINT、REAL 互转时，每个目标须保持完整轴界，并由调用方准备相应正文和核对引用。

文件模式用 `file registered fx5u local patch-preflight/patch`。用以下 JSON 提供完整旧、新声明。

```json
[{"operation":"update","name":"aFlags","expectedType":"ARRAY [0..16] OF BOOL","dataType":"ARRAY [0..16] OF WORD"}]
```

预检和提交沿用明确的工作区、已关闭工程、控制器、登记 SHA、当前工程 SHA、`--kind PRG`、准确名称和对象 ID。可附 `--code-file` 一次提交正文。

编辑器先用 `daily label list --scope local --owner-kind PRG --owner <PRG> --execution-target MAIN` 回读整表。以 `--local-write-route native-type` 运行 `daily label patch-preflight/patch`，并提供 PID、`--expected-table-sha256`、`--gx-controller`、`--object-id`、`--expected-project-sha256`。使用默认剪贴板保护。用以下 JSON 指定目标类型。

```json
[{"operation":"update","name":"aFlags","fields":{"数据类型":"ARRAY [0..16] OF WORD"}}]
```

类型写入回读通过后用同一 PRG 入口更新正文，再在 GX 重新分配、保存关闭、重开及磁盘复核。遇到旧值、地址共享或原生字宽无法确认时，保留写前拒绝信息。

### 紧凑 GX 窗口的程序导航

build836 查到唯一可见的原生导航窗格，确认程序列表高度为零时，会临时展开已绑定且在前台的 GX 窗口。读取或写入及回读结束后恢复原窗口边界。可在命令 stderr 查阅 `daily.navigation.viewport-expand` 和 `daily.navigation.viewport-restore`。已有可见列表沿用当前窗口尺寸，`editor validation-step --action navigation-status` 保持只读。GX 保有前台且无阻塞弹窗时运行对应的 `daily label list` 或 `daily st read/write`。

### 三类调度下直接切换秒级超时与中断

build843 文件模式支持已核验的恒定周期 MAIN1、事件 MAIN2、初始 MAIN3 共存布局。先用 catalog 读取事件 ID 和当前工程 SHA，核对登记 SHA。以 3 秒切到 I17 为例，先执行第一行，通过后执行第二行。

```text
gx3 file registered fx5u event switch-preflight --workspace <workspace> --project <gx3> --gx-controller <dll> --execution-target-id <event-id> --expected-project-sha256 <sha> --expected-registration-sha256 <registration-sha> --project-closed true --expected-type elapsed-time --expected-unit s --expected-duration 3 --expected-clear-output-and-timer true --type interrupt --pointer I17 --json
gx3 file registered fx5u event switch --workspace <workspace> --project <gx3> --gx-controller <dll> --execution-target-id <event-id> --expected-project-sha256 <sha> --expected-registration-sha256 <registration-sha> --project-closed true --expected-type elapsed-time --expected-unit s --expected-duration 3 --expected-clear-output-and-timer true --type interrupt --pointer I17 --json
```

以写后最新 SHA 调用 `file registered fx5u event interrupt read`，核对 I17。反向预检和提交使用相同工程、登记和执行目标参数，以实际最新 SHA 替换旧 SHA，并使用以下条件。

```text
--expected-type interrupt --expected-pointer I17 --type elapsed-time --unit s --duration 3 --clear-output-and-timer true
```

反向用 `file registered fx5u event elapsed read --unit s` 核对。完成每次提交后执行 GX 重新分配、保存关闭和重开，按保存档最新 SHA 再回读。build847 编辑器模式使用同样的条件，工程须在已确认的 GX 窗口打开，用 `editor event switch` 并以 `--pid <pid>` 替换 `--project-closed true`。

```text
gx3 editor event switch --workspace <workspace> --project <gx3> --gx-controller <dll> --execution-target-id <event-id> --expected-project-sha256 <sha> --expected-registration-sha256 <registration-sha> --pid <pid> --expected-type elapsed-time --expected-unit s --expected-duration 3 --expected-clear-output-and-timer true --type interrupt --pointer I17 --json
```

编辑器返回 `applied_readback_verified_not_saved` 后，单独执行 GX 重新分配、保存关闭和重开回读。Bridge 在需要时临时展开已核对的前台窗口，并恢复原有边界。复核 `clipboardSequenceUnchanged=true`、`hasUnappliedCpuParameters=false`，以及原有周期和初始登记。

### 恒定周期 MAIN1 和事件 MAIN2 共存时直接切换秒级触发

build848 同时支持秒级超时与中断、秒级超时与 M／SM 位 ON 的直接往返。沿用上节的工程、对象身份、SHA 和命令。用完整旧触发条件预检并提交。三类共存时继续按其独立的已验范围使用。

例如 3 秒切换到 SM401 位 ON，关闭清除。

```text
--expected-type elapsed-time --expected-unit s --expected-duration 3 --expected-clear-output-and-timer true --type bit-on --device SM401 --clear-output-and-timer false
```

反向恢复 3 秒并清除输出及定时器。

```text
--expected-type bit-on --expected-device SM401 --expected-clear-output-and-timer false --type elapsed-time --unit s --duration 3 --clear-output-and-timer true
```

每次 GX 重新分配、保存关闭及重开后，用 `event read` 或 `event elapsed read --unit s` 复核，另回读原恒定周期指针和时长。

### 双事件和三事件各槽位直接切换秒级触发

build849 支持已登记的双事件和三事件布局。先查实际目录，逐个以事件文件 ID 绑定 MAIN1、MAIN2、MAIN3。文件模式使用 `file registered fx5u event switch-preflight` 和 `switch`。编辑器显式指定 PID，使用 `editor event switch`。两端都传完整条件，切换实例后更新工程 SHA。

例如将 23 秒、清除关闭切到 I23。

```text
--expected-type elapsed-time --expected-unit s --expected-duration 23 --expected-clear-output-and-timer false --type interrupt --pointer I23
```

反向使用 `--expected-type interrupt --expected-pointer I23 --type elapsed-time --unit s --duration 23 --clear-output-and-timer false`。位 ON 两端的条件沿用上节。用对应 `event read`、`event interrupt read` 或 `event elapsed read --unit s` 核对。文件回执的 `otherConditions` 返回全部非目标槽位。单独执行 GX 重新分配、保存关闭和重开回读。

### 初始 MAIN3 共存时直接切换事件 MAIN2 秒值与位 ON

先读取登记工程的原生目录和当前条件，核对恒定周期 MAIN1、事件 MAIN2 和初始 MAIN3。目标仅为事件 MAIN2 的实际 ID。build850 的文件模式走 `file registered fx5u event switch-preflight` 和 `switch`，编辑器模式显式指定 PID 走 `editor event switch`。

```text
--expected-type elapsed-time --expected-unit s --expected-duration 3 --expected-clear-output-and-timer true --type bit-on --device M72 --clear-output-and-timer false
--expected-type bit-on --expected-device M72 --expected-clear-output-and-timer false --type elapsed-time --unit s --duration 3 --clear-output-and-timer true
```

GX 保存后更新 SHA，分别用 `event read` 或 `event elapsed read --unit s` 回读。独立执行重新分配、保存关闭和重开回读。

### 保存期间的暂时句柄缺失

build851 的 `editor validation-step --action save` 以已绑定工程路径、PID 和窗口等待稳定存档。若原生工程句柄暂空且同一窗口仍显示该工程，CLI 等它恢复并核对保存 SHA。成功回执中的 `missingProjectHandleObservations` 是本次等待观察到的次数。若返回 `partial=true`，先检查同一工程的当前保存档、目标内容和转换记录，再决定后续步骤。

### 首次链接前撤回执行文件唯一的普通 ST

build852 的 `file registered fx5u prg delete-preflight` 和 `delete` 接受已登记副本的精确程序名、`--object-id`、`--execution-target-id`、工程和登记 SHA 以及 `--project-closed true`。返回 `not_yet_linked`，保留执行文件及其调度，执行顺序为零条。GX 重新分配清理已核验的占位。

Bridge 编辑器可用 `daily st delete --kind PRG --execution-target MAIN1` 或 `standby:MAIN3`，并显式选择精确程序名、工程和 PID。按名称和 ID 回读保留的空执行文件，再核对原调度、转换结果及保存档。

### 已调用 ST FB 的 DINT 和 TIME 双向参数

文件模式使用 `file registered fx5u retype-fb-inout-preflight`，通过后使用相同参数执行 `retype-fb-inout`。核对工程已保存并关闭，提供 `--name`、`--object-id`、`--fb-file-id`、`--member`、`--expected-type`、`--expected-project-sha256`、`--definition-file`、`--callers-file`、`--project-closed true` 和通用登记参数。完整定义 XML 保留其他有序声明。调用清单按直接声明方提供 `name`、`objectId`、`instances`、旧正文 `expectedBodySha256` 和完整 `codeFile`。事务核对保存档的实例和自动分配，并返回备份和事务日志。调用方准备与目标类型匹配的可写实参和完整正文。

编辑器模式先以 `daily label list --scope local --owner-kind FB --owner <FB> --fb-file <FB文件>` 取得整表 SHA，再执行 `daily label patch-preflight`、`daily label patch`，附 `--definition`、`--expected-table-sha256`、`--local-write-route native-type` 和 `--clipboard-policy preserve`。改型候选例如 `[{"operation":"update","name":"ExchangeProbe","fields":{"数据类型":"TIME"}}]`。用 `daily st write --clipboard-policy native` 更新目标及各调用方全文，然后重新分配、保存关闭并回读；提交结果不明先核对实际表和正文。取证中的原生整表写入会重建部分行 ID，定点改型使用 `native-type`。

build854 的同一 `retype-fb-inout-preflight/retype-fb-inout` 入口可处理 `DINT ↔ TIME` 的扫描 PRG 自身局部标量，同时保留同一项目中的局部数组元素和嵌套调用。当前与目标正文都用明确、匹配类型的可写实参。文件预检核对保存档的双字首址、第二字及父实例。编辑器沿用定点类型输入及原生全文写入。

build855 增加普通 `VAR_GLOBAL` 和保持 `VAR_GLOBAL_RETAIN` 自动分配的同型可写标量实参。沿用原入口、完整 IEC 和调用方正文清单。按 `catalog labels` 核对来源声明与类别，并按保存档核对两字完整范围和自动 GV 首址。实测两个直接扫描实例分别使用两类 Global，两个外层 FB 实例使用局部标量。手工软元件作为源实参的场景另有验收边界。

build856 同一 `retype-fb-inout-preflight/retype-fb-inout` 入口支持手工 D 双字的普通和保持 Global 源实参。使用保存档实际源标签和完整调用正文。预检读取原生 CPU 锁存区，核对类别、绑定首址及第二字，普通两字须在区外，保持两字须在区内。类型修改沿用原定点编辑器路线。转换、保存关闭后按实际对象 ID 回读源码和 Global 绑定。

### 已调用 ST FB 的 Global 双字输出

build857 的 `file registered fx5u retype-fb-output-preflight/retype-fb-output` 支持 `DINT ↔ TIME` 对接已就绪的普通和保持 Global 自动或手工 D 双字。沿用准确 FB ID、父文件 ID、工程和登记 SHA、`--member`、`--expected-type`、完整 IEC 及 `--callers-file`。先核对实际 Global 类别和旧类型匹配的原生分配。文件预检检查双字首址和第二字，手工接收量按保存档 CPU 锁存区核对。调用方提供同型可写接收变量与完整 ST。编辑器使用 `daily label patch-preflight/patch --local-write-route native-type` 和 `daily st write --clipboard-policy native`，之后执行 GX 重新分配、保存关闭并按对象 ID 回读。

build858 的 `daily structure order-preflight/order` 支持已转换且无使用方的扁平 FX5U 结构。提供完整 TSV，先核对登记、对象、SHA、实际行序和 Global 原生分配。发生移动时至少需要三行供原生网格定位。八成员相邻交换经过双模式验收，定义 RowID 和 InstanceID 保留。编辑器原位移动后完整回读，随后单独执行 GX 重新分配、保存关闭和重开。文件模式沿用 `file registered fx5u struct order`。

build859 的 `daily structure order-preflight/order` 支持已转换的 FX5U 扁平结构由多个直接实例共用且没有手工地址。实测两个普通 Global 和一个保持 Global，可同时存在一个直接 PRG 局部 VAR。提供完整 TSV，原位保留定义 RowID、InstanceID 和各使用方的实例身份。文件模式沿用 `file registered fx5u struct order`。两种模式都在写后、GX 重新分配、保存重开时完整核对。

build860 的 `daily structure order-preflight/order` 支持已转换且无目标手工分配的 FX5U 局部结构使用链。已验四层 PRG／FB 使用方和六层三维局部宿主数组。提供完整顺序 TSV，核对保存档使用位置，原生移动后回读完整定义和 Global。文件模式沿用 `file registered fx5u struct order`。保存重开核对定义和调用方原 InstanceID、注释和宿主数组边界。

build861 的 `file registered fx5u struct order` 与 `daily structure order-preflight/order` 支持同一 FX5U Global 表内多个直接实例共用结构且已有手工 M／D 地址。按完整顺序 TSV 重排。先核对各根成员身份、实际占用范围和声明的锁存区。已验两个普通 Global 同时手工绑定，BOOL 与 DWORD 各交换一对相邻成员。GX 重新分配及保存重开后按根和成员逐项核对原手工地址。

build861 补充验收同一扁平结构由一个普通 Global 与一个保持 Global 共用且两根均已有手工绑定。普通根沿用非锁存范围，保持根的完整 M／D 占用须落在 CPU 锁存范围内。用当前保存档、完整顺序 TSV、结构对象 ID 及登记指纹运行 `file registered fx5u struct order` 或 `daily structure order-preflight/order`。保存重开按根和成员核对地址、声明类和原 InstanceID。

build862 支持删除已链接普通 ST，保留同一执行文件的未链接 ST。文件模式先用 `file registered fx5u prg delete-preflight`，按实际程序 ID、执行文件 ID、登记和已关闭工程 SHA 验证 `cacheProfile=mixed_linked_target`，再用相同参数提交 `delete`。该路径沿用 GX 保存档的旧编译缓存。立即 GX 重新分配，保存重开后回读剩余程序和真实链接。编辑器用 `daily st delete`，传精确程序名及执行文件选择器。已验扫描 `MAIN` 和事件 `event:MAIN2`。

build863 为 `mixed_linked_target` 补验恒定周期 `periodic:MAIN1`、初始 `initial:MAIN3`、待机 `standby:MAIN1` 和无执行类型 `unspecified:MAIN1`。文件预检继续以准确执行文件 ID、程序 ID、登记与最新工程指纹为准。已链接的初始程序若局部声明表为空、仅有原生列属性，验证通过后可删除；发现孤立声明、引用或分配时在写前拒绝。编辑器使用相应执行选择器和 `--clipboard-policy preserve`。两种模式均执行 GX 重新分配并保存重开确认剩余程序。

build864 可原位更名已转换的扁平结构体成员，支持同一 Global 内两个直接手工绑定实例共用定义。实测一个普通与一个保持根，以及两个普通根中的 DWORD 更名。文件模式用 `file registered fx5u struct patch-member-preflight/patch-member`，按准确结构名、对象 ID、已关闭工程 SHA 和登记 SHA 提供 `--definition-file`。示例 `{"operation":"rename","name":"dwCaptureNoticeBoardId","expectedType":"DWORD","newName":"dwSharedBoardId","expectedBindings":{"stComm":"D324","stBridgeCommentPeer":"D1800"}}`。初值、注释、成员身份与地址不由更名重写。若某根的该成员为自动分配，候选映射对应值用 JSON null。编辑器用 `daily structure rename-member --definition <JSON> --gx-controller <DLL> --clipboard-policy preserve`，候选沿用这些字段并省略 `operation`。两种模式都核对所有根、完整占用、锁存区和保存的源码引用，遇到差异在写前拒绝。提交后应使用 GX 重新分配、保存关闭并重开核对各根地址。

build865 支持同一已转换扁平结构由同一 Global 表内多个直接实例共用时的带绑定改型和删除。文件用 `file registered fx5u struct patch-member-preflight/patch-member`，仍须传最新工程指纹、登记、结构名称和对象 ID。改型候选示例为 `{"operation":"retype","name":"dwCaptureNoticeBoardId","expectedType":"DWORD","dataType":"DINT","expectedBindings":{"stComm":"D324","stBridgeCommentPeer":"D1800"}}`。同宽 DWORD／DINT 改型要求每根都有明确的旧 D 首址，并保留整段双字地址。删除用 `operation:"delete"`，省略 `dataType`，明确列出受影响实例和旧地址，提交后释放目标占用。

编辑器用 `daily structure retype-member/delete-member --definition <JSON> --gx-controller <DLL> --clipboard-policy preserve`，候选去掉 `operation`。在已核验的原生窗口完成操作、逐根回读。GX 自然改型会清掉目标手工记录，编辑器在同一次命令内核对后原生补绑。两种模式先检查已保存 ST／梯形图引用、类别、锁存及原占用。编辑器发生部分结果时保留草稿和回执，先核对实际状态。完成后由 GX 重新分配、保存关闭和重开核对。build865 实测覆盖已证直接扁平布局的同宽改型。

build866 增加双 Global 直接实例中 WORD↔DWORD、INT↔DINT 的保址改型。缩宽保留每个实例首址并释放第二字。扩宽保持首址，两个字都通过占用、锁存和引用检查后才允许提交。实测普通加保持实例覆盖 WORD↔DWORD，两个普通实例覆盖 INT↔DINT。

文件模式先以 `file registered fx5u struct patch-member-preflight` 核对，再用同样参数调用 `file registered fx5u struct patch-member`。示例候选为 `{"operation":"retype","name":"dwCaptureNoticeBoardId","expectedType":"WORD","dataType":"DWORD","expectedBindings":{"stComm":"D324","stBridgeCommentPeer":"D1800"}}`。登记 SHA、项目 SHA 和结构对象 ID 均取自本次目标工程。编辑器使用 `daily structure retype-member --definition <JSON> --gx-controller <DLL> --clipboard-policy preserve`，候选省略 `operation`，并明确目标工程和 PID。命令完成后通过 GX 重新分配、保存关闭并重开核对两根完整占用。扩大后的第二字有绑定、跨锁存边界或仍有源码引用时，先处理明确指出的冲突。

build867 支持同一已转换扁平结构的目标成员一根手工分配、另一根自动分配时改型。候选 `expectedBindings` 必须列全根，手工根写实际 D 首址，自动根显式写 `null`。文件示例 `{"operation":"retype","name":"dwCaptureNoticeBoardId","expectedType":"DWORD","dataType":"DINT","expectedBindings":{"stComm":"D324","stBridgeCommentPeer":null}}`。按原命令核对登记、工程 SHA 和对象 ID。编辑器候选省略 `operation`，使用 `daily structure retype-member --clipboard-policy preserve` 和精确工程、窗口、控制器。

写后先核对手工首址及类型对应的物理范围。自动根的目标分配可在待转换阶段缺失，由 GX 全部转换（重新分配）后生成。保存关闭并重开核对自动根、手工根及其余分配。自动根现存地址与候选分类不一致时在写前拒绝。

build869 支持手工绑定 Global 与直接 PRG 局部 VAR 共用扁平结构时维护指定成员。文件用 `file registered fx5u struct patch-member-preflight/patch-member`，编辑器用 `daily structure rename-member/retype-member/delete-member`。`expectedBindings` 列出所有 Global 根，手工根给原首址，自动 Global 根给 `null`。局部根由保存档识别并核对自动 LV，候选保持 Global 地址接口。改型保留核验通过的手工首址，GX 重新分配自动 GV 和 LV。更名保留原分配和投影，删除释放目标分配。目标成员仍被局部程序使用时，命令写前拒绝并列出程序。保存关闭后从磁盘回读，并按同一已登记工程重开核对。

build870 已验普通手工、保持手工、自动 Global 与直接 PRG 局部 VAR 共用扁平结构的 BOOL 尾部追加和双字相邻换位。文件模式用 `file registered fx5u struct append-local-preflight/append-local`，使用单对象 JSON 的 `name`、`dataType`、`commentZhCn`。编辑器用 `daily structure append` 传入该 JSON，并显式传 `--gx-controller` 和 `--clipboard-policy preserve`。排序分别用 `file registered fx5u struct order` 和 `daily structure order-preflight/order`，都使用完整顺序 TSV，核对工程 SHA、登记 SHA 与结构对象 ID。实际验证为 104 → 105 项或 104 项原位排序，67 条手工地址随原成员及实例保留。完成后另用 GX 重新分配、保存关闭和重开回读。

## 多实例共用结构按名插入并绑定

适用于 GX Works3 1.128J FX5U 已转换的扁平结构，须有多个直接 Global 根、至少一个手工分配及直接 PRG 局部 VAR 使用方。可在已有成员后插入一批 DWORD。成员名使用 1–24 位 ASCII 字母、数字或下划线，并以字母开头。候选按顺序给出 `members`，每项明确列出所有 Global 实例。给首字 D 地址时同时校验第二字。值为 `null` 的实例交由 GX 自动分配。直接 PRG 局部 VAR 沿用自动分配。手工地址必须符合各实例原有普通或保持类别。

```json
{
  "afterMember": "dwCaptureNoticeBoardId",
  "members": [
    {
      "name": "dwBridgeBoundInsert",
      "dataType": "DWORD",
      "commentZhCn": "公用结构插入",
      "bindings": {
        "stComm": "D870",
        "stBridgeCommentPeer": "D1810",
        "stBridgeAutoThird": null
      }
    }
  ]
}
```

文件模式要求已登记关闭副本。先运行预检，再用同一候选和原工程 SHA 提交。成功返回目标结构、所有使用方读回、写后 SHA、备份及事务日志。

```powershell
& $cli file registered fx5u struct insert-shared-preflight --workspace $workspace --project $project --gx-controller $controller --name $structName --object-id $structId --definition-file $candidate --expected-project-sha256 $projectSha --expected-registration-sha256 $registrationSha --project-closed true --json
& $cli file registered fx5u struct insert-shared --workspace $workspace --project $project --gx-controller $controller --name $structName --object-id $structId --definition-file $candidate --expected-project-sha256 $projectSha --expected-registration-sha256 $registrationSha --project-closed true --json
```

编辑器模式在同一已核对 GX 窗口执行。默认保护剪贴板。返回 `shared_insertion_verified_not_saved` 后执行 GX 重新分配、保存关闭和重开回读。

```powershell
& $cli daily structure insert-shared-preflight --workspace $workspace --project $project --pid $gxPid --name $structName --definition $candidate --gx-controller $controller --clipboard-policy preserve --json
& $cli daily structure insert-shared --workspace $workspace --project $project --pid $gxPid --name $structName --definition $candidate --gx-controller $controller --clipboard-policy preserve --json
```

若编辑器报告部分提交，保留窗口和草稿。在相同候选中增填 `resumeOperationId`，使用最初失败结果 `error.details.directory` 的末级目录名。预检应回报已完成的根。校验工程 SHA、候选、原进程和完整定义都一致后，提交只处理剩余绑定。定义尚未形成完整可核对的插入结果时，保留现场并按实际状态处理。文件事务后应从实际写后 SHA 开始回读。

## 多实例共用结构的独立绑定回读

使用登记 SHA 和当前保存档 SHA。从登记目录输出获取准确结构名称和对象 ID。文件回读无需绑定候选，支持已关闭档和显式共享读取保存档。返回普通或保持 Global、直接 PRG 局部 VAR 的逐成员原生行 ID、实例投影 ID、简中注释、手工地址及完整占用。GX 自动分配地址独立输出，待转换时以 `rebuildRequired` 标识。

```powershell
& $cli file registered fx5u struct bindings read-shared --workspace $workspace --project $project --gx-controller $controller --name $structName --object-id $structId --expected-project-sha256 $projectSha --expected-registration-sha256 $registrationSha --project-closed true --json
& $cli file registered fx5u struct bindings read-shared --workspace $workspace --project $project --gx-controller $controller --name $structName --object-id $structId --expected-project-sha256 $projectSha --expected-registration-sha256 $registrationSha --saved-archive true --json
```

在已核对的 GX 窗口中，`daily structure read-shared-bindings` 同时读取当前结构定义、Global 绑定及 PRG 局部结构实例。build875 的 `local[].liveRoots` 返回原生 XML 实际导出的 LV 地址，`liveAllocationsReadSource=live_editor`。成员地址尚未导出时返回 `not_exported`；执行 GX 重新分配后可在保存之前再次读取。`local[].savedRoots` 及 `allocationsReadSource=saved_archive` 仍提供保存档的原生行号和投影 ID。新草稿成员的实例 ID 以保存后的文件回读为准。两条读取命令均不提交、不保存，编辑器回读保持剪贴板序号。

```powershell
& $cli daily structure read-shared-bindings --workspace $workspace --project $project --pid $gxPid --gx-controller $controller --name $structName --object-id $structId --expected-project-sha256 $projectSha --expected-registration-sha256 $registrationSha --clipboard-policy preserve --json
```


## 共用结构的跨实例批量绑定

目标是已转换登记副本中由两个或多个直接 Global 实例共用的平面结构。普通、保持和自动分配实例按各自声明类核对。每条记录用 `instance` 和 `member` 指向唯一成员，`expectedAddress` 为现有手工首址，`address` 为目标手工首址。值为 `null` 时表示无手工地址。新旧地址均用标准 M/D 字符串，双字按两个 D 字核对。局部 VAR 不参与手工维护。

下面的示例交换两个普通实例的 DWORD 首址。确认实际工程的旧值和锁存范围后再使用。

```json
[
  {"instance":"stComm","member":"dwCaptureNoticeBoardId","expectedAddress":"D324","address":"D980"},
  {"instance":"stBridgeCommentPeer","member":"dwCaptureNoticeBoardId","expectedAddress":"D980","address":"D324"}
]
```

文件模式在工程关闭时预检并一次提交，返回写后 SHA、备份和事务记录。

```powershell
& $cli file registered fx5u struct bindings batch-shared-preflight --workspace $workspace --project $project --gx-controller $controller --name $structName --object-id $structId --expected-project-sha256 $projectSha --expected-registration-sha256 $registrationSha --project-closed true --definition-file $candidate --json
& $cli file registered fx5u struct bindings batch-shared --workspace $workspace --project $project --gx-controller $controller --name $structName --object-id $structId --expected-project-sha256 $projectSha --expected-registration-sha256 $registrationSha --project-closed true --definition-file $candidate --json
```

编辑器模式从已保存的独立副本和准确 GX PID 起步，保持剪贴板。跨根交换先释放所需地址，再按根完成填写。命令成功后结果仍在打开工程中，可用 `daily structure read-shared-bindings` 检查，再执行 GX 重新分配、保存关闭及磁盘回读。发生部分提交时保留草稿和日志，先核对当前状态。 GX 重新分配会重算受影响实例的自动 GV，转换后应把自动地址和手工地址分别读回核对。

```powershell
& $cli daily structure patch-shared-bindings-preflight --workspace $workspace --project $project --pid $gxPid --gx-controller $controller --name $structName --object-id $structId --expected-project-sha256 $projectSha --expected-registration-sha256 $registrationSha --clipboard-policy preserve --definition $candidate --json
& $cli daily structure patch-shared-bindings --workspace $workspace --project $project --pid $gxPid --gx-controller $controller --name $structName --object-id $structId --expected-project-sha256 $projectSha --expected-registration-sha256 $registrationSha --clipboard-policy preserve --definition $candidate --json
```



### 单手工组的三轴内层原位重排

已转换的 FX5U 三轴结构体数组，普通 Global 已有仅 D 或仅 M 一组手工分配时，可用完整顺序 TSV 把现有 BOOL 与字类成员跨组换位。保留字类成员之间、位成员之间的原相对顺序。TSV 仍使用「当前GX行」「目标结构体行」「标签名」「数据类型」，以当前保存档的准确结构对象 ID、工程 SHA 和登记 SHA 调用。

文件用 `file registered fx5u struct order --order-file <TSV>`。编辑器用 `daily structure order-preflight/order --order-file <TSV>` 并核对准确 PID，默认保护剪贴板。移动后单独执行 GX 重新分配、保存关闭和重开回读。用 `file registered fx5u global array-device-read` 分别核对手工和自动成员路径。双组手工布局的内层 BOOL 保址追加继续在写前检查组内步距。



### 已重排三轴内层的成组地址维护

对已转换的普通四行三轴宿主，内层结构按字组和位组各自保持相对顺序重排后，仍可使用既有 `daily label array-devices-preflight/array-devices-apply`。一次提交一个组，显式填写原组首地址及偏置。解绑后 GX 重新分配，再以新工程 SHA 从空地址和偏置 0 恢复绑定。文件模式同候选。详见[结构数组成组地址](fx5u-stcomm-bindings.md#已重排三轴内层的成组地址维护)。


### 已重排保持型嵌套设备组维护

已转换的两元素保持型三维内层数组从 `daily label array-devices-preflight/array-devices-apply` 提交 D 或 M 一组。候选用 `expectedClass: VAR_GLOBAL_RETAIN` 及该组原首址和偏置。先核对当前原生行、另一组及共用定义的普通实例。操作前后保护剪贴板，写后从原生 XML 回读。重新分配、保存关闭及重开后用文件模式核对。 [候选格式](fx5u-stcomm-bindings.md#已重排保持型嵌套设备组维护)


命名三维内层 DINT 尾成员的两种更名入口、实测布局和候选格式见[保址更名](registered.md#命名三维内层-dint-尾成员保址更名)。

### 按真实类型名称重排嵌套结构

已转换的同形异名三维内层结构，使用 `daily structure order-preflight/order`，提供目录中准确的结构名称、对象 ID、登记 SHA、工程 SHA、目标 GX PID 和完整顺序 TSV。按原生关系识别当前 Global 根及同类型的普通自动根。D 字类、M 位类各自保持原相对顺序。原生提交后回读结构和 Global，单独执行完整重新分配、保存关闭与重开核对。 [文件与编辑器指令](registered.md#按真实类型名称重排嵌套结构)
