# 单ST FB、声明和类型引用

本页主要说明编辑器模式。文件模式的普通 BOOL／INT JSON 定义见 [file-direct.md](file-direct.md)；同谱系的 GX 原生混合 ST FB 可用本页的[文件模式供体导入](#文件模式供体导入)。

此参考说明候选包的实际接口和输入边界，不预填原生通过结果。先核对同包`VALIDATION.json`、当前CPU及本次对象；旧r1没有这些新增入口，不能将新Skill配旧CLI使用。

## 选择对象与操作

关闭的已登记副本可用 `file registered catalog fb --name <FB名> --object-id <目录ID>` 在一次读取中获取其父文件、完整 ST、原生声明和关联。该命令沿用登记和关闭检查，保留 EN／ENO 等原生行。build217 的 `executionProfile` 给出父文件 ID、FB 自身与父文件的原生宏标志。标志 1 为宏型，0 为子程序型，旧归档缺字段时保留空值。

build513 可在上述命令中同时传 `--out <新 XML 路径>`、`--expected-project-sha256` 和 `--expected-registration-sha256`。输出应放在工作区的 `experiments/daily-cli` 下。默认沿用源父文件名，`--target-fb-file <名称>` 可选目标已有文件，`--new-fb-file <名称>` 则在候选中声明新宏文件。输出包含已支持的完整定义和简中注释，回执的 `iecExport.dependencies` 列出目标须满足的直接依赖。若有当前创建不能保留的其他注释或原生字段，先返回具体拒绝。按实际目标工程重新核对 SHA 和目录，使用 `file registered fx5u fb create-preflight/create --definition-file <XML>` 导入。

build514 在文件模式的导出、新建、供体导入及完整替换中保留 IEC 注释编号 6–12，对应日语、英语、简中、韩语、繁中、德语、意大利语。每条设值最多 32 个 UTF-16 单元，使用单行纯文本。完整替换时，仅处理候选中明确给出的语言，空 `CommentText` 清除对应语言，空 `VariableComments` 容器沿用清除简中的原有规则。

build543 的编辑器入口 `daily fb create --name <FB名> --fb-file <已有宏文件> --definition <原 IEC XML>` 接收此类文件模式导出的七语言候选。指定准确工程、工作区、PID 和控制器，使用默认剪贴板保护。目标父文件及声明依赖须已存在。Bridge 为交给 GX 的临时 XML 补齐缺失的工程头，并把变量注释放到类型之前，保留原输入和两份指纹。提交后核对完整回执，按 GX 重新分配、保存关闭、重开及 `file registered catalog fb` 顺序验收。

build566 在默认保护下优先用原生 ST 界面完成建块后的正文回读。既有父文件创建需指定 `--gx-controller`。IEC 已含新父文件登记时省略该参数。两种样本均完成完整回读、GX 重新分配、保存重开和文件模式对照，创建期间两次剪贴板序号均保持。

build515 可把 `file registered catalog fb --out` 的完整 stdout JSON 保存为回执。在 `file registered fx5u fb create-preflight` 和 `file registered fx5u fb create` 同传 `--definition-file <原 XML>` 与 `--dependency-receipt <导出.stdout.json>`，并以目标工程的最新 SHA、登记 SHA 及 FB 文件 ID 提交。CLI 核对实际 XML SHA 和接收工程中的直接、间接声明依赖。发现同名定义不一致或缺失时检查错误详情，结果不明先回读目标。回执缺少 `iecExport.dependencyContract` 时查看 `dependencyContractUnavailable`，确认依赖后再决定是否使用无回执的已有入口。build515 已验普通结构、普通 ST FB 及 FX5U 内置定时器依赖，匹配样本经 GX 重新分配、保存重开回读。

build544 在已登记副本的已有宏文件创建 FB 时，可把同一回执传给编辑器入口。先保存并重开目标工程，并从保存档获取最新工程 SHA 和登记 SHA。示例的控制器应与本机已核验 GX 安装一致。

```powershell
& $cli daily fb create --workspace $workspace --project $target --pid $gxPid --clipboard-policy preserve `
    --name $fbName --fb-file $fbFile --gx-controller $controller --definition $iec `
    --dependency-receipt $receipt --expected-project-sha256 $projectSha --expected-registration-sha256 $registrationSha --json
```

`dependencyReview` 返回保存档范围、父文件 ID、两个工程指纹及实际依赖清单。结果中的 `targetReadbackVerified` 记录原生导入后的完整定义回读。另做 GX 重新分配、保存重开和磁盘回读。

## 文件模式删除已导入 FB

在保存关闭的已登记 FX5U 副本，运行 `file registered fx5u fb delete-preflight` 和 `file registered fx5u fb delete`。两步提供相同 `--name`、`--object-id`、`--fb-file-id`、`--expected-project-sha256`、`--expected-registration-sha256`、`--project-closed true` 及 `--gx-controller`。对象和父文件 ID 可从 `file registered catalog list` 获取。预检报告正文散列、实例记录、归档及已核对引用。已有其他调用或受保护依赖路径时在写前停止。提交保留父文件及共享结构或内部 FB 定义，返回备份和事务日志。用 GX 重新分配、保存关闭及重开后再次读取目录，核对目标缺席和其他对象身份。

两条命令都可加 `--remove-empty-fb-file true`，将唯一普通 ST FB、其附加宏父文件和两处参数登记同次删除。预检返回 `removedFile` 名称和 ID。build517 核对目标的原生编号、POU 链接、正文和所属编译归档，已验未转换、已链接但未被调用以及已转换的适用布局。对已删除父文件用 `removedMacroState` 区分 `uncompiled`、`linked` 和 `converted`，完全转换的删除也保留 `removedCompiledMacro=true`。仍有调用者、同文件其他定义、固定基线文件或未知缓存布局时写前拒绝。删除中间登记后，先用 GX 全部转换（重新分配）、保存关闭，再使用后续宏的最新编号或做下一次编号相关变更。

build556 的宏登记事务覆盖已验证的恒定周期 MAIN1、初始 MAIN2、待机 MAIN3 共存布局。文件模式预检和提交用 `fb create-preflight/create --new-fb-file` 从单 FB IEC 新建宏，也可按实际 FB ID 和父文件 ID 用 `fb delete-preflight/delete --remove-empty-fb-file true` 同次删除该已转换且无引用的 FB 与父文件。编辑器模式用 `daily fb create` 与 `daily fb-file delete-preflight/delete`，后者同时传 `--only-fb-name` 和 `--only-fb-id`。分开记录即时回读、GX 重新分配及保存重开。

build557 可预检曾转换的唯一普通 ST FB。GX 保存档可以只保留目标 StepInfo、MIL 和父文件缓存。预检继续核对正文块、编译记录和父文件链接。聚合目录若存在仍须完整匹配。回执 `removedMacroState=converted` 表示原生编译状态，`removedPouAggregation` 表示该目录实际随删除清理。仍存在声明实例或 ST 调用时先处理引用，再按最新 SHA 重新预检。

build518 对已空的附加宏文件，覆盖从未转换及 GX 删除唯一 FB 后保留链接或完整转换缓存的布局，使用 `file registered fx5u fb-file delete-preflight` 和 `file registered fx5u fb-file delete`。两次都用目录中父文件的 `--name` 和 `--fb-file-id`，以及关闭状态、工程和登记 SHA、控制器路径与工作区。预检回传待移除身份、参数及归档项，提交回传写后 SHA、备份和事务日志。非空文件会列出子项并拒绝。对残留缓存按已脱离的 POU 和原生块标识核对，出现共享 POU、未识别布局或多个匹配时拒绝写入。提交需在 GX 执行全部转换（重新分配）后再使用更新的宏编号。

build561 的已转换空宏若无独立聚合目录，在预检、提交同时传 `--orphan-witness-project <GX 删除唯一 FB 前的关闭快照>` 和 `--expected-orphan-witness-sha256 <SHA-256>`。快照须在工具工作区内，可用刚执行的 `daily fb delete` 回执目录中的 `saved-project.gx3`。CLI 比对原对象和父文件、两份工程的链接缓存及唯一 MIL。预检回执中的 `orphanMembers` 是本次核实归属并计划清理的文件。

build519 的编辑器入口为 `daily fb-file delete-preflight` 和 `daily fb-file delete`。打开已登记、已保存的测试副本，传 `--pid`、`--workspace`、`--project`、`--gx-controller`、`--name`、`--fb-file-id`、`--expected-project-sha256`、`--expected-registration-sha256`，剪贴板策略保留默认 `preserve`。CLI 核对保存档和 FB/FUN 的空节点，按原生确认框单次提交，回执先记录未保存的 GX 回读。之后另做重新分配、保存关闭及重开回读。GX 可能保留没有正文关联的编译缓存。build520 可在预检和提交同时加 `--only-fb-name <ST FB 名>` 与 `--only-fb-id <原生 ID>`，一次提交删除附加宏文件及其唯一无引用 ST FB。两个参数必须成对；检查保存档的声明实例、源码引用、精确父子身份和活动 GX 展开树。写回由 GX 原生「删除数据」完成。未传该参数对时，目标仍须为空。

编辑器继续用 `daily fb delete --name <FB名> --fb-file <父文件>`。build124 在一次确认后对过期的导航快照重新读取。部分状态先核对实际结果，避免重复提交。

## 文件模式供体导入

build63 的 `file registered fx5u import-fb-preflight` 和 `import-fb` 支持 GX 1.128J FX5U 同基线供体。供体选定对象必须是其既有宏 FB 文件末尾的普通、尚未转换的 ST FB，保存关闭后冻结。目标副本也必须保存关闭并登记。支持保留完整 ST、IN_OUT、内部 FB、数组和简中注释；依赖须已存在且身份和记录一致。build76 补验私有 REAL 常量和一维 INT 输入数组。build103 已验同谱系分支导入，允许目标工程存在独立变更。FB 和原生依赖的身份必须匹配。build107 可识别同谱系中独立创建且成员记录一致的同名扁平结构，预检与提交返回 `reboundStructures`，携带实际供体、目标结构标签 ID。允许原生未转换供体尚无 StepInfo，`donorHasStepInfo` 报告实际形态。build105 的 `--fb-file-id` 可选同谱系目标中另一个已经编号的既有宏 FB 文件。预检检查 `sourceFile`、`target.parentName` 和 `destinationId`。同名和依赖差异在提交前拒绝。build104 针对无绑定、无外部引用的供体，按目标编号区间整体平移重叠的 FB 实例树。检查预检和提交的 `instances.rows`、`instances.collisions` 和 `instances.idOffset`。目标已引用的新编号区间在提交前拒绝。迁移编译产物以及不同谱系的供体须另行处理。

当目标缺少供体父文件时，build219 支持在预检及提交同时传 `--create-source-fb-file true`，此时 `--fb-file-id` 填供体目录中的父文件 ID。供体必须与目标同谱系，所选宏型父文件和 FB 须处于已核验的未转换状态。以目标参数为基线重建 CPU 和 GX 文件登记，逐字节核对供体设置后才提交。预检确认 `createdSourceFile=true`、父文件身份、声明和写前 SHA。已验可与两个缺失结构一并导入。build220 同时传 `--include-missing-fbs true` 可将内层 FB 的缺失宏型父文件随外层一起创建。`--fb-file-id` 仍取外层供体父文件 ID。build221 支持在同一个缺失宏型父文件下导入多个选定的未转换普通 ST FB，按供体顺序追加，仅带入所选对象及其依赖。预检以 `newFbFiles` 返回新增父文件及供体原生顺序，核对后再提交。

build558 复用目标宏登记和调度校验。实测恒定周期 MAIN1、初始 MAIN2、待机 MAIN3 和既有宏共存时，可从同谱系未转换供体用 `--create-source-fb-file true` 一笔导入 ST FB 和缺失宏文件。目标和供体节拍不一致时，预检与提交均在写前拒绝。编辑器路径从保存供体导出 IEC 时明确 `--new-fb-file <名称>`，再以 `daily fb create --name <FB名> --fb-file <名称> --definition <IEC>` 原生创建。

build108 的预检和提交可同时传入 `--include-missing-structures true`。同一谱系内，供体依赖的未转换普通扁平结构缺失时，可随 FB 一次导入。build112 可随同导入引用其他普通用户结构的嵌套定义，按供体结构目录顺序写入。已取证的叶成员类型是 BOOL、INT、DINT、REAL。预检核对嵌套成员名称、原生类型 ID 和实例父链。build113 可匹配目标曾独立创建的同名父子结构。预检返回两个原生映射，核对 `reboundStructures`，也可确认 `importedStructures` 为空。build114 已验一维标量数组作为结构成员随同导入，保留元素类型和上下界。对应结构可在编辑器以 `daily structure create` 导入单结构 IEC XML，并核对原生 TC6 回读。build115 已验以用户结构为元素的一维数组，预检核对数组上下界和元素的原生类型 ID。目标可同时缺少元素结构和外层结构。build116 已验二维结构元素数组。预检保留原生维编号和各维边界，跳号在写入前拒绝。build218 补验三维结构元素数组与含三维局部数组的 FB 组合导入。四维及以上和手工绑定仍需另外验证。预检检查 `importedStructures` 的名称、对象 ID 和标签 ID。写后以 `catalog labels --kind STRUCT --name <名称> --object-id <对象ID>` 回读，保存关闭后复读。省略此开关时仍要求依赖已存在。

build109 另可传入 `--include-missing-fbs true`，以同一事务纳入一个缺失的直接内部 ST FB。build110 将该选项扩展到多个内部 ST FB 和多层依赖。build111 的缺失 FB 可由不同的供体宏 FB 文件提供，默认要求目标有对应的原文件 ID。build220 可显式创建缺失的父文件。可跳过供体中间或后续的无关定义。预检按文件分组并保持各文件原生顺序，`importedFbs` 每项包含目标父文件、身份、全文与声明。外层 FB 仍以 `--fb-file-id` 指定目标文件。只有一个内层 FB 时仍同时返回 `importedFb`。若内部 FB 同时依赖缺失的扁平结构，把两个选项都加到同一组参数。提交后分别以 `catalog fb` 读取外层和所有内层 FB，并按 `importedStructures` 回读结构。

从目标 `file registered status` 取得最新工程及登记 SHA，`file registered catalog list` 的 `fbFiles` 提供父文件 ID。在制作供体时，从原生新增对象后的已登记测试工程目录取得新增 FB 的对象 ID，同时保留保存档的 SHA。下例变量须由本次读取填入：

```powershell
$import = @(
  '--workspace', $workspace, '--project', $target, '--gx-controller', $controller,
  '--project-closed', 'true', '--expected-project-sha256', $projectSha,
  '--expected-registration-sha256', $registrationSha,
  '--source-project', $donor, '--expected-source-sha256', $donorSha,
  '--name', $fbName, '--object-id', $donorFbId, '--fb-file-id', $targetFbFileId, '--json'
)
& $gx3 file registered fx5u import-fb-preflight @import
# 核对预检的父文件、正文、声明、数组和依赖。预检通过且指纹仍有效时：
& $gx3 file registered fx5u import-fb @import
& $gx3 file registered catalog fb --workspace $workspace --project $target --gx-controller $controller --name $fbName --object-id $donorFbId --expected-registration-sha256 $registrationSha --json
```

保留返回的备份、事务日志和新 SHA。GX 全部转换（重新分配）、保存关闭后，再用同一 `catalog fb` 读取。发生未知结果时先复核实际工程和日志。仅需编辑器操作时，沿用以下原生 XML 流程。

### 一次提交供体及 IEC 正文注释

build501 可在上述预检和提交同时加 `--definition-file $iecCandidate`。单 FB IEC 必须同名，`FbPouFile` 须指向目标已存在的 FB 文件。声明类别、各类别内的有序成员、类型、各维数组上下界及初值须与原生供体一致。CLI 将候选完整正文和明确给出的简中列 8 写入本次导入对象，在 GX 原生保存档中落入列 16。空注释清除该值，省略注释沿用供体。仍需传原生未转换供体；`--create-source-fb-file true` 与此选项不能合用。

```powershell
& $gx3 file registered fx5u import-fb-preflight @import --definition-file $iecCandidate
# 核对 candidateSha256、target、declaration、body、commentChanges 和依赖后再提交。
& $gx3 file registered fx5u import-fb @import --definition-file $iecCandidate
```

先用 `catalog fb` 完整回读，再按 GX 重新分配、保存关闭流程验收，记录各阶段的实际结果。

## 文件模式直接用 IEC 新建

build665 在同一 IEC 定义中支持私有 BOOL、WORD、DWORD、INT、DINT、REAL、TIME、STRING[n] 和 WSTRING[n] 常量。候选的 `Vars constant="true"` 组用 `InitialValue/SimpleValue` 的 value 属性携带字面量。时间可用 `T#250ms`，STRING 用单引号，WSTRING 用双引号并按 XML 属性转义。 同一文件可携带结构 IN_OUT、内部 FB 实例、有界数组和简中注释。文件创建按工程、父文件和依赖预检，编辑器使用同一 IEC。用保存档的 catalog fb --out 导出原值、容量和依赖回执，可将输出原样用于下一次创建预检。实测容量为 16。

build502 的 `file registered fx5u fb create-preflight/create` 可在 GX 1.128J 的已登记 FX5U 副本中，从单个 IEC XML 在已有宏型 FB 文件末尾新建普通 ST FB。只提供 IEC 定义。父文件、结构和内部 FB 依赖须已在目标中。候选应包含完整 ST 和有序声明。已验证的混合示例包含 BOOL 输入和输出、用户结构 IN_OUT、内部 FB 实例、一维 INT 输入与局部数组、DINT 变量、REAL 常量和简中注释。

build503 支持 INT 输入、双向和局部数组的一至三维，以及 INT 输出数组的一至二维。既有普通结构可作为一维输入或输出数组的元素，或一至二维双向数组的元素。数组每个轴的界限为 0 到 32767，每个声明最多 1024 个元素。使用明确的 `ARRAY[1..2,0..1,2..3] OF INT` 或 `ARRAY[1..2,2..3] OF <结构名>`。按 `declaration.arrays` 的原生轴号及每轴起点和长度、`relations` 的结构标签 ID、列 16 的简中注释及完整 ST 回读。

build512 的同一文件模式入口还支持一至三维 DINT 输入、双向和局部数组，以及一至二维 DINT／REAL 输出、一至三维 BOOL／DWORD 输出和一维 WORD 输出。它们可以与已有声明在同一次 IEC 创建中使用。用 `file registered catalog fb` 回读完整正文和局部声明，确认数组类型、轴顺序及列 16 后，另行执行 GX 重新分配和保存重开。

```powershell
$create = @(
  '--workspace', $workspace, '--project', $target, '--gx-controller', $controller,
  '--expected-project-sha256', $projectSha, '--expected-registration-sha256', $registrationSha,
  '--project-closed', 'true', '--name', $fbName, '--fb-file-id', $targetFbFileId, '--definition-file', $iecCandidate,
  '--json'
)
& $gx3 file registered fx5u fb create-preflight @create
& $gx3 file registered fx5u fb create @create
& $gx3 file registered catalog fb --workspace $workspace --project $target --gx-controller $controller --name $fbName --object-id $newFbId --expected-registration-sha256 $registrationSha --json
```

预检后核对父文件、完整候选和依赖。提交返回本次新对象 ID、工程 SHA、备份和事务日志。以该 ID 完整回读，再执行 GX 重新分配、保存关闭及重开回读。同名对象、缺依赖及超出已验证布局的输入会在写入前拒绝。

### 同次新建宏型父文件

build504 可在已核对的 FX5U 参数布局上，随首个 ST FB 一次创建普通宏型父文件。候选的 `FbFiles/FbFile` 必须只有一个条目，`functionBlockType="macro"`，且其名称与 `FbPouFile` 和 `--new-fb-file` 一致。完整 IEC 仍只包含一个 ST FB，结构和内部 FB 类型须已在目标工程中。

```powershell
$createNew = @(
  '--workspace', $workspace, '--project', $target, '--gx-controller', $controller,
  '--expected-project-sha256', $projectSha, '--expected-registration-sha256', $registrationSha,
  '--project-closed', 'true', '--name', $fbName, '--new-fb-file', $newFileName,
  '--definition-file', $iecCandidate, '--json'
)
& $gx3 file registered fx5u fb create-preflight @createNew
& $gx3 file registered fx5u fb create @createNew
```

核对 `createdFile` 的名称和 ID、`target`、完整正文、声明和 `changedMembers`。用实际 FB ID 执行 `catalog fb`，并用 `catalog list` 核对新增父文件位于原文件之后。新建父文件时参数只更改对应文件登记，同名、子程序型或未知参数布局会在写前拒绝。GX 重新分配及保存重开单独记证。

build505 将新建父文件扩展到已验证的单事件 `MAIN1` 参数布局。build506 支持已验证的双事件和三事件布局。用原事件 ID、提交后的工程 SHA 及登记 SHA 执行对应的 `file registered fx5u event read`、`event elapsed read` 或 `event interrupt read`，核对全部原条件。通过已验证的事件入口调整条件时保留宏文件登记。在已有普通宏文件登记时，也可按原前置条件通过 `prg add --new-event-file` 依次新增事件文件。

build507 将共存扩展到已验证的单一附加 `MAIN1` 初始、待机、扫描或恒定周期布局。恒定周期用原执行文件 ID、提交后的工程 SHA 及登记 SHA 执行 `file registered fx5u periodic read` 确认指针和时长。用其 `assign-preflight/assign` 或 `preflight/set` 调整时保留已有宏登记。已有宏文件时，沿各类调度原条件使用 `prg add --new-initial-file/--new-standby-file/--new-periodic-file`，或 `draft register-preflight/register --new-scan-file MAIN1`。

## 文件模式维护已被调用的 FB

build66 的 `file registered fx5u local patch-preflight` 和 `local patch` 可通过 `--callers-file` 指明直接声明实例的 ST PRG。清单内每个程序用目录中的准确名称和对象 ID，`instances` 列出该程序中相应 FB 的全部实例名。先用 `catalog labels` 核对声明及类型关联，并读取调用方正文。

```json
[
  {"name":"PRG_MatrixMixed","objectId":"f8f7c9927e3efb37","instances":["fbCase1","fbCase2"]}
]
```

向[局部表更新示例](commands.md#标签)同时传入 `--kind FB`、目标 FB 名及 ID、`--callers-file`，需要同步正文时再传 `--code-file`。声明候选示例为 `[{"operation":"update","name":"SeqValue","expectedType":"DINT","dataType":"REAL","commentZhCn":"计数升级为实数"}]`。采用新一轮读取的工程 SHA 以及实际旧类型执行退回。预检核对原生直接关系和实例层级；提交会保留实例身份并清除已识别的目标自动分配，由 GX 重新分配。提交后完整回读 FB 和调用方，再转换、保存重开并回读。

当前合同限普通内部 INT／DINT／REAL 标量。接口、重命名、增删、数组、间接调用及手工分配须使用各自已验证的路径。CLI 核对声明关系，调用方 ST 的语义兼容性由调用者判断并用 GX 验证。

## 编辑器模式 FB 工作流

新建 FB 的原生确认框显示类别“FB, FB文件, 函数, FUN文件”；这不是具体对象身份。CLI 同时核对单 FB 候选、所属文件及不存在同名对象的前置条件，并将默认“替换”纠正为“添加”后完整核对。不要手工改变模式或代点确认。若返回 partial，先只读现有 FB 和所属文件，再决定后续操作。

- 新建真实ST FB：`daily fb create --name <FB名> --definition <完整IEC.xml>`，可用`--fb-file <实际新FB文件名>`断言绑定。输入只包含一个明确FB及其自身新文件登记，不包含其他FB、PRG、结构定义或项目实例；先确认依赖类型，AI决定创建顺序。build75 已验一维 INT 输入数组（例如 `ARRAY[1..3] OF INT`）与私有 REAL 常量。常量放入 `Vars constant="true" retain="false" accessSpecifier="private"` 组，使用 `InitialValue/SimpleValue` 给出明确字面值。GX 将该字段作为常量值处理；普通标签运行初值仍按 CPU 原生限制核对。
- 向既有普通宏 FB 文件添加（build76，FX5U）：IEC 保留对象的 `FbPouFile` 绑定，省略项目中的 `FbFiles` 新建登记。执行 `daily fb create --name <FB名> --fb-file <既有文件名> --gx-controller <控制器DLL> --definition <完整IEC.xml>`。Bridge 核对保存目录和当前 FB/FUN 导航，提交后核对所属文件、完整正文和声明。build106 可自动滚动视口外的 FB/FUN，使用绑定的原生标签工具栏完整回读。制作文件模式供体时，在转换前保存关闭，再读取最新供体 SHA 和 FB／父文件 ID。
- 完整读取：`daily fb read --name <FB名> [--fb-file <实际文件>]`。当前适配可用目标原生声明导出，加独立 ST 全文组合定义。检查结果的 `bodySource`、`files` 和 `declarations[].nativeComments`。注释按原生编号返回；语言以对应原生语言表为准。数组以 `nativeArray` 返回上下界和元素类型。build117 已验二维 INT 输入和私有数组，build218 补验三维输入和私有数组与依赖结构组合导入。第二维及后续维列于 `additionalDimensions`。相同布局替换预检比较每一维，已有私有二维 INT 数组第二维改界可用布局迁移入口，见下方适用条件。
- 正文修改：`daily st read|write --name <FB名> --kind FB`，write另传UTF-8完整`--code-file`；不自动修改声明或其他引用。
- 声明读/增/改/删：`daily label list|add|update|delete --scope local --owner <FB名> --owner-kind FB`，add/update传基于实际表头的字符串值JSON。先list核对完整实际字段，修改后完整CSV回读；未指定行/列保持。接口参数使用GX实际分类值，不把源厂商IN/OUT/INOUT直接当中文表头。

`--fb-file`只适用于`fb`定义命令，`--owner-kind`只适用于标签命令。

build86 支持编辑器在现有普通 FX5U ST FB 上进行完整 IEC61131-10 XML 替换。以 `daily fb update-preflight` 先核对保存档与实时正文、全部声明、准确父文件、公开接口和已保存的直接 ST PRG 实例。确认后用 `daily fb update`，选取 GX 的「替换」模式。候选包含这个 FB 的完整正文和声明，并用原生 `FbPouFile` 元数据指向既有父文件。

```powershell
gx3 daily fb update-preflight --workspace $workspace --project $project --pid $gxPid --name DiskMixXml --fb-file MatrixBaseFile --gx-controller $controller --definition $candidate --clipboard-policy preserve --json
gx3 daily fb update --workspace $workspace --project $project --pid $gxPid --name DiskMixXml --fb-file MatrixBaseFile --gx-controller $controller --definition $candidate --clipboard-policy preserve --json
```

兼容替换可更新全文与注释。build480 在同一扫描 ST PRG 的两个直接调用实例中，也支持一个私有 INT 数组的末轴升降维，实测二维↔三维。公共轴形状、公开接口、其余声明及原生注释须保持。要求已保存工程，自动 LV 无手工分配或别名冲突。预检的 `review.privateArrayRankChange` 给出成员、旧秩及变化轴。原调用根和运行映射保留，GX 可重建 FB 自身的定义记录。build482 同一命令可改型一个私有二维 INT／DINT 数组，保持上下界。实测同一 ST 扫描程序含两个直接实例及一个包装 FB 的两个运行实例。预检 `review.privateArrayElementChange` 返回目标 RowID、秩、旧新元素类型及空的变化轴列表。CLI 校验自动分配属于准确实例，原手工地址和别名不适用。build483 已验二维 INT 与三维 DINT 往返。用同一完整 IEC 候选只增减第三轴并改变元素类型，保持原两轴及完整调用关系。文件模式用 `migrate-fb-layout-preflight/migrate-fb-layout`，编辑器预检同时返回元素与秩变化。公开接口改动及其他存储布局继续写前拒绝。

build480 的 `daily fb read` 和两条整定义替换命令默认优先读原生完整 ST，必要时沿用既有保护策略。使用 `--clipboard-policy native` 强制免剪贴板读取。CLI 成功返回对象完整回读，随后执行 GX 重新分配、保存关闭和重开。若结果为部分成功，先回读当前定义与调用关系，再处理本轮结果。

build624 用默认 `preserve` 在 Chromium HTML、Unicode 文本与私有格式同时存在时完成整定义升级和退回。两轮 GX 重新分配、保存重开和磁盘回读通过，剪贴板格式、序号和拥有进程在逐阶段观测中一致。

文件模式支持相同声明布局的完整 IEC XML 替换。保存并关闭已登记副本后，用 `file registered catalog list` 核对工程 SHA、登记 SHA、FB 对象 ID 和父 FB 文件 ID。候选只含一个普通 ST FB，包含全量声明、正文和父文件名称。

```powershell
$common = @('--workspace',$workspace,'--project',$project,'--gx-controller',$controller,
  '--name','DiskMixXml','--object-id',$fbObjectId,'--fb-file-id',$fbFileId,
  '--definition-file',$candidate,'--expected-project-sha256',$projectSha,
  '--expected-registration-sha256',$registrationSha,'--project-closed','true','--json')
gx3 file registered fx5u replace-fb-preflight @common
gx3 file registered fx5u replace-fb @common
gx3 file registered catalog fb --workspace $workspace --project $project --gx-controller $controller --name DiskMixXml --object-id $fbObjectId --expected-registration-sha256 $registrationSha --json
```

候选的完整有序声明、类型、数组边界和初值须与保存档一致。文件模式写入完整正文和明确提供的 IEC 8 号简中注释，落在原生列 16。省略注释的行沿用保存内容，显式空注释清除该项。带设备手工分配的目标、未识别调用关系和错误父文件在写前拒绝。预检返回拟改归档、已识别的直接调用实例清单及候选 SHA。写入返回备份和事务日志。保存重开后再次执行 `catalog fb`。

文件模式的 `migrate-fb-layout-preflight` 和 `migrate-fb-layout` 使用上方相同参数。候选仍是完整 IEC XML，可显式增删尾部私有 BOOL，并改变既有私有 INT 数组的上界。build118 在未被其他 ST 调用的 FB 上实测二维私有 INT 数组第二维上界 7→9。候选保持维数、各维下界及公开输入声明，元素总数不超过 1024。编辑器模式使用 `daily fb update --name <FB名> --fb-file <实际父文件> --definition <完整IEC-XML>`，并保留剪贴板。其余有序声明、初值和既有公开接口与保存档一致。build89 实测两个直接 ST PRG 实例、一个外层 FB 定义映射及该外层 FB 的两个运行实例。预检列出准确调用根、拟新增或移除的映射和自动分配数量，缺失映射时在写前报告实际和预期数量。提交后做 GX 全部转换（重新分配），保存关闭和重开，再用 `catalog fb` 核对目标布局。

build118 也实测同一 ST PRG 中两个直接调用实例的私有二维 INT 数组缩界。文件模式沿用 `migrate-fb-layout` 完整 IEC XML 一次提交。编辑器模式在 FB 的局部表用 `daily label patch-preflight` 和 `daily label patch`，按表 SHA 绑定目标行，提交数据类型 `ARRAY [1..2,5..6] OF INT`。随后以 `daily st write --kind FB` 写入匹配新上界的全文。build119 的原生逐行输入可处理 GX 在换行时插入的自动缩进，并以默认 exact 策略完整回读正文。调用根在 GX 重新分配后保持，自动地址可能重排。已验直接调用和经外层 FB 调用共存的项目，文件预检列出一个外层定义映射、两处直接及两处嵌套运行实例。编辑器原生局部表导入可重建数组成员的行和映射，保留调用实例。build120 文件布局迁移已验私有二维数组元素 INT↔DINT，保留各维边界、数组行及成员映射，预检返回 `layout.retypedArrays`。提交后的自动分配仍属待重新分配状态。编辑器用局部表批改和正文写入完成相同改型。候选调用方负责显式转换输入及确认窄化行为。 build698 用 `daily label patch-preflight/patch --local-write-route native-type` 在原位改型单个私有二维 INT／DINT 数组，两个维度保持不变。补丁只提供 `数据类型`，填写完整数组声明。实测兼容四个实际运行实例，声明行和实例编号保持。

文件模式的 **单个已实例化 FB 的 BOOL 输入改名** 使用上方相同参数。完整 IEC 候选保留其余声明、类型、初值和位置，含新版目标 FB 全文。另传 JSON 数组，每项描述一个直接调用所有者。

- `name`、`objectId` 取自同一工程的最新目录，`instances` 列出该所有者里所有相关实例名。
- `expectedBodySha256` 是该所有者当前保存 ST 全文转为 LF 后的 UTF-8 SHA-256。实现会以 `st read` 取回的保存正文核对。
- `codeFile` 指向工作区内含更新后完整 ST 的 `.st` 文件。既有实例关系必须保留，由调用方准备和审查参数关联。外层 FB 调用点写入外层 FB 正文。

```powershell
gx3 file registered fx5u rename-fb-input-preflight @common --member SignalIn --new-name SignalGate --callers-file $callers
gx3 file registered fx5u rename-fb-input @common --member SignalIn --new-name SignalGate --callers-file $callers
```

预检完整核对调用所有者、实例清单和旧正文散列。提交后检查 `renamedRow`、`callerBodies`、备份及事务日志，用 `catalog fb` 和 `file registered st read` 完整回读各对象，再做 GX 重新分配、保存重开。编辑器模式用 `daily label patch` 改名，并用 `daily st write` 分别更新目标和所有直接调用者的完整正文，随后统一转换。

公开输入改型使用同一份调用方清单和完整 IEC 定义。候选只改一个无初值的标量 `VAR_INPUT`。build90 支持 `BOOL ↔ INT`，build635 增加 `INT ↔ REAL`，build642 增加 `DINT ↔ REAL`。传入保存档的旧类型，候选 IEC 定义提供目标类型。预检列出原行 ID、原类型、新类型和需清理的旧自动分配，GX 全部转换时重新生成。

build738 支持普通 ST FB 的标量公开输入 `DINT ↔ TIME`。实测一个直接扫描 PRG 的局部变量、一个字面量及两个外层 FB 实例各自的局部变量。文件预检核对同一运行实例及双字首址。编辑器用 `daily label patch --local-write-route native-type` 更新输入数据类型，再用 `daily st write --clipboard-policy native` 写入 FB 和全部调用方的完整正文。保存重开后回读每一份正文和目标标签。设备、数组元素及其他实例深度按各自已验范围使用。

build739 补齐 TIME 实参来自 `VAR_GLOBAL` 或 `VAR_GLOBAL_RETAIN` 的自动双字 GV。沿用同一份调用方清单和完整 IEC。文件预检从保存的声明、类别和原生地址核对完整字对。GX 重新分配和保存重开后，回读目标 FB、所有相关正文和 Global 源标签。手工 D 地址另按已验布局处理。

build740 支持普通和保持 Global TIME 的手工 D 双字作为标量公开输入实参。预检要求原生首址及完整字对与 CPU 锁存规则一致。用原命令和完整 IEC、调用方清单提交，保存重开后核对手工地址、源标签、实例身份和所有相关正文。

```powershell
gx3 file registered fx5u retype-fb-input-preflight @common --member SignalIn --expected-type BOOL --callers-file $callers
gx3 file registered fx5u retype-fb-input @common --member SignalIn --expected-type BOOL --callers-file $callers
```

做 `INT → REAL` 时使用同一组命令，将 `--expected-type` 设为 `INT`，IEC 候选和所有调用者的候选 ST 按 REAL 参数准备。退回时替换完整 IEC，刷新最新工程与每个调用方正文的 SHA，把 `--expected-type` 设为当前保存类型，例如 `REAL`。另核对 `retypedInput` 和 `callerBodies`，转换并保存重开后执行 `catalog fb` 与每个对象的 `file registered st read`。编辑器模式用 `daily label patch` 改目标输入类型后，用 `daily st write` 逐份更新目标及调用方 ST。遇到正文回读差异时先读回当前对象，再决定哪一步尚需提交。

`DINT ↔ REAL` 沿用这套命令。先从 `catalog fb` 读取当前类型及行 ID，为直接扫描调用者和转发调用的 FB 提供完整 ST、实例名和当前 ST 的 SHA。build642 实测含两个直接扫描实例及两个嵌套运行实例。DINT 对照使用显式 DINT 表达式，转换保存后为 `TMP:0` 加原生字偏移，REAL 为自动 LV。预检核对完整双字范围及分配身份。遇到未识别的 DINT 分配或手工绑定时，先读回原生分配和诊断。输出和双向端口请按各自已验证的类型组合使用。

build643 增加已转换工程中直接使用保持型 Global DINT 变量的输入实参。使用同一个预检和提交入口。原生 `GV` 投影须唯一对应已分配的非数组保持 DINT 标签及其双字首址，多个调用实例可以共用同一个源变量。预检和提交保留 Global 标签及其分配。遇到指向第二个字的投影或未知 Global 布局时，先确认设备归属和完整范围。

build644 同一入口覆盖普通 Global DINT 自动分配和普通全局标量的手工 D 双字首址，实测与保持型 DINT 实参同时出现在同一批调用中。手工来源必须存在准确的 D 首址声明和原生分配记录，且确认为完整两字。提交保留源变量和绑定，只清除目标 FB 输入的旧投影。

build646 将同一手工 D 双字门禁扩展到保持型 Global DINT 的已转换输入实参。预检核对 `VAR_GLOBAL_RETAIN` 与原生声明码、源根及完整双字首址。第一个方向传 `--expected-type DINT` 和完整 REAL IEC，退回换上实际保存 SHA、完整 DINT IEC 和调用方全文清单。实测同批含普通自动 Global DINT，保持源及其两字范围保留。其他设备族继续按已验证范围使用。

build647 支持 REAL 端直接使用普通 Global REAL 和同一调用扫描 PRG 的局部 REAL 标量。普通 Global 来源可以是自动 GV 或手工 D 双字，局部来源为其原生自动 LV 双字。先回读目标的已转换 REAL、来源身份和调用关系，再以 `--expected-type REAL`、目标完整 IEC 及全部调用者全文走同一预检和提交。命令保留来源声明、行、实例和地址。两类双字都要求准确首址。数组实参按各自实测范围使用。

build648 的同一入口覆盖扫描 PRG 内两个外层 ST FB 实例分别把自己的局部 `VAR REAL` 直接传给内层 `VAR_INPUT` 的布局。调用清单列出直接调用者和实例名，外层 FB 的局部实参及内层调用全文都由调用方提供。预检按原生父实例核对局部变量的双字 LV，错用另一实例的首址或本实例的第二个字会拒绝。文件提交后按原样回读外层局部声明和各调用者全文，GX 重新分配并保存重开后复核。编辑器按准确 FB 文件更新内层输入声明，再依次写入内层及调用者完整 ST，沿用剪贴板保护。

build649 的同一入口接受保持型 Global REAL 的自动 GV 及手工 D 双字实参。用 `file registered catalog labels` 核对来源保持声明和完整首址，以 `--expected-type REAL` 提交内层完整 IEC 与调用者全文。手工 D 的两个字都须位于已经核对的 CPU 锁存区，且分配列与源分配记录一致。第二字作为首址、保持声明码不符及跨锁存边界会在写前拒绝。退回 REAL 使用最新工程 SHA、`--expected-type DINT` 和退回候选。GX 保存重开后复查实际来源分配和全部调用正文。

build650 的同一入口已验直接扫描调用使用本 PRG 的一维局部 REAL 数组元素，例如 `ARRAY [1..5] OF REAL` 的 `rHistory[5]`。提交前按真实调用根核对数组声明、完整自动 LV 分配和元素首字，别名若指向元素第二字或数组范围外会在写前拒绝。沿用完整 IEC 及包含原正文 SHA 的调用者清单。两种模式均在 GX 重新分配、保存重开后回读数组边界、元素投影和调用正文。此处的实测下标是常量。

build651 实测同一扫描 PRG 的一维动态下标 `rHistory[iMatrixIndex]` 和二维常量下标 `aMatrixGrid[2,5]` 同时用于标量 REAL 输入。动态求值使用 GX 记录的输入自身临时双字。二维元素核对同一 PRG 根、两个轴、编译总字宽和实际元素位置。沿用同一预检和提交命令，写后分别核对完整数组、下标声明、调用正文和重新分配后的两处投影。

build652 同一入口已验普通和保持 Global 的一维 REAL 数组常量元素，分别覆盖自动 GV 和手工 D。文件预检按数组源头和实际元素首址核对完整双字，手工 D 的整段分配需符合当前 CPU 锁存配置。两个外层 FB 实例分别用自己的局部 `aOuterProbe[4]` 调用时，按当前外层实例核对，借用兄弟实例地址在写前拒绝。两种模式保留数组和来源分配，沿用完整 IEC、调用者正文和重新分配、保存重开流程。

build653 已验普通和保持 Global 的二维 REAL 常量下标作标量输入，覆盖自动 GV 和手工 D。外层 FB 的两个运行实例各自使用同一私有二维数组定义的对应元素。本命令核对两轴编译总字宽、双字首址、整段锁存与实例归属。沿用 `retype-fb-input-preflight` 和 `retype-fb-input`，提供完整 IEC 定义及含原正文 SHA 的调用方清单。写后回读原调用与声明，GX 重新分配、保存重开并比对源数组。

build654 同一入口已验普通与保持 Global 及外层 FB 私有三维 REAL 的常量下标。三个轴必须从 1 开始按原生编号连续，数组总字宽必须与编译分配相符。继续核对整段手工 D 范围、双字首址及外层调用实例。沿用完整 IEC、准确对象身份、工程和登记 SHA 与含原正文 SHA 的调用方清单。

build655 同一入口已验三维 REAL 的动态下标。变量下标覆盖普通 Global 和两个外层 FB 运行实例。首轴 `局部 INT 变量 + 十进制整数` 的例子覆盖直接扫描调用的保持 Global，第二、三轴为常量。GX 保存的实参名称可能为空，此时核对已转换的原完整 ST、准确调用实例、三维全局声明及临时双字。沿用 `retype-fb-input-preflight/retype-fb-input` 和旧正文 SHA。单纯写入空名称会在预检拒绝。

build91 支持向已调用的普通 ST FB 追加一个无初值标量 BOOL 输入，或删除准确的尾部输入。用保存档的完整声明和一份新 IEC 候选，传入成员名和同一格式的调用方 JSON。新增时把它列为最后一个 VAR_INPUT，带上显式简中注释及新版完整 ST。删除时从声明及全部相关 ST 实参中去除该成员。路径和预检条件沿用上例。

```powershell
gx3 file registered fx5u migrate-fb-input-preflight @common --member ChooseProbe --callers-file $callers
gx3 file registered fx5u migrate-fb-input @common --member ChooseProbe --callers-file $callers
```

检查返回的 `layout`（声明数、映射数和移除的目标自动分配）及 `callerBodies`。相同候选已经生效时，本入口拒绝再次提交。先回读实际结果，再为下一次变更生成新的候选和指纹。编辑器可通过 `daily label patch` 增删准确输入，随后更新 FB 与调用方的完整 ST。两种模式都需 GX 重新分配及保存重开。

build93 新增已调用普通 ST FB 的尾部 BOOL 输出增删。用相同的完整 IEC XML、工程与登记 SHA、目标和父文件 ID，以及包含全部调用方新旧正文的 JSON，提交一个无初值的 VAR_OUTPUT。调用方通过全量 ST 显式维护 `=>` 接收变量。删除前核对输出实际自动分配及接收变量的分配闭合关系。已验证本地一维 BOOL 数组和嵌套实例中的 BOOL 结构成员。

```powershell
gx3 file registered fx5u migrate-fb-output-preflight @common --member ReportProbe --callers-file $callers
gx3 file registered fx5u migrate-fb-output @common --member ReportProbe --callers-file $callers
```

检查 `layout` 和完整调用方的回读。删除只移除目标声明、映射和有关的目标自动分配，接收变量的声明、手工地址和非目标记录受保护。相同候选生效后再次提交会被拒绝。编辑器通过原生 `daily label patch` 和目标及调用方的 `daily st write` 完成相同操作，再做 GX 重新分配、保存和重开。

公开输出改型只修改单个已有无初值的标量 `VAR_OUTPUT`。build94 支持 `BOOL ↔ INT`，build636 增加 `INT ↔ REAL`。传当前保存档的类型，由完整 IEC 候选给出新类型，并显式提交目标及调用方的完整 ST。若调用使用 `=>`，候选须更新各接收变量以匹配新类型。已验收 BOOL 位分配、INT 单字分配和 REAL 双字分配。REAL 样本包括直接 MAIN 调用的一维数组元素和嵌套 FB 的原生局部接收量。接收方需已有相应声明。

```powershell
gx3 file registered fx5u retype-fb-output-preflight @common --member ReportProbe --expected-type BOOL --callers-file $callers
gx3 file registered fx5u retype-fb-output @common --member ReportProbe --expected-type BOOL --callers-file $callers
```

build681 另验无初值标量 VAR_OUTPUT 的 DINT 与 REAL 往返。沿用同一入口，`--expected-type` 提供当前 DINT 或 REAL，IEC 包含完整定义，调用清单提供准确实例、旧正文 SHA-256 和新全文。已验证两个直接调用的局部数组元素和两个嵌套实例的私有标量接收量。反向的 DINT 投影须指向已核对的本地双字。编辑器使用 `daily label patch-preflight/patch` 加 `daily st write`，整表导入可能重建目标之后的原生行 ID。GX 重新分配及保存重开后回读完整声明、ST 和地址。

build786 增加无初值标量 `VAR_OUTPUT` 的 `DINT ↔ TIME`。用同一文件入口传入当前类型、完整 IEC 和全部调用方正文清单。保存档中每处接收地址须对齐对应双字的首字，并覆盖完整两字。当前验证范围是直接扫描 PRG 的局部数组元素，以及外层 FB 各自实例的私有标量。编辑器用 `daily label patch-preflight/patch --local-write-route native-type`，随后用 `daily st write --clipboard-policy native` 维护 FB 和调用方完整正文。按实际结果执行 GX 重新分配并保存重开，核对目标行和接收变量。

build787 的同一入口支持扫描 PRG 既有普通局部标量，与该 PRG 的局部数组元素和外层 FB 各自的私有标量一起使用。文件预检继续核对旧接收变量归属、双字首址和完整范围。调用方在提交前提供相应类型的接收声明，并在清单中给出全部既有实例及新的完整 ST。

build857 进一步支持该公开输出接收普通和保持 Global 的自动双字及手工 D 双字。将两种类型各自匹配的接收变量和完整调用者正文交给原入口。保存档中的源类型、类别及两字范围参与预检，手工地址须符合 CPU 锁存区。实测四类直接扫描接收量与两处嵌套局部接收量同档。 [命令参考](commands.md#已调用-st-fb-的-global-双字输出)


build682 对已验证的单个标量 `VAR_OUTPUT` 提供原生类型单元格。要求原类型和目标类型为 DINT 或 REAL，初值、常数和地址为空。保留正反两次各自的最新完整表 SHA，使用具体 PID 和父 FB 文件。补丁 JSON 仅含一条 `update`，`fields` 只填写 `数据类型`。原生单元格路径可保持原行及实例映射身份，调用方按实际依赖维护 ST，随后使用 GX 重新分配、保存重开回读。 build696 扩展到相同条件的 `VAR_INPUT`，已用 `SignalIn` 完成双向验收。 build697 用同一命令就地改型单个 INT 或 REAL `VAR_IN_OUT`，实测 `ExchangeProbe` 往返。调用者需要按目标类型调整全部可写实参。

build683 对 FB 标签及 ST 活动页出现的瞬时窗口目录重排和未完成目录做有界重读。命令沿用同一窗口、对象及前台核对。窗口状态持续无效时保留错误，结果不明先读当前工程再决定下一步。

build684 在树节点展开或折叠后的读取中，若一次缓存跨越了行数变化，CLI 会在原有五秒内重新核对窗口、项目、焦点和视口，再读取连续两份完整快照。已发出的按键只执行一次。若视口或窗口条件变化，或原生快照过期，则保留拒绝结果。

```powershell
$fbLabels = @('--workspace', $workspace, '--project', $project, '--pid', $gxPid,
  '--scope', 'local', '--owner-kind', 'FB', '--fb-file', $fbFile, '--owner', $fb,
  '--clipboard-policy', 'preserve')
& $gx3 daily label list @fbLabels --json
$edit = @('--definition', $patchJson, '--expected-table-sha256', $tableSha,
  '--local-write-route', 'native-type')
& $gx3 daily label patch-preflight @fbLabels @edit --json
& $gx3 daily label patch @fbLabels @edit --json
```

做 INT→REAL 时将示例中的 `--expected-type` 换为 `INT`，退回则传 `REAL`。准备同型接收对象和所有调用者的新全文。检查 `retypedOutput` 的旧类型、新类型、行 ID 及要清理的目标自动分配。文件事务保留输出行和实例映射，GX 重新分配生成新地址。退回时先刷新工程和调用方正文 SHA。编辑器模式用原生局部标签改型，随后更新三份 ST，再执行转换与保存重开。

build95 支持已调用普通 ST FB 的尾部标量 BOOL IN_OUT 增删。新增使用无初值的 VAR_IN_OUT。提供完整 IEC、成员名、目标和父文件 ID、工程与登记 SHA，以及同一格式的调用方 JSON。调用方 ST 采用 `:=` 传入可写且类型一致的变量。已测直接 PRG 的一维 BOOL 数组元素和经外层 FB 调用的 BOOL 结构体成员。

```powershell
gx3 file registered fx5u migrate-fb-inout-preflight @common --member ProbeExchange --callers-file $callers
gx3 file registered fx5u migrate-fb-inout @common --member ProbeExchange --callers-file $callers
```

删除时从目标正文和全部调用方移除相应参数，预检核对原有自动分配所指向的调用根和地址范围。用 `layout` 核对改动，再以 GX 重新分配、保存重开验证。编辑器模式用 `daily label patch` 和 `daily st write` 处理相同目标。既有结构型 IN_OUT 在本用例中作为保留项核对。

build96 继续支持单个已调用标量 BOOL IN_OUT 更名，以及无初值的 BOOL↔INT 改型。build637 支持 INT↔REAL，使用 `--expected-type INT` 正向和 `--expected-type REAL` 退回。已验 MAIN 一维数组元素和外层 FB 私有 REAL 实参。更名时把新参数名写入目标及全部调用方 ST。改型时把各调用位置换成类型匹配、可写的实参。沿用完整 IEC、准确父文件及对象 ID、当前工程与登记 SHA 和调用方清单。

build97 的 `migrate-fb-inout-preflight/migrate-fb-inout` 也支持新增或删除一个尾部、无初值、非数组的扁平用户结构参数。该 FB 须已有同型 IN_OUT。提供完整 IEC、精确成员名与每份调用方的完整候选 ST 和当前正文 SHA。调用者为每处参数传入同型可写的结构变量。GX 重新分配生成新增成员的自动地址，删除已转换参数时工具只清除经验证归属目标且与本地同型实参吻合的自动地址。未知或手工分配会阻止提交。保存重开后用 `catalog fb` 和 `st read` 回读声明和全部正文。

build98 的 `rename-fb-inout-preflight/rename-fb-inout` 支持同类型扁平用户结构参数更名。完整 IEC 和调用方清单规则相同，调用者在三份 ST 中改为新参数名。文件事务保留原声明行及原生实例和地址。编辑器按原生标签及正文分步操作，原生保存可能重建声明身份。

build99 的 `retype-fb-inout-preflight/retype-fb-inout` 支持同一已登记工程内的两个扁平用户结构之间的无初值、非数组 IN_OUT 改型，实测 ST_CC 和 ST_AxisInput 双向转换。`--expected-type` 为当前结构型名，完整 IEC 里指定新型。每份调用者正文使用已声明的同型可写实参。文件事务保留参数行和各参数根，只更换成员映射及经核验的旧自动分配。新分配由 GX 重新分配生成。

```powershell
gx3 file registered fx5u rename-fb-inout-preflight @common --member ProbeExchange --new-name ExchangeProbe --callers-file $callers
gx3 file registered fx5u rename-fb-inout @common --member ProbeExchange --new-name ExchangeProbe --callers-file $callers
gx3 file registered fx5u retype-fb-inout-preflight @common --member ExchangeProbe --expected-type BOOL --callers-file $callers
gx3 file registered fx5u retype-fb-inout @common --member ExchangeProbe --expected-type BOOL --callers-file $callers
```

各次操作都要刷新 `@common` 中的工程 SHA 与候选、重新取得调用方旧正文 SHA。检查 `renamedRow` 或 `retypedInOut`。编辑器使用原生局部表与三份正文分步更新，再用 GX 转换、保存重开验证。GX 原生更名可以重建行 ID。

build92 在原生剪贴板快照拒绝格式集合时，自动对已识别的 GX ST 文本控件采用直接输入。实测为已有非空 ST，候选最多 4096 字符，使用可打印 ASCII 与换行且首行非空。每个空格及换行等待实读确认；焦点、文本或剪贴板序号变化会停止输入。部分成功时先用 `daily st read` 核对当前全文，再判断后续步骤。编辑器路径使用目标窗口焦点。

编辑器模式已在相同布局迁移案例中验证分步流程。先用 `daily fb read` 核对准确 FB 和父文件，用 `daily label list --scope local --owner DiskMixXml --owner-kind FB` 取得当前表 SHA。再用 `daily label patch-preflight/patch` 一次提交尾部私有 BOOL 的增删与私有 INT 数组上界，最后用 `daily st write --kind FB --name DiskMixXml` 写入配套全文。两步沿用剪贴板保护，有部分结果时读回当前声明和正文再决定剩余动作。GX 原生局部表导入会重建部分声明 RowID。build89 一层嵌套的实测结果保留 FB 和父文件，退回档的五处原实例位置也与基线一致。两步完成后再做 GX 重新分配、保存重开。


删除单个 ST FB 使用 `daily fb delete --name <FB名> --fb-file <准确所属文件>`。CLI 先保留工程备份、完整 ST、原生局部声明 CSV 和 XML，核对所属 FB 文件后再请求 GX 删除。成功回读要求目标和编辑页消失，所属文件及其他导航项保留。调用者协调引用，另行通过 GX 转换、保存关闭和重开回读。出现 `partial` 时先核对实际状态。

## r3 原生读取兼容范围

r4 沿用本节的解析范围，并通过原生 MDI 活动子窗核对声明和 ST 编辑器。先确认 CLI 与 GX 同在接收输入的交互桌面，保持 GX 主窗最大化。正文控件仅在目标 ST 子窗激活后定位。出现未确认的激活或前台错误时，先保留本次结果，再核对窗口和桌面。

r3识别本机GX 1.128J/FX5U的UTF-16 TC6_0201声明导出：根级`projectProperties`仅允许已观察的`title`属性和空内容，连同`projectPlcType`、`projectFolders`、`projectLabelArea`保留；`title`只作显示元数据，不作为工程或FB身份依据。`projectFolders`可识别明确的`macro`或`subroutine`文件种类。实际原始XML字节保留在操作目录，JSON中的`metadata[].xml`是节点序列化文本，不是原始文件字节备份。未知属性、payload、作用域、重复外围单例及隐藏定义仍拒绝，不要删字段绕过。

无TextPattern的daily ST读取会将单次复制结果与复制前后稳定的原生编辑器全文属性逐字比较（仅规范化BOM及换行）；`FullTextCoverageUnverified`表示全文来源不一致，工具不接受该次复制。保留结果并检查焦点/界面状态，不自动重放；退出0也应核对返回正文与本次已知内容，不能单凭菜单复制成功声称完整。此检查不证明所有GX版本或运行环境均已兼容。修复包的实际原生证据、失败记录及未验范围见`VALIDATION.json`。

## 可编辑的完整创建示例

下面是独立技术FB，四类声明均有，正文只是显式数值/BOOL赋值。形状来自原生Probe采用的单FB文件登记、接口、内部声明与ST主体；名称已改成可替换的示例。根的`schemaVersion="1.000"`是当前原生输入profile的必要字段，不要删掉。示例没有标签初值或接口数字排序，不代表已在用户目标工程通过。创建前同时替换命令中的FB名、XML中`FunctionBlock name`、新文件名及两处文件登记；文件必须是新独立FB文件。

```xml
<?xml version="1.0" encoding="utf-8"?>
<Project xmlns="www.iec.ch/public/TC65SC65BWG7TF10"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         schemaVersion="1.000">
  <FileHeader companyName="GxWorks3Bridge" companyURL=""
              productName="FB declaration example" productVersion="candidate"/>
  <ContentHeader name="IndependentCopy" creationDateTime="2026-11-03T12:00:00+08:00"/>
  <Types><GlobalNamespace>
    <AddData>
      <Data name="http://www.mitsubishielectric.com/xml/FbFiles" handleUnknown="implementation">
        <FbFiles><FbFile name="NewProofFbFile" functionBlockType="macro"/></FbFiles>
      </Data>
    </AddData>
    <FunctionBlock name="NewProofFb">
      <AddData>
        <Data name="http://www.mitsubishielectric.com/xml/FbPouProperties" handleUnknown="implementation">
          <FbPouProperties isEnEno="false" isMcMcr="false"/>
        </Data>
        <Data name="http://www.mitsubishielectric.com/xml/FbPouFile" handleUnknown="implementation">
          <FbPouFile name="NewProofFbFile"/>
        </Data>
      </AddData>
      <Parameters>
        <InputVars>
          <Variable name="SignalIn"><Type><TypeName>BOOL</TypeName></Type></Variable>
        </InputVars>
        <OutputVars retain="false">
          <Variable name="SignalOut"><Type><TypeName>BOOL</TypeName></Type></Variable>
        </OutputVars>
        <InoutVars>
          <Variable name="InOutValue"><Type><TypeName>DINT</TypeName></Type></Variable>
        </InoutVars>
      </Parameters>
      <Vars constant="false" retain="false" accessSpecifier="private">
        <Variable name="SeqValue"><Type><TypeName>DINT</TypeName></Type></Variable>
      </Vars>
      <MainBody><BodyContent xsi:type="ST"><ST>SeqValue := SeqValue + 1;
SignalOut := SignalIn;
InOutValue := SeqValue;
</ST></BodyContent></MainBody>
    </FunctionBlock>
  </GlobalNamespace></Types>
  <Instances/>
</Project>
```

用于文件模式新建时，将示例的 DINT 双向参数改为目标已有的受支持结构体，并同步正文。也可以同时省略 InoutVars 段和对 InOutValue 的赋值，仅保留 BOOL 输入／输出与私有 DINT。

保存为UTF-8完整XML，再按[命令参考](commands.md)中的共同参数调用create/read。`macro`和关闭EN/ENO是此示例的明确属性，不能据此认定其他FB属性/文件种类均已验证。不要复制未理解的预留区数值、厂商内部编号或多个POU到输入中。

## 原候选与原生接口序号

用户完整定义保留`Parameters`中的接口文档顺序，不填写数字`orderWithinParamSet`。当前GX原生输入需要这个字段，因此`DailyFbNativeInput.Prepare`只在另存的原生副本中，按`Parameters`各组及变量的文档顺序给接口变量生成连续1起序号，内部`Vars`不生成。上例的三个接口变量会按SignalIn、SignalOut、InOutValue生成原生格式映射；原候选不因此被覆盖。

这是派生原生输入格式的明确例外：操作目录同时保留原始candidate、派生native字节和各自哈希，`native-transport.json`记录映射。它不是来自旧工程或其他厂商的对象编号。显式数字请求仍返回`DailyFbParameterOrderNotVerified`；不要手动添加数字来绕过。没有独立数字回读证据时，不能用变量行号、生成映射或编译结果证明原引脚身份/跨类别位置调用ABI一致。同类声明顺序、完整ST、名称/类型及显式容量仍严格回读；若业务必须保留特定数字引脚身份，记录当前未支持。

## 结构INOUT与内部FB实例

结构参数在`InoutVars/Variable/Type/TypeName`中填写实际结构类型；例如用户明确需要时将示例DINT改为已建立的结构类型，正文也由AI明确配套。内部嵌套FB在`Vars`中以实际FB类型名声明独立实例，再由完整ST调用。PRG中的结构变量和FB实例仍用普通PRG局部标签入口，不另建隐藏实例管理器。

按实际依赖顺序创建结构、被调用FB、上层FB及测试PRG。CLI只准确编辑明确对象，不自动补依赖、扫描全工程或修正引用。读回要逐项核对声明分类、名字、同类顺序、类型及显式类型细节，再由GX全部转换检查语法/类型/引用。

build61 的一维内部数组 IEC 写法是 `<Type><TypeName>ARRAY[0..3] OF INT</TypeName></Type>`，放在私有 `Vars` 中。原生局部表分步维护使用实际导出格式，例如 `{"类":"VAR","数据类型":"ARRAY [0..3] OF INT"}`。FX5U 实测元素为 INT，接口数组、多维和数组初值不在该入口支持范围内。

此测试工程的简体中文原生编号为 `8`。IEC 变量注释参照厂商样例置于该变量的 `Type` 之前：`<AddData><Data name="http://www.mitsubishielectric.com/xml/VariableComments" handleUnknown="implementation"><VariableComments><Comment number="8"><CommentText>技术注释</CommentText></Comment></VariableComments></Data></AddData>`。其他语言环境先以实际导出编号为准。分步维护可按实际 CSV 表头更新 `Chinese Simplified/简体中文`。

## 初值、字符串容量与验证边界

FX5 CPU不支持标签初值。当前FB完整定义或FB标签写入若请求显式非空初值（`0`和`FALSE`也属于非空），CLI先通过当前工程原生声明资料只读核对CPU：FX5返回`DailyInitialValueUnsupportedForCpu`；CPU身份或其他CPU能力未验证返回`DailyInitialValueCapabilityUnverified`，不提交该初值。不要删除用户已明确请求的值后声称完成，也不要擅自改成每扫赋值、上电初始化或其他业务逻辑。若业务确需初始化，交由业务侧确认方案；本示例主动不请求初值。

结构或FB简单类型中的明确`STRING[N]`/`WSTRING[N]`容量必须参与实际回读比较。IEC和TC6可能采用不同语法，原生标签编辑器显示又可能不同；以真实输入/导出及`stringLength`为依据，不从类型名或默认值猜容量。本机FX5U独立副本已验证19成员结构和40容量的原生写入、即时及保存重开回读；全部转换结果见包内VALIDATION，不推广到其他CPU、WSTRING或运行时内容。

写后先完整回读，再统一保存→正常关闭工程→重开同一副本→完整目标回读→全部转换→再保存，来源分别记录。未知弹窗、partial或差异即停止。计时类型/六实例技术用例只验证创建、声明和引用；编译不证明原业务时间单位、状态独立性或计时算法等价，迁移兼容正文须由业务侧确认。

### 已调用 ST FB 的 DINT 与 REAL 标量双向参数（build721）

文件模式使用 `file registered fx5u retype-fb-inout-preflight/retype-fb-inout`。给出当前工程和登记 SHA、准确 FB 和父文件 ID、`--member`、`--expected-type DINT` 或 `REAL`、完整 IEC `--definition-file` 及 `--callers-file`。调用清单包含现有实例名、当前正文 SHA 和已协调的新全文。已验普通扫描局部数组元素和外层 FB 私有标量两种可写实参，核对双字首址、第二字和实际父实例。文件模式一次提交，检查备份和事务日志。

编辑器用 `daily label patch-preflight/patch --local-write-route native-type` 提交仅改变「数据类型」的单元格，先取整表 SHA，指定准确 FB 和父文件。再用 `daily st write --clipboard-policy native` 分别更新目标和调用者的完整正文。保存转换后从磁盘复核，部分结果先查实际对象和保存状态。

### 公开数组的导入（build225）

FX5U 的已验 IEC 输入可在 VAR_OUTPUT 和 VAR_IN_OUT 中声明 INT 数组，同时包含其他普通界面变量。实测二维输出 ARRAY[1..2,0..1] OF INT、三维双向 ARRAY[2..3,4..5,0..1] OF INT。文件模式可从同谱系未转换 GX 供体导入，按同一对象和父文件 ID 核对。实际 MAIN 调用、简中注释和 GX 保存重开均已验证。

### 混合公开 FB 数组（build226）

IEC 输入的 VAR_INPUT、VAR_OUTPUT、VAR_IN_OUT 数组支持 BOOL、WORD、DWORD、INT、DINT 和 REAL，数组初值继续拒绝。build226 验证五种新增类型的十条接口及一至三维样本。编辑器进度超时返回部分成功时，待原生进度窗关闭，先用 daily fb read 核对准确 FB、完整正文和局部声明。核实后可从未转换档作为文件模式供体；不得重发给出部分结果的导入。

### GX 原生 XML 导入等待（build228）

核对到原生 XML 导入进度窗后，build665 最多等待 600 秒。没有可识别进度窗时仍为 60 秒。命令报告部分成功时，应先只读核对工程、对象、正文及声明，再按实际状态继续。

### 公开结构体元素数组（build229）

向现有普通 FB 文件导入时，可在 VAR_INPUT、VAR_OUTPUT 和 VAR_IN_OUT 的 ARRAY 中写已存在的精确结构体类型名。使用 --fb-file 和 --gx-controller，由 Bridge 确认保存目录中的结构体身份。实测一维输入／输出和二维双向数组。文件模式可从同谱系未转换供体导入，复用已有结构定义并核对关系。

### 已调用的 INT 输出数组改界（build230）

文件模式在 migrate-fb-layout-preflight 和 migrate-fb-layout 同时传 --callers-file，清单与逐个调用方名称、对象 ID、实例名称和本次读取的正文 SHA 一致。完整 IEC 候选只改变受支持数组的上界及所需正文，原秩和下界保持。实测普通二维输出 INT 和原有自动字分配。编辑器使用明确对象的局部标签 patch，再用完整 ST 正文；转换保存重开后按真实调用再次回读。

### 直接 ST PRG 的 IN_OUT 数组同步改界（build231）

用完整 IEC 候选和 migrate-fb-layout-preflight/migrate-fb-layout。每个直接 ST PRG 调用清单除准确名称、对象 ID、单个 FB 实例和正文 SHA 外，增加 arrayArgument，填普通 INT 实参数组的精确名称。桥接核对 GX 保存的同源自动 LV 路由及两边完整原尺寸，同次更新两个数组的上界和相应正文，再用 GX 重新分配及保存重开。实测三维第三轴扩界。

### 直接 ST PRG 的 VAR_INPUT 数组同步改界（build232）

用完整 IEC 候选和 migrate-fb-layout-preflight/migrate-fb-layout。每个直接 ST PRG 调用清单除准确名称、对象 ID、单个 FB 实例和正文 SHA 外，增加 arrayArgument，填普通 INT 实参数组的精确名称。桥接核对 GX 保存的同源自动 LV 路由及两边完整原尺寸，同次更新两个数组的上界和相应正文，再用 GX 重新分配及保存重开。实测三维第三轴扩界。

### 经一个外层 FB 转发的 INT 输入数组改界（build233）

用内层 FB 的完整 IEC 候选和 migrate-fb-layout-preflight/migrate-fb-layout。调用清单列出外层 FB 及其内层实例、直接 ST PRG 及其外层实例，分别提供原正文 SHA、新全文以及 arrayArgument。外层填写保存的 INT VAR_INPUT 数组，PRG 填写普通 INT 实参数组。工具核对三级原生自动地址和等尺寸后同步改上界。

### 经一个外层 FB 转发的 INT IN_OUT 数组改界（build234）

用内层 FB 的完整 IEC 候选和 migrate-fb-layout-preflight/migrate-fb-layout。调用清单列出外层 FB 及其内层实例、直接 ST PRG 及其外层实例，分别提供原正文 SHA、新全文以及 arrayArgument。内、外两层均须为保存的 INT VAR_IN_OUT 数组，外层清单填写实际转发标签，PRG 填写普通 INT 实参数组。工具核对三级原生自动地址和等尺寸后同步改上界。

### 直接实例共用一个实参数组（build268）

同一个 PRG 中两个直接 FB 实例已经在原生工程共用数组时，仍用 `arrayArgumentsByInstance`，在两个实例的同一端口下填写同一个局部标签名。Bridge 核对共用的局部分配及全部实例分配，验证同一自动 LV，每个局部行只更新一次。已验 BOOL／WORD 输入与 REAL／DWORD IN_OUT 数组。

### 转发实例共用一个实参数组（build267）

沿用 `arrayArgumentsByInstance`。同一个 PRG 的两个转发实例已经在原生工程中共用实参数组时，在两个实例下为同一个端口填写同一个局部标签名。Bridge 检查保存档里所有列明实例的完整转发路径及共用的自动 LV，额外同址分配或实参与实际实例路由不匹配均拒绝。每个实际共享局部行只更新一次。已验 BOOL 输入、DINT 和 DWORD IN_OUT 的完整扩界与缩回。不同端口分别指定各自实参。

### 同一个 ST PRG 内的多个实例改界（build266）

继续使用内层 FB 的完整 IEC 候选和 `migrate-fb-layout-preflight/migrate-fb-layout --callers-file`。同一个 PRG 仍只提供一个对象 ID 和一份完整正文。其清单项的 `instances` 列入全部实际受影响实例，再按实例写入准确端口和本地数组。例如：

```json
{
  "instances": ["fbShort", "fbSecond"],
  "arrayArgumentsByInstance": {
    "fbShort": {
      "ProbeInput": "aShortInput",
      "BoolRoute": "aShortBool",
      "DwordRoute": "aShortDword"
    },
    "fbSecond": {
      "ProbeInput": "aSecondInput",
      "BoolRoute": "aSecondBool",
      "DwordRoute": "aSecondDword"
    }
  }
}
```

同一项同时提供 PRG 的 `name`、`objectId`、`expectedBodySha256` 和 `codeFile`。其余单实例调用方使用原 `arrayArguments` 或单端口 `arrayArgument`。Bridge 按已经保存的实例认定实参与端口的自动 LV。独立分配的实例分别使用各自实参，即使类型和形状相同，也须与本实例匹配。已证的转发和直接共用场景按上方 build267／268 的用法填写。写入后以及 GX 保存重开后回读每个实例及其正文和局部表。

### 两个扫描根的长短路径同步改界（build265）

使用同一 `migrate-fb-layout-preflight/migrate-fb-layout` 及内层 FB 的完整 IEC 候选。调用清单逐项列出所有实际扫描 PRG 根和中间 FB。共享 FB 项只出现一次，每项使用本对象的 `arrayArguments`、保存的旧正文 SHA 和完整新正文。Bridge 按已保存的每个根分别核对自动 LV 和完整实例链，再一次写入。实测一个扫描程序经过两个外层 FB，另一个直接调用两者共享的中间 FB。各扫描根地址独立。写后及 GX 保存重开后回读两个根全部端口、声明和正文。

### 两层 FB 的多个转发端口同步改界（build263）

继续使用 `migrate-fb-layout-preflight/migrate-fb-layout`。提供最内层 FB 的完整 IEC，并用 `--callers-file` 对两个外层 FB 和 MAIN 分别提供准确对象 ID、单个调用实例、旧正文 SHA 和新全文。每项 `arrayArguments` 的键为最内层实际改界端口名，值为该层的实际转发标签或 MAIN 局部数组。实测 BOOL VAR_INPUT、DINT／DWORD VAR_IN_OUT 混批扩界和缩回。四处同型同形，沿用原生自动 LV。缩界前从全文撤去被移除的下标，GX 重新分配并保存重开后同时核对四层。旧单端口 `arrayArgument` 继续使用原样式。

### 已调用 FB 的多个输入和 IN_OUT 数组同步改界（build262）

显式提供 FB 的完整 IEC 定义和每个直接扫描 ST 调用方的完整正文。使用 `file registered fx5u migrate-fb-layout-preflight` 预检，再使用 `migrate-fb-layout` 提交。两个命令使用同一个 `--callers-file`，每项包含准确的 `name`、`objectId`、单个实例的 `instances`、现有正文的 `expectedBodySha256` 和新正文路径 `codeFile`。多个端口写成：

```json
{
  "arrayArguments": {
    "ReadBool": "aReadBool",
    "ReadWord": "aReadWord",
    "StateReal": "aStateReal",
    "StateDword": "aStateDword"
  }
}
```

每个改界的输入或 IN_OUT 端口需要一个同型、同旧维数与边界的普通局部实参数组。原数组保持元素类型、维数和各轴下界，校验配对的 GX 自动 LV；BOOL 位起点为 0。单端口仍接受 `arrayArgument`。嵌套转发按上方 build263 的已验路由填写。预检、提交后及 GX 保存重开时重新核对工程指纹、完整正文、标签、边界和分配。缩回前从候选正文撤去将被删除的下标。

### 已调用 FB 的混合输出数组扩缩界（build261）

一个完整 IEC 候选可同次维护多个已调用的输出数组上界。已实测 BOOL、WORD、DWORD、REAL 混批往返，同一 FB 和直接扫描调用者用 `migrate-fb-layout-preflight/migrate-fb-layout` 配合 `--callers-file`，保留类型、下界和维数。BOOL 核对 GX 原生自动 LV 位地址及起始位 0，其他标量输出核对自动字地址。缩界前从候选正文撤去将被删除的下标。转换保存重开后分别核对原生尺寸、关联和重新分配的自动地址。

### 已调用 FB 的 DINT 输入数组扩缩界（build260）

沿用输入数组的 `migrate-fb-layout-preflight/migrate-fb-layout`，候选与原数组保持 DINT、维数和下界。清单用 `arrayArgument` 指定 MAIN 的同型普通数组。已验三维直接 ST 调用第三维 [2..3]→[2..4]→[2..3]，两处占用 16→24→16 字且共享自动 LV 地址。缩回前更新两份候选正文，撤去被移除的下标。保存重开后核对完整正文、声明和分配。

### 已调用 FB 的 DINT 输出数组扩缩界（build259）

沿用输出数组的 `migrate-fb-layout-preflight/migrate-fb-layout`。候选保持 `VAR_OUTPUT`、DINT、下界和维数。调用者清单绑定对象、实例和保存的旧正文 SHA，并提供目标完整正文。扩界后可使用新增下标，缩界时应先从候选正文中撤去被移除的下标。已验二维 DINT 直接 ST 调用及自动 LV 输出，8→12→8 字。编辑器用按表 SHA 的局部标签批改与完整正文写入，缩界先协调调用方。

### 两层转发的 DINT IN_OUT 数组改界（build258）

沿用 INT IN_OUT 的调用清单和候选流程。内层、转发层和 MAIN 必须是同型 DINT 数组。文件事务仅迁移上界，旧下界、维数、元素类型以及数组外声明须一致。已实测三维第三轴 [2..3]→[2..4]，四处宽度由 16 字增至 24 字。用 GX 重新分配并保存重开核对共享 LV 地址。

### 两层转发的 INT IN_OUT 数组改界（build257）

用 `migrate-fb-layout-preflight/migrate-fb-layout` 提交内层的完整 IEC 和三位调用方清单。顶层与中间层填各自的同型 INT IN_OUT 全数组，MAIN 填准确的普通 INT 数组实参。清单逐项包含已保存正文 SHA、全部实例、候选全文与 `arrayArgument`。当前实测为三维数组第三维扩界，GX 重新分配及保存重开后核对四处尺寸、共享 LV 地址和实例关系。

编辑器分别在内层、中间、顶层和 MAIN 按表 SHA 提交局部表，再写入完整正文。两种模式都需要提交调用方协调后的准确内容。

### 两层转发的 INT 输入数组改界（build235）

使用 `file registered fx5u migrate-fb-layout-preflight` 后提交 `migrate-fb-layout`。内层完整 IEC 提供新边界和正文。调用清单分别列中间 FB、顶层 FB 和实际 MAIN 中的 ST PRG，每项填写直接调用实例、旧正文 SHA、新全文与 arrayArgument。两个 FB 指定其 INT VAR_INPUT 转发端口，PRG 指定普通 INT 实参。GX 保存重开后，用 `catalog fb`、`catalog labels` 和 `st read` 逐项回读。

### 重新定位已打开的 ST 正文（build264）

用原有 `daily st read/write`，为 FB 指定 `--fb-file` 或为 PRG 指定 `--execution-target`。已留存的正文窗口隐藏或最小化时，Bridge 在核对唯一窗口和目标归属后只定位一次「程序本体」，等待同一子窗口可用再操作。仍使用原有剪贴板和完整正文回读规则。已验证受控最小化的 FB 和 PRG，以及从局部标签页切回写入。

### 按父文件直接读写折叠的 FB 正文（build236）

使用 `daily st read --kind FB --name <FB> --fb-file <父文件>`。写入时用 `daily st write`，另传 `--code-file <UTF-8完整ST>`。两条均传工作区、隔离工程和准确 GX PID。父文件会在导航中核对，即使正文已经打开。可附 `--clipboard-policy native`。执行顺序目标参数用于 PRG。GX 重新分配、保存重开后按同一父文件和对象回读。

### 按父文件定位 FB 局部标签（build237）

对折叠或标签页已打开的工程，使用 `daily label list --scope local --owner-kind FB --owner <FB> --fb-file <父文件>`。批量操作用 `daily label patch-preflight` 和 `daily label patch`，传同一父文件、候选 JSON 和本次导出表的 `--expected-table-sha256`。单行 `add/update/delete` 同样接受准确父文件。保留默认剪贴板保护，保存重开后用同一目标再读。

### 已调用 FB 的私有 INT 数组增减轴（build352）

关闭态用 `file registered fx5u migrate-fb-layout-preflight/migrate-fb-layout`，提供准确的工程及登记 SHA、FB 及父文件 ID 和完整 IEC 定义。候选保留共有轴及完整声明，调整私有 INT 数组的末轴并提供配套全文。按已核验范围使用，两个 ST 调用下的二维↔三维往返已经实测。提交后用 `catalog fb` 回读定义与正文，再用 GX 重新分配及保存重开；提交后的旧自动地址处于待转换状态。

编辑器先导出并核对目标局部表，使用其 SHA 预检及应用 `daily label patch` 的原生数据类型字段，再用 `daily st write` 写入准确 FB 的完整正文。GX 可能重建目标声明行和映射。调用实例在本轮样本保持。

### 已调用 FB 的公开数组及实参维数迁移（build353）

关闭的已登记独立副本使用 `migrate-fb-layout-preflight` 后执行 `migrate-fb-layout`。提交完整 IEC 和 `--callers-file`。标出原调用者及实例、旧正文 SHA、新全文，并按端口填写 `arrayArguments`。同批输入及双向端口与各自实参一起加减末轴，输出地址由 GX 重新分配。原元素类型和共有轴应完全相同。实测直接 ST 调用的六端口覆盖 BOOL／WORD 输入、WORD／REAL 输出、REAL／DWORD 双向，支持一维与二维、二维与三维往返。写后完整回读两张声明表和两份正文，再重新分配并保存重开。

编辑器模式先核对目标 FB 与调用 ST 及原生表 SHA，按 `daily label patch-preflight/patch`、`daily st write` 完成同一批。缩回前先去掉全文中对被删除下标的访问，再改两张表并统一转换。

### 显式输出与接收数组同步布局迁移（build355）

关闭的已登记 FX5U 独立副本用 `migrate-fb-layout-preflight/migrate-fb-layout --callers-file`。在实际直接 ST 调用的原有 `arrayArguments` 中保留精确的接收映射，如 `{"ResultWord":"aBoundWord","ResultReal":"aBoundReal"}`。调用者清单绑定实例和旧正文 SHA，并给出保持相同 `=>` 关系的新全文。输入及双向映射继续按原规则提供。GX 保存的显式输出和接收数组需拥有同型同轴及可核验的共享自动 LV。事务同步改轴并回读两张声明表和两份正文。实测 WORD 一维↔二维和 REAL 二维↔三维。GX 重新分配及保存重开后再核对实际地址。

### 一维公开输出与接收数组 WORD／DWORD 改型（build484）

关闭的已登记 FX5U 独立副本，沿用上方 `file registered fx5u migrate-fb-layout-preflight` 和 `migrate-fb-layout`。传入当前项目和登记 SHA、FB 和父文件 ID、改型后的完整 IEC，以及 `--callers-file`。候选只改指定一维输出的元素类型，上下界及 `=>` 关系保持。调用者清单提供直接 ST PRG 的名称、对象 ID、实例名、保存的完整 ST 的 SHA、配套候选全文及实际接收数组。

```json
[
  {
    "name": "PRG_MixedArrayProof",
    "objectId": "<当前目录返回的 PRG ID>",
    "instances": ["fbProbe"],
    "expectedBodySha256": "<保存的正文 SHA-256，UTF-8 和 LF>",
    "codeFile": "<工作区内完整调用方 ST 的路径>",
    "arrayArguments": { "ResultWord": "aBoundWord" }
  }
]
```

写后用 `file registered catalog labels` 和 `file registered st read` 分别读取 FB 和 PRG，再用 GX 重新分配、保存关闭、重开复核。共享自动 LV 及实际字范围以 GX 重新分配的结果为准。编辑器用两张局部表各自的 `daily label patch-preflight/patch` 及两次 `daily st write`，逐步回读后统一转换。应用侧提供完整正文并决定所需类型转换。当前验收范围为普通直接 ST 调用的一维 WORD／DWORD 输出及接收数组。

### 二维公开输入与实参数组 WORD／DWORD 改型（build485）

关闭的已登记 FX5U 副本沿用 `file registered fx5u migrate-fb-layout-preflight/migrate-fb-layout`。提供 FB 及父文件 ID、当前工程和登记 SHA、含新类型和配套正文的完整 IEC，以及 `--callers-file`。调用方清单沿用上方格式，填写 `arrayArguments` 为 `{"ReadWord":"aReadWord"}`，`expectedBodySha256` 为保存正文的 SHA，`codeFile` 为完整候选正文。保存和候选中的实际调用均须用 `ReadWord := aReadWord` 传入整个数组，实参和端口两轴边界保持一致。若调用方正文相同，CLI 仍核对正文及传参，但事务只写必要的归档成员。

编辑器通过 `daily label patch-preflight/patch` 分别改 FB 输入和直接 ST PRG 的局部实参，再用 `daily st write` 写入需要变更的完整正文。两种模式均在保存重开后核对两张局部表、完整正文和共享自动 LV。GX 重新分配可能移动邻近的自动地址。当前实测为直接 ST 传参的 `[0..1,2..3]` WORD／DWORD，转发场景保留原有准入。

### 二维双向端口与实参数组 DINT／INT 改型（build486）

沿用上方 `migrate-fb-layout-preflight/migrate-fb-layout` 和调用方清单。清单 `arrayArguments` 示例为 `{"StateDint":"aStateDint"}`，两份完整调用方正文均使用 `StateDint := aStateDint`。仅同步改变 `VAR_IN_OUT`、普通局部实参的元素类型，保留两轴上下界。实际声明应已编译，具备同一共享自动 LV，无手工地址或别名。关闭态事务提交 FB 和调用方标签以及实际变化的正文。编辑器按两张表的指纹分步提交，验证原有共享分配、转换并保存重开。此入口的实测范围为直接 ST 调用的二维 DINT／INT。转发场景继续按既有机型和交付范围选择命令。

### 同一 FB 三类公开数组同批改型（build486）

沿用上方同一文件事务及调用方清单。实测 `arrayArguments` 为 `{"ReadWord":"aReadWord","StateDint":"aStateDint","ResultWord":"aBoundWord"}`。提交前按保存态逐项核对三端口和三个局部实参数组，保留原上下界及调用关系。编辑器分两张表各提交一次三行补丁，再写入 FB 和 PRG 全文。 build699 的两张表均可使用 `--local-write-route native-type` 保留原声明和分配映射身份。PRG 补丁提供 `--owner-kind PRG --execution-target MAIN`，FB 补丁提供 `--owner-kind FB --fb-file <准确父文件>`。每张表先全量审核，然后才执行逐格更新。转换和保存重开后核对各共享自动地址的完整字范围。

### 三维双向数组的两层线性转发改型（build487）

沿用 `file registered fx5u migrate-fb-layout-preflight/migrate-fb-layout`。完整 IEC 只改变指定三维 `VAR_IN_OUT` 的 DINT／INT 元素类型，数组上下界保持。调用者清单列出两个转发 FB 和一个直接扫描 ST PRG，每项给出对象 ID、直接下游实例和保存及候选完整正文。只改一个双向数组时用 `arrayArgument` 指明各层的整数组标签。写前核对各处 `:=` 接线及共享自动 LV 后一次改四处声明。编辑器按四张原生表的指纹分步提交。两种模式都用 GX 重新分配并保存重开，核对四处声明、完整正文和实际字范围。

### 两个 ST 根共用三维双向数组（build488）

沿用 `file registered fx5u migrate-fb-layout-preflight/migrate-fb-layout`。实测两个不同扫描程序，长路径经两个 FB，短路径从共同的中间 FB 进入。调用方清单分别提供两位转发者、两个 ST PRG、实际下游实例及各处 `arrayArgument`、保存正文 SHA 和完整候选正文。保持三维边界和逐层整数组传参，两个根的原共享自动 LV 区间须独立。两方向各一次事务，GX 重新分配和保存重开。编辑器使用五张原生标签表分步提交。

### 同一 ST 程序的两个短路径独立实参（build489）

沿用 `file registered fx5u migrate-fb-layout-preflight/migrate-fb-layout`。并行 ST PRG 只列一次，`instances` 列出两个实例，`arrayArgumentsByInstance` 分别指定独立的整数组：`{"fbShort":{"ProbeInput":"aShortInput"},"fbSecond":{"ProbeInput":"aSecondInput"}}`。候选保持两轴及第三轴上下界、同名端口与实际传参。同一调用方清单还列出原长路径的 ST PRG 和两转发 FB。每方向一次事务，编辑器按五张表提交，两条并行实参同一批写入。用 GX 重新分配、保存重开和三路全区间回读验收。

### 两个短路径共用同一局部数组（build490）

继续使用 `file registered fx5u migrate-fb-layout-preflight/migrate-fb-layout`。并行 ST PRG 的 `instances` 列出两个实例，`arrayArgumentsByInstance` 按实例写明同一个实参，例如 `{"fbShort":{"ProbeInput":"aShortInput"},"fbSecond":{"ProbeInput":"aShortInput"}}`。原正文与原生自动 LV 分配都须证明实际共享。提交只改一次共享声明，并同步三个 FB 端口和独立长路径实参。每方向用 GX 重新分配、关闭重开、逐路全区间回读验收。

### 三维 IN_OUT 改型与改界同笔提交（build491）

沿用 `file registered fx5u migrate-fb-layout-preflight/migrate-fb-layout`。在完整 IEC 中设置目标类型与上界，保持维数和下界。沿用按实例核对整数组的原调用清单。单笔提交同时更新 FB 端口、两个转发声明及两个局部实参，两个短路径共用的声明更新一次。调用方核对 ST 实际下标，提交后核对全部声明，再用 GX 重新分配和保存重开回读。

### 三类直接 ST 公开数组组合改型改界（build492）

使用 `file registered fx5u migrate-fb-layout-preflight/migrate-fb-layout`。二维 `VAR_INPUT` 和一维 `VAR_OUTPUT` 支持 WORD／DWORD 变更，二维 `VAR_IN_OUT` 支持 DINT／INT 变更。沿用 `arrayArguments` 分别列出输入实参、双向实参和输出接收数组。完整 IEC 和调用者正文可同笔提交，保留原维数和下界。逐项回读声明后执行 GX 重新分配、保存重开并核对完整分配。


## 已调用 ST FB 的私有标量常量

build667 文件模式支持已核对的两级 ST FB 转发。命令及 JSON 保持原样，返回的 callers 逐项列出定义和各运行根的实例映射。实测两个扫描程序分别经短链和长链调用同一内层 FB。编辑器沿用原生整表入口。

在已登记、保存关闭的普通 ST FB 中，使用 `file registered fx5u fb constant-preflight`，再用相同参数执行 `file registered fx5u fb constant`。传工作区、工程绝对路径、控制器 DLL、登记 SHA、工程 SHA 及关闭参数，再传 `--name`、目录里的 `--object-id` 和 `--fb-file-id`，附 `--definition-file <JSON>`。每批最多 32 项。类型为 build665 的九种标量。实际 RowID 和旧值来自保存档的 `file registered catalog fb` 或 `catalog labels`。

```json
[
  {"operation":"add","name":"cWait","dataType":"TIME","value":"T#250ms","commentZhCn":"等待时间"},
  {"operation":"set","name":"cRetry","dataType":"INT","expectedRowId":9,"expectedValue":"3","value":"4"}
]
```

删除用 `operation: "delete"`，提供类型、旧 RowID、旧字面量。保存程序提到该名称时，CLI 在写入前拒绝。提交后保留返回的备份和事务日志，用新指纹回读，再单独做 GX 重新分配。已验两个直接 ST PRG 实例。

编辑器用 `daily label list --scope local --owner-kind FB --owner <FB> --fb-file <父文件> --clipboard-policy preserve` 取原生整表 SHA，再用相同作用域执行 `daily label patch-preflight` 和 `daily label patch`，传 `--expected-table-sha256` 与 `--definition <JSON>`。新增使用 `{"operation":"add","name":"cWait","fields":{"类":"VAR_CONSTANT","数据类型":"TIME","常数":"T#250ms","Chinese Simplified/简体中文":"等待时间"}}`。改值用 `update` 和「常数」，删除用 `delete`。删除前 CLI 检查目标 ST。整表导入会重建部分内部行和实例 ID，保存后重新取得身份。

### 已调用 FB 的 DINT 和 TIME 标量 VAR_IN_OUT

沿用上述 `retype-fb-inout-preflight/retype-fb-inout` 和 `daily label patch --local-write-route native-type`。`--expected-type` 写保存档当前的 `DINT` 或 `TIME`。在完整 IEC 和调用正文中给出改型后匹配的可写变量。覆盖直接扫描 PRG 的数组元素与外层 FB 各实例的私有标量，两个字都按实际实例核对。正文、声明和地址回读以 GX 重新分配后的关闭档为准。[操作参数](commands.md#已调用-st-fb-的-dint-和-time-双向参数)

build854 加入扫描 PRG 自己的 `DINT`／`TIME` 可写局部标量。同一个 FB 的其他调用可继续使用局部数组元素或外层 FB 私有标量。按当前工程目录及调用点提供完整调用正文，分别核对每处运行实例的双字。

build855 同一双向改型入口已覆盖扫描实例的普通和保持 Global 自动双字实参与嵌套局部标量组合。调用方分别提供匹配 `DINT` 或 `TIME` 的完整实参表达。沿用[完整命令](commands.md#已调用-st-fb-的-dint-和-time-双向参数)，在转换、保存关闭后核对 Global 声明类别、原有自动分配及实例回读。

build856 扩展同一 `DINT ↔ TIME` 双向改型，已用扫描程序的普通与保持 Global 手工 D 双字取证。沿用实际工程、FB 和调用者身份，文件预检核对保存档 CPU 锁存、源标签类别及两字完整区间。编辑器用定点类型输入并逐份写调用正文，保存重开后复核原有手工绑定。

### 私有字符串数组跨族改型

已登记 FX5U 中一至三维私有普通 VAR 可在 STRING 和 WSTRING 之间改型，保留每一轴的上下界。使用完整旧、新声明。已调用 FB 的文件模式须给全准确调用者与实例。原有语义由调用方检查，GX 重新分配可能移动自动 LV。

- 文件模式用 `file registered fx5u local patch-preflight/patch --kind FB --name <名称> --object-id <ID> --callers-file <清单>`， 并提供项目与登记 SHA、控制器、关档确认及 `--definition-file`。候选示例 `[{"operation":"update","name":"aNames","expectedType":"ARRAY [0..2] OF STRING[15]","dataType":"ARRAY [0..2] OF WSTRING[7]"}]`。
- 编辑器模式用 `daily label list --scope local --owner-kind FB --owner <名称> --fb-file <父文件>` 获取当前完整表 SHA。随后用 `daily label patch-preflight/patch --local-write-route native-type --expected-table-sha256 <SHA> --clipboard-policy preserve`，传同一项目、PID、作用域和父文件，提供只改「数据类型」的 `--definition`。候选示例 `[{"operation":"update","name":"aNames","fields":{"数据类型":"ARRAY [0..2] OF WSTRING[7]"}}]`。
- 重新分配并保存关闭后，用 `file registered catalog labels` 核对原行、轴界、注释和目标分配。正文与调用清单另用现有 ST 和目录命令复核。若写入状态不明，先读取实际状态及回执。
