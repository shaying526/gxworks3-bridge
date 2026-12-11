# 显式已登记副本操作

FX5U 两轴项目使用[原生目录、气缸导入及扫描 PRG](fx5u-aoi.md)。新目录只读入口输出实际父文件、扫描目标、执行顺序和完整声明，不套用旧固定工程 ID。

## V2.00 已验证扩展

V2.00 对应 `gx3-file-direct-preview-20261110-33`，两轴注释候选对应 `gx3-file-direct-preview-20261111-34`。以下入口按具体原生布局判定。先取得当前对象身份和指纹，改型或更名所需的正文修改另用 `file registered st write` 提交。

| 对象与验证范围 | 命令后缀 |
| --- | --- |
| 已证的固定注释、CLI 自建 MAIN PRG 的已分配 INT／DINT／REAL 变量及支持尺寸的 INT 数组主注释 | `comment read\|set\|clear` |
| 固定 `FB_CC` 内部 REAL 行与固定 `Global` 的 DINT／REAL 两行布局 | `label list\|add\|delete\|rename\|set-type`，改型分别为 FB INT↔REAL 和 Global DINT↔REAL |
| `BridgeTimerProof` 的已证内部 DINT Row7 更名及两个已转换布局的 `iRecordCount` Row8 INT↔REAL | `pou label rename` 或 `pou label set-type`，对象 ID `dd1e4f7a7eb2374e`，`--kind FB --class VAR` |
| `BridgeCCType` 三使用方布局中的 DINT Row12 更名、`bMotionShield` Row10 BOOL↔INT | `struct rename-member` 或 `struct middle list\|set-type`，对象 ID `c44f7b686f30418c` |
| `BridgeCCType` 已证三使用方布局的单个 BOOL Row20 | `struct tail list\|add\|delete`，对象 ID `c44f7b686f30418c` |

三使用方尾成员新增提供合法不重名的 `--member` 和 `--data-type BOOL`。GX 转换、保存并关闭后，删除须提供精确的 `--member` 和 `--expected-type BOOL`。删除清理五条实例记录及两条自动分配。调用端先检查 ST 和其他引用。

下文的 build 编号、布局和测试结果对应当时的验收记录。对于同名命令，以上扩展与下方各自的历史布局分别判定。

此前INOUT更名及本批CLI自建对象维护有各自限定样本验收；已交付包的能力和验证以其CLI及VALIDATION.json为准。

build15新增的登记维护不开放未知谱系、对象或格式。创建入口仍沿原固定范围；新维护入口不等于任意登记副本可以创建／删除整对象。既有build13的879项检查及六轮GX结果保留其历史范围，不能替代build15本轮验收。包身份和验收以同包VALIDATION.json及SHA256SUMS.json为准。

build16的固定三表清单保留原生类型码；数组、复合、NULL类型文本或未知附加数据不能仅凭1/4就显示完整BOOL/INT。FB_CC.INPUT已证实的普通输入注释形状仍显示BOOL且受保护，额外未知字段不推广。写入守卫没有因此放宽。

仅用户授权的独立副本；工程在整个命令期间保存关闭且没有其他写者。目标限CLI认可的首份副本或workspace/projects/file-direct下既存副本，业务原件／部署路径不作为目标。登记JSON不是授权令牌；每次还校验来源实际SHA、双方文件身份／链接、原生profile和具体对象。

先用`file registered status`核对projectSha256、registrationSha256、nativeIdentity及当前支持入口。`file project status`仍只报告登记证据，writeAuthorized=false不代表新版显式注册命令不存在。旧inspect的legacy profile和新版目录profile范围不同，不改工程头或登记伪装成旧profile。未知版本／语义或具体对象拒绝时停止。

共同参数是`--workspace <绝对路径> --project <副本绝对路径> --gx-controller <已验DLL> --json`；每次写入还需`--project-closed true --expected-project-sha256 <最新SHA>`，推荐绑定`--expected-registration-sha256 <status返回值>`。来源宜使用明确的冻结快照，避免把正在变化的业务原件当长期登记基线。

```text
file registered status
file registered st list
file registered st read --kind PRG|FB --name <名称> --object-id <ID>
file registered st write --kind PRG|FB --name <名称> --object-id <ID> --code-file <完整UTF-8.st>
file registered label list --owner <owner> --owner-object-id <ID>
file registered label add --owner <owner> --owner-object-id <ID> --name <名称> --data-type BOOL|INT
file registered label delete --owner <owner> --owner-object-id <ID> --name <名称> --expected-type BOOL|INT
file registered label rename --owner <owner> --owner-object-id <ID> --name <旧名> --new-name <新名> --expected-type BOOL|INT
file registered label set-type --owner <owner> --owner-object-id <ID> --name <名称> --expected-type BOOL|INT --data-type BOOL|INT
file registered struct read --name <名称> --object-id <ID>
file registered struct rename-member --name <名称> --object-id <ID> --member <旧名> --new-name <新名> --expected-type BOOL|INT|DINT
```

ST只接受已识别普通单块、未加密数据库及精确对象／镜像；未注册Main草稿不返回可写目标。旧编译输出保留为过时缓存，需显式GX全部转换，not_run不是成功证明。

变量入口只接受旧固定工程谱系和原生锚点、完整registry／镜像／表与缓存合同，以及精确owner／object ID：`FB_CC`（`a399eba8b3458d98`）、`ProgPou`（`4d11259ebb22ded7`）、`Global`（`b9c952fc976a0b7b`）。只维护普通BOOL／INT变量；FB的EN／ENO、INPUT／OUTPUT接口受保护，未知绑定、手动地址、初值及数组拒绝。更名或改类型清除该行已识别的自动分配，删除也清除该行分配，须等待GX重建；不自动修改ST引用。空PRG／Global表首加与末行删除使用既有元数据生命周期，不新建或删除工程变量表对象。三表已完成三轮GX 0错误／0警告及清理，19表和原ST保持；最终范围以同包记录为准。

已验引用结构体更名仅限原生ID及完整实例／分配形状的BOOL／INT成员：BridgeStruct01（9a9ec4c699091cd6）、TrialStruct01（1d84c3b9e89dab8c），以及BridgeCCType（c44f7b686f30418c，严格19成员及FB VAR_IN_OUT实例形状、无设备分配）。BridgeCCType更名及明确ST引用同步后GX全部转换0错误／0警告，保存后19表仅目标名称单元变化，9个STDB仅一处引用变化；实例、关系和分配保持。保持ID、类型、顺序、实例和分配；未开放的类型码只按原始记录保留，不推测语义。AI同步明确ST引用。上述更名入口不支持增删／改型；BridgeCCType尾槽、原成员及中间原槽独立入口另见下文。先准备完整代码，分步命令不是跨对象事务；部分成功时保持关闭，核对新SHA后完成已授权剩余步骤。

build26 的 `DINT` 更名只适用于上述 BridgeCCType 单一 FB VAR_IN_OUT、19 成员、无分配布局。AI 根据实际引用另行更新 ST。已有带分配的 PRG 引用布局仍限 BOOL／INT 更名。

## 限定 INOUT 尾成员（build18）

独立`file registered struct tail`只接受root `2d9835db77c37b6b`、`BridgeCCType`对象`c44f7b686f30418c`和完整已证INOUT形状：原19成员名称／类型、39个定义和使用方实例及唯一INOUT关系必须匹配，无设备分配或未知附加记录。仅一个尾行20；新增时固定自身实例204、使用方实例205必须空闲，碰撞拒绝，不重新分配。调用者须确保尾成员未被ST引用；CLI不分析或级联修改ST。此入口不能修改原19成员，不开放多尾、其他类型、owner或实例形状。尾成员改型仅BOOL与INT双向，同型拒绝；更名与删除须精确匹配旧名和BOOL／INT旧类型。

下面省略共同参数及写入门禁；使用真实读取的对象和最新SHA，`<尾成员名>`为明确合法且不重名的名称：

```text
file registered struct tail list --name BridgeCCType --object-id c44f7b686f30418c
file registered struct tail add --name BridgeCCType --object-id c44f7b686f30418c --member <尾成员名> --data-type BOOL
file registered struct tail rename --name BridgeCCType --object-id c44f7b686f30418c --member <旧尾成员名> --new-name <新尾成员名> --expected-type BOOL|INT
file registered struct tail set-type --name BridgeCCType --object-id c44f7b686f30418c --member <尾成员名> --expected-type BOOL|INT --data-type BOOL|INT
file registered struct tail delete --name BridgeCCType --object-id c44f7b686f30418c --member <尾成员名> --expected-type BOOL|INT
```

真实GX三步种子与各态转换保存档已取得；build17的900项检查及三轮GX结果属于历史。build18的963项相关检查、5次实际尾维护及四轮新CLI／GX0错误／0警告通过，最后BOOL删除使用自带运行时CLI；恢复与完整包状态以最终记录及实际包的帮助和VALIDATION为准。CLI核验已观察缓存成员集合，保留其内容为过时缓存并标记需重建，不自动编译；缓存存在或标志不证明已编译。文件编辑仅在副本保存关闭后执行；第二种前台模式只在已授权时用于GX验证，一次原生种子取证例外不改变日常编辑模式。

## 限定 INOUT 原成员（build19）

独立 `file registered struct original` 仅接受root `2d9835db77c37b6b`、`BridgeCCType` 对象 `c44f7b686f30418c` 及唯一无分配的 `BridgeControlProof.stCC` INOUT完整profile。前18行固定，只有原Row2 `iCMD` 可在限定19行态切换INT／BOOL；Row19仅BOOL，使用原自身实例89与使用方实例118（父99）。所有原行、关联、槽位、schema和未知数据均须符合合同，冲突或不支持即拒绝，不猜新ID、不改为UI编辑。旧tail、read及rename守卫不因新入口放宽。

下面省略共同参数及写入门禁；始终以实际配套CLI帮助和最新身份／SHA为准：

```text
file registered struct original list --name BridgeCCType --object-id c44f7b686f30418c
file registered struct original set-type --name BridgeCCType --object-id c44f7b686f30418c --member iCMD --expected-type INT|BOOL --data-type BOOL|INT
file registered struct original delete --name BridgeCCType --object-id c44f7b686f30418c --member <当前末行名> --expected-type BOOL
file registered struct original add --name BridgeCCType --object-id c44f7b686f30418c --member <新末行名> --data-type BOOL
```

- `set-type` 只支持原Row2 `iCMD` 的INT↔BOOL，必须19行且末行为原 `bHomeArr : BOOL`，原类型须精确匹配；同型拒绝。
- `delete` 只接受Row19 BOOL的精确当前名，可以是 `bHomeArr` 或此槽受支持的替代名；`iCMD` 须为原INT。`add` 只接受精确18行、`iCMD` 为INT且原Row19／实例89、118及所有关联均空闲，新增合法不重名的BOOL并复用原槽。不可推及其他中间行或通用ID分配；Row10另有独立限定入口。
- AI须先读取并分析真实使用方ST、准备完整依赖同步，`iCMD` 与 `bHomeArr` 均已确认被引用；CLI不会级联更新，结果为 `referencesUpdated=false`、编译 `not_run`。多命令并非跨对象事务，声明和正文修改期间始终关闭目标；全部完成并回读后，才在授权范围内统一GX验证。

本批技术测试中，`iCMD` 改BOOL时将 `iCCState := stCC.iCMD;` 换成按该BOOL赋值 `iCCState` 1／0的IF；删除原末行时移除其目标赋值；新增 `BridgeOriginalAdded` 后写入对应目标赋值。这是该技术使用方的测试替换，不自动证明业务语义等价，其他使用方须按实际代码判断。

source19的1128项／14组及4项成功只读路由检查通过（19行和18行各2项）。CLI将 `iCMD` INT→BOOL并同步正文、改回INT后删除 `bHomeArr` 并同步正文、以自包含发布CLI 10.0.14复用原槽新增 `BridgeOriginalAdded` 并同步正文，三轮GX全部转换均0错误／0警告。原18行和原Row2改型的记录构造是推导方案，经这些GX操作验证，并非原生编辑种子。开发工作区的本批规格为 `docs/development/specs/2026-11-08-referenced-original-members.md`；恢复及完整包状态以最终VALIDATION.json为准，配套CLI帮助决定实际可用范围。


## 限定 INOUT 中间原槽（build20）

独立 `file registered struct middle` 仅接受root `2d9835db77c37b6b`、`BridgeCCType` 对象 `c44f7b686f30418c` 和唯一无分配 `BridgeControlProof.stCC` INOUT完整profile。原Row10/RowNo10为 `bMotionShield : BOOL`，自身实例80、使用方子实例109（父99）。其他18行的原名称、类型、RowID／RowNo及实例保持，未知关联、分配、schema或槽冲突拒绝；旧入口守卫不放宽。

以下省略共同参数及写入门禁，使用实际配套CLI帮助及最新SHA：

```text
file registered struct middle list --name BridgeCCType --object-id c44f7b686f30418c
file registered struct middle set-type --name BridgeCCType --object-id c44f7b686f30418c --member bMotionShield --expected-type BOOL|INT --data-type INT|BOOL
file registered struct middle delete --name BridgeCCType --object-id c44f7b686f30418c --member <当前Row10名称> --expected-type BOOL
file registered struct middle add --name BridgeCCType --object-id c44f7b686f30418c --member <合法新名称> --data-type BOOL
```

- 改型仅完整19行且原名 `bMotionShield` 时BOOL↔INT，精确旧类型；INT不能与替代名或缺槽组合。同型拒绝。
- 删除仅Row10的BOOL原名或合法替代名，精确匹配；剩余18行保留原RowID／RowNo，中间缺10。新增只在该精确缺槽、80／109及全部关联空闲时复用原槽加入合法不重名BOOL。这不是完整19行的任意中间插入，不分配未知ID、不重排后续行。
- AI先分析并同步实际使用方ST；CLI不级联，返回 `referencesUpdated=false`、`compilation=not_run`。多命令期间保持关闭并逐次核对最新SHA，完成依赖及回读后才按授权进行GX验证。

source20的1318项／15组与4项成功只读路由（19行、缺10各2）通过；4次middle和3次ST写入后，改INT、恢复BOOL并删 `bMotionShield`、原槽补 `BridgeMiddleAdded` 三轮功能GX全部转换均0错误／0警告并保存关闭。23轮中断后用户重开，24轮验证保存成功，但重开后的输入SHA未能重读，不能据此声称跨重开连续性已验证。缺槽与改型是受限推导并经上述GX验证，不是原生编辑种子；恢复及完整包状态以最终VALIDATION.json为准。

## 标签和成员注释

先读取配套 CLI 帮助并用共同参数绑定独立登记副本。固定身份如下：

```text
file registered comment read --kind STRUCT --name ST_CC --object-id 2cebde61f9d55ce3 --member iCMD --language zh-CN
file registered comment read --kind FB --name FB_CC --object-id a399eba8b3458d98 --member INPUT --language default
```

同一命令支持已转换的 CLI 自建 MAIN ST PRG 中已分配的 INT／DINT／REAL 普通 VAR 标量，以及 build26 起受 mixed 合同支持的一维 INT 数组。用 `file registered st list` 确认 PRG 对象 ID，再明确变量名：

```text
file registered comment read --kind PRG --name <PRG> --object-id <ID> --member <变量名> --language default
```

`set`／`clear` 使用同样身份，另带共同写入门禁及 `--expected-comment-sha256 <读取返回的textSha256>`；`set` 还须 `--comment-file <工作区UTF-8.txt>`，文本非空且非全空白、单行、最多32个UTF-16代码单元。`read` 的 `present`、`text` 和 `textSha256` 区分现有文本与 `absent`；现有文本使用UTF-8 SHA-256，缺记录为小写 `absent`。按最新结果串行写入；旧注释指纹不符即拒绝。

`clear` 删除目标注释单元。重复设置相同文本或清除缺记录返回 `unchanged`。纯注释写入保留 ST、分配及编译状态。mixed 更名、受支持的改型与数组变长保留注释，删除整行会移除该行注释。带注释改为 BOOL 前先显式清除注释。全局标签、其他语言和未知原生记录超出本候选范围。

build476 将 `--language zh-CN` 的单格读设清扩到已登记 FX5U 的普通 ST FB／PRG 标量行，按当前目录对象 ID 定位原生列 16。PRG 范围是普通 VAR，FB 范围是普通 VAR／VAR_INPUT／VAR_OUTPUT。两轴固定入口和既有自建 PRG 读取继续沿用各自门禁。首设传 `--expected-comment-sha256 absent`。FB 的 VAR_INPUT BOOL 和 PRG 的 VAR BOOL 已实测保存重开。

build477 用注释与标签名同值的 FB 和 PRG 验证替换与清除，均使用上次读回的 `textSha256`，保存重开后清除目标返回 `present=false`。 GX 编辑器清空后可保留空字符串原生记录，文件模式清除会删除记录。两种模式重开时表内都显示为空。后续文件写入按 `read` 返回的 `textSha256` 提交。

build34 候选支持 `native128/6bfa4931ccdd0505` 独立登记副本的两轴标签简体中文注释。参数和写入门禁同上，指定 `--language zh-CN`。该路径仅写第 16 列，保留默认语言列。

| `--kind` | `--name` | `--object-id` | `--member` |
| --- | --- | --- | --- |
| FB | FB_AxisBasic | 8ea8bf7944e21d6a | AxisNo、Input、Output、Axis、fbPower、fbHome、fbMoveRelative、fbMoveAbsolute、iBoundAxisNo、iReadyIndex、iReadBase、iCommand、dwPosition |
| PRG | ProgPou | 8af5bce1946506ba | AxisInput、AxisOutput、fbAxis1、fbAxis2 |

build444 支持已登记 FX5U 的 ST PRG 普通标量和用户 ST FB 的普通标量及输入／输出标量注释。新增语言为 `ja`、`en`、`ko`、`zh-TW`、`de`、`it`。使用 `catalog labels` 确认对象 ID 和行身份，先读该语言的 `textSha256`，再用最新工程 SHA 按上述写入门禁提交。读取、写入和清空各自使用同一精确标签名。旧固定合同及简中列继续使用原入口。

```text
file registered comment read --kind FB --name FB_AxisBasic --object-id <目录返回的ID> --member AxisNo --language en
file registered comment set --kind FB --name FB_AxisBasic --object-id <目录返回的ID> --member AxisNo --language en --comment-file <英语注释.txt> --expected-comment-sha256 <上一步的textSha256> --project-closed true --expected-project-sha256 <最新工程SHA>
```

## CLI自建对象维护

下列命令也使用上述共同参数和写入门禁。只接受原固定root/version、FB_CC及ProgPou原生锚点，且对象确定性ID、原生树／镜像、数据库、实例和缓存完整匹配；不是凭登记存在或对象名字授予写权限。

```text
file registered struct member list --name <结构名> --object-id <ID>
file registered struct member add --name <结构名> --object-id <ID> --member <新成员> --data-type BOOL|INT|DINT
file registered struct member delete --name <结构名> --object-id <ID> --member <成员> --expected-type BOOL|INT|DINT
file registered struct member rename --name <结构名> --object-id <ID> --member <旧成员> --new-name <新成员> --expected-type BOOL|INT|DINT
file registered struct member set-type --name <结构名> --object-id <ID> --member <成员> --expected-type BOOL|INT|DINT --data-type BOOL|INT|DINT
file registered pou label list --kind FB|PRG --owner <名称> --owner-object-id <ID>
file registered pou label add --kind FB|PRG --owner <名称> --owner-object-id <ID> --name <新变量> --data-type BOOL|INT|DINT|REAL [--class VAR|VAR_INPUT|VAR_OUTPUT]
file registered pou label delete --kind FB|PRG --owner <名称> --owner-object-id <ID> --name <变量> --expected-type BOOL|INT|DINT|REAL [--class VAR|VAR_INPUT|VAR_OUTPUT]
file registered pou label rename --kind FB|PRG --owner <名称> --owner-object-id <ID> --name <旧变量> --new-name <新变量> --expected-type BOOL|INT|DINT|REAL [--class VAR|VAR_INPUT|VAR_OUTPUT]
file registered pou label set-type --kind FB|PRG --owner <名称> --owner-object-id <ID> --name <变量> --expected-type BOOL|INT|DINT|REAL --data-type BOOL|INT|DINT|REAL [--class VAR|VAR_INPUT|VAR_OUTPUT]
```

结构体只维护CLI自建、无引用、state0简单成员；不能用于BridgeCCType等已引用对象。不能删除最后一个成员；同名更名／同类型修改沿用明确拒绝且不出版。未知附加记录、分配、关联及数组／嵌套均拒绝。

POU标签只维护CLI自建ST FB／MAIN scan PRG，类别默认VAR。PRG VAR的新增、读取、改型、更名、删除支持DINT及build22 REAL；legacy与registered共享核心，REAL限定GX验收完成，REAL与BOOL／DINT互转仅隔离测试。FB仅BOOL／INT，固定三个owner的入口不扩展。FB接口的所有修改／删除／更名须显式class，PRG只接受VAR，EN／ENO受保护；失败转换档和未知布局拒绝。无变化返回unchanged，不提交工程。旧编译布局经核验保留为过时缓存，实际修改标记重建，不自动同步ST引用或执行转换。新入口与旧三个固定owner的`file registered label`分开，不能混用ID参数。

## PRG REAL与单数组（build22候选）

仅固定谱系、CLI自建MAIN PRG的VAR可使用REAL标量；FB及固定三表仍限BOOL／INT。标量入口继续拒绝数组。以下独立登记入口只接受空表或恰好一个无注释INT[0..7]的纯数组表，不支持混合标量、多数组、其他元素类型、变长或多维：

```text
file registered pou array list --kind PRG --owner <名称> --owner-object-id <ID>
file registered pou array add --kind PRG --owner <名称> --owner-object-id <ID> --name <变量> --data-type INT --lower-bound 0 --upper-bound 7
file registered pou array rename --kind PRG --owner <名称> --owner-object-id <ID> --name <旧名> --new-name <新名> --expected-type INT --expected-lower-bound 0 --expected-upper-bound 7
file registered pou array delete --kind PRG --owner <名称> --owner-object-id <ID> --name <变量> --expected-type INT --expected-lower-bound 0 --expected-upper-bound 7
```

各命令使用本节共同workspace、project、控制器参数；写入须最新工程SHA和关闭声明，可选绑定登记SHA。list不接受写入或形状参数。已识别的目标自动分配在更名或删除时清除，由GX重建；不更新ST引用。删除PRG前先清空全部变量表。此限定范围已完成GX验收，实际证据以配套记录为准。

已观察登记ST正文写后PRG／标签／正文标志为0/1/1，严格MAIN守卫会拒绝后续自身或兄弟POU标签入口。先完成本轮全部标签操作，再同步正文并统一GX转换；若已出现该状态，先全部转换、保存关闭并核对结果后继续，不改守卫绕过。此观察不开放其他混合标志或未知形状。

## PRG数组变长与标量混表（build24候选）

新增独立 `file registered pou mixed list|add|rename|set-type|resize|delete`，仅限符合完整对象合同的CLI自建MAIN PRG VAR，类固定VAR，不传 `--class`。共用本页的workspace、project、gx-controller、`--kind PRG --owner <名称> --owner-object-id <ID>`，可选 `--expected-registration-sha256 <SHA>`；写操作还需最新工程SHA和 `--project-closed true`。list不接受写入、行或形状参数。

每次写入提供 `--row-kind scalar|array --name <名称>`。标量add需 `--data-type BOOL|INT|DINT|REAL`；标量其他操作需 `--expected-type BOOL|INT|DINT|REAL`，rename另需 `--new-name <新名>`，set-type另需 `--data-type BOOL|INT|DINT|REAL`。标量不支持resize。

数组add需 `--data-type INT --lower-bound 0 --upper-bound 0|2|3|4|7|15`；数组rename、resize、delete均需 `--expected-type INT --expected-lower-bound 0 --expected-upper-bound 0|2|3|4|7|15`，rename另需 `--new-name <新名>`，resize另需新的 `--lower-bound 0 --upper-bound 0|2|3|4|7|15`。上界选择其一，对应元素数1、3、4、5、8、16；这些长度间可变长。数组不支持set-type，rename和delete不接受新形状；不支持标量／数组互转或数组元素改型。同尺寸、同名或同类型的相应操作返回unchanged，不发布。

最多64个普通行、最多4个数组，可纯标量、纯数组或混表；不支持其他下界、元素类型、多维、初值或手动地址。build26 支持上节定义的标量及数组主注释与 mixed 共存。实际目标的已识别自动分配在变更时仅清除目标自身记录，等待GX重新分配；其他行及其分配保留。AI负责引用、索引、值域和ST同步。先完成全部声明操作，再同步正文；正文写后0/1/1状态使MAIN守卫拒绝标签操作时，先GX全部转换、保存关闭并核对结果。旧标量及build22纯数组入口的守卫保持不变。

本轮限定合同及GX验收已完成；配套CLI帮助和包内VALIDATION.json决定实际能力与验证状态；BOOL／INT／DINT／REAL接口支持的互转只有部分方向经过本轮GX验证，不将结果泛化到全部组合。文件写回或隔离检查不等于GX验证。

## 提交及恢复

本轮验证保留序列化编辑器引用守卫：若GX保存的WindowControl仍指向CLI自建对象，文件入口可能以 `FileDirectUnsupportedRegistry` 拒绝维护。不要改登记或删除引用绕过；在已明确授权的第二模式验证中正常关闭该技术编辑页，再由GX保存关闭，重新读当前文件和对象后继续。本次完整流程已自动完成，不需要用户代点；此说明不授予未获准的前台操作权限。ST镜像窗口恢复标志0／2已有原生证据并限定兼容，其他未知窗口／结构状态仍拒绝。

来源、元数据和目录链在调用期受到保护，暂存回读、备份、日志、末次目标SHA／身份核对后原子替换。最后检查到rename不是CAS，不支持并发目标写入。异常时先读实际结果，不假定所有错误都未提交。

```text
file project recovery-status
file project rebind --source-project <明确来源> --expected-source-sha256 <SHA> --expected-project-sha256 <SHA> --expected-registration-sha256 <旧登记SHA> --project-closed true --gx-controller <DLL>
file project load-snapshot --snapshot-file <明确现有快照> --expected-snapshot-sha256 <SHA> --expected-project-sha256 <SHA> --project-closed true --gx-controller <DLL> [--expected-registration-sha256 <SHA>] [--allow-lineage-change true]
```

recovery-status只读未完成日志及实际状态，不自动回滚。未知／prepared状态拒绝继续，不删日志、改记录或盲重放来绕过。aborted_before_publish是已明确在发布前中止，可重新读取后评估下一步。

rebind只在用户明确重新选择来源／基线时使用，严格绑定旧登记SHA并保留历史，不是普通SHA漂移的自动修复。load-snapshot会替换**整个副本**；仅用于用户明确授权的快照恢复或专项验收，不能在正常编辑中为了通过门禁把目标换成示例工程。跨原生根须显式allow-lineage-change，再显式rebind；profile通过不证明整工程或编译正确。

GX加载、转换、保存关闭仍是另行授权的前台验收。CLI内editor validation-step仍只支持固定首份路径，不能对另一登记副本绕过其保护；`activate-proof-st` 和 `show-output` 仅用于前台验证，不用于正常编辑。Computer Use读取／截图／切页仍报 `0x80070486`，未修复；验收辅助或人工操作不证明它已修复，正常文件编辑不用Computer Use补齐。

### FX5U MAIN 混合 ST 程序移动和删除

用 catalog list 取得当前工程 SHA、登记 SHA、目标对象 ID 和其 execution.targetId。已登记副本保存关闭后，执行 `file registered fx5u prg order --name <PRG> --object-id <ID> --execution-target-id <MAIN-ID> --execution-order <一基位置>`。核对返回的完整执行顺序，再用 GX 重新分配、保存关闭。

build823 候选在同一已登记的执行文件内有已链接程序和多条待转换普通 ST 时，可用原 prg delete-preflight／delete 命令单独撤回一条待转换程序。预检返回 mixed_linked_pending 表示原有链接可保持；调度参数、旧链接顺序、P-code 和 ST 块身份必须同时通过。新范围已在原生留存档内存验证；实际登记事务和 GX 重新分配、保存重开另计。

用 `file registered fx5u prg delete-preflight` 和 `file registered fx5u prg delete`，两条命令均提供 `--name`、`--object-id`、`--execution-target-id`、最新 `--expected-project-sha256`、`--expected-registration-sha256` 与 `--project-closed true`，以及常规工程与控制器参数。该入口支持已转换、待重新分配和新建未转换的普通混合 MAIN ST 程序。要求其它已转换 MAIN 程序及其编译链接归属可核验。预检的 cacheProfile 表明所识别状态。预检返回局部声明、正文 SHA、实例与分配清理数、删除前后顺序及归档范围。提交返回备份、事务日志和新 SHA。手工绑定、未知原生记录和无法核对归属的旧编译链接会拒绝写入。build101 能在已验证的移动未重建状态直接删除。完成后通过 GX 重新分配、保存重开并回读。build789 实测已转换的附加扫描 MAIN1 唯一普通 ST 删除。确认目录中的 MAIN1 ID 及预检的 sole_compiled_additional_scan，再使用同一身份提交。关闭档待 GX 重新分配，MAIN1 调度继续保留，程序清单为空。原扫描 MAIN 和固定删除入口的规则继续适用。build790 在空附加扫描 MAIN1 完成重新分配、保存关闭后，用 `fx5u prg add --execution-target-id <原MAIN1-ID> --execution-order 1` 创建首个普通 ST，照常提供正文、声明、注释、登记 SHA 和最新工程 SHA。写后以同一父文件 ID 回读。

### 普通 Global 双字保址改型（build239）

对已保存关闭、已登记的 FX5U 副本，用 `file registered fx5u global patch-preflight` 预检，再用相同参数执行 `patch`。候选示例为 `[{"operation":"update","name":"BridgeMatrixDWORD","expectedType":"DWORD","dataType":"REAL","expectedAddress":"D954"}]`。当前实测 D954–D955 两字区间保留。命令仍需准确 Global ID、工程 SHA、登记 SHA 和关闭状态。GX 重新分配与保存重开后用 catalog labels 回读。 build240 也实测同一声明从 REAL 改回 DWORD，交换候选中的旧类型和新类型即可，地址仍使用已回读的 D954。 build241 补验 REAL↔DINT 和 DWORD↔DINT。三种类型均为两字布局，仍须按实际身份、引用和完整地址区间预检。

### FX5U Global 多语言单格（build454）

登记副本保存关闭后，先用同一包 `file registered catalog list` 取得种类 GLOBAL、名称 Global 的对象 ID。普通和保持标量的原生注释支持 `zh-CN`、`ja`、`en`、`ko`、`zh-TW`、`de`、`it`。沿用本页登记和写入通用参数。

```text
file registered comment read --kind GLOBAL --name Global --object-id <Global目录ID> --member bRollerManualEnable --language en
file registered comment set --kind GLOBAL --name Global --object-id <Global目录ID> --member bRollerManualEnable --language en --comment-file <UTF-8文本> --expected-comment-sha256 <textSha256或absent> --project-closed true --expected-project-sha256 <最新工程SHA>
file registered comment clear --kind GLOBAL --name Global --object-id <Global目录ID> --member bRollerManualEnable --language en --expected-comment-sha256 <当前textSha256> --project-closed true --expected-project-sha256 <最新工程SHA>
```

写后先用相同读命令核对 `rowId`、`columnId`、`text` 或 `present=false`。独立副本转换、保存、关闭后再回读。该命令只维护原生注释，不改变标签保持类别、手工地址或语言显示。

### FX5U 结构成员多语言单格（build462）

适用已登记 FX5U 的受支持局部使用图，或扁平结构体的单个 Global 实例，包括已验的 `Global.stComm` 手工绑定布局。标量成员支持 `zh-CN`、`ja`、`en`、`ko`、`zh-TW`、`de`、`it`。

```text
file registered comment read --kind STRUCT --name ST_AOI_COMM --object-id <目录中的结构ID> --member dwCaptureNoticeBoardId --language de
file registered comment set --kind STRUCT --name ST_AOI_COMM --object-id <目录中的结构ID> --member dwCaptureNoticeBoardId --language de --comment-file <UTF-8文本> --expected-comment-sha256 <textSha256或absent> --project-closed true --expected-project-sha256 <最新工程SHA>
file registered comment clear --kind STRUCT --name ST_AOI_COMM --object-id <目录中的结构ID> --member dwCaptureNoticeBoardId --language de --expected-comment-sha256 <当前textSha256> --project-closed true --expected-project-sha256 <最新工程SHA>
```

沿用登记副本公共参数，写后读取同一行和语言。GX 保存关闭后再次检查成员顺序、原始地址和目标注释。该路径只写成员注释。结构改型、删除及地址维护继续使用各自命令和验收范围。

### 带多语言注释的局部结构成员维护（build470）

四层局部标量结构沿用 `file registered fx5u struct patch-member-preflight` 和 `patch-member`。例如 `{"operation":"rename","name":"Scale","expectedType":"REAL","newName":"ScaleCommentProbe"}`。更名及改型保留已有的六种隐藏语言原生值，删除随目标声明清除。工程路径、登记 SHA、工程 SHA、结构 ID 和当前类型沿用原门禁。写后先用 `catalog labels` 和 `registered comment read` 回读，再用 GX 转换和保存重开。

### 多个直接使用方共用的结构注释（build471）

沿用 `file registered comment read/set/clear --kind STRUCT`，对象 ID 取结构定义。已验两个普通 Global 根、普通与保持 Global 根以及包含直接局部 PRG 的混合布局。先读注释和最新工程 SHA，再传入当前注释摘要；不存在时用 `absent`。多根范围沿用无手工分配的已核验实例关系。

同样显示为空的注释，原生记录可能存在。针对 GX 编辑器清空后 `present=true` 且 `text=""` 的记录，后续文件命令使用实际返回的 `textSha256`。

### 未实例化与已验证嵌套数组的结构注释（build472）

`file registered comment read/set/clear --kind STRUCT` 使用内层结构定义的目录 ID、准确成员名、明确语言和读取出的注释指纹。已验未实例化扁平结构、局部六层展开及 Global 三维宿主的单 D／单 M／D/M手工分配。保留宿主、定义与每个实例的地址。

### 全自动 Global 数组及带手工地址的双实例注释（build473）

`file registered comment read/set/clear --kind STRUCT` 仍使用定义的对象 ID、精确成员、语言、当前工程和注释摘要。读取及写入前验证原生数组投影或实际直接根及成员关联。已验已转换的全自动三维 Global 数组，以及普通 Global 同类型双实例中一根带手工地址的注释读写。结构更名、改型与绑定命令各自核对写前门禁。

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



### 按真实类型名称重排嵌套结构

build880 在已转换的 FX5U 工程中按目录对象 ID 和原生关系识别实际类型名。使用 `file registered fx5u struct order --order-file <TSV>` 或 `daily structure order-preflight/order --order-file <TSV>`。TSV 列为「当前GX行」「目标结构体行」「标签名」「数据类型」，覆盖完整内层定义。原 D 字组和 M 位组内的成员各自保持相对顺序。过期行序和组内反序在写前拒绝。

已验收外层索引 [4..6]、内层四成员的普通 D/M、仅 D、仅 M 以及共享普通自动实例的保持 D/M、仅 M 布局。按实际目录名称和对象 ID 使用 `file registered fx5u global array-device-read`，核对目标 156 条地址路径和成员身份。存在自动普通实例时，从保存重开档再次核对该实例的 156 条路径。

build881 增补普通和保持型共享类型时的仅 D 保持实例重排。按目录取得同一类型的两个 Global 根，使用 `file registered fx5u global array-device-read` 分别查询。GX 持锁时为保存档读取传入 `--saved-archive true` 和保存档 SHA。待转换保存档对普通自动根返回 `conversionPending: true`，同时保留 156 条上次转换的原生自动地址。对保持根核对 114 条 D 地址和 42 条自动路径。设备组的后续改动仍须等待 GX 重新分配并保存。

### 已绑定命名内层 DINT 的原位更名

build882 以目录身份识别三维内层 DINT 行，实际位置可在重排后改变。已验普通 D/M 及共享普通自动根的保持 D/M。文件用 `file registered fx5u struct patch-member-preflight/patch-member`，输入示例为 `{"operation":"rename","name":"diCounter","expectedType":"DINT","newName":"diNamedSequence"}`。编辑器用 `daily structure rename-member --definition <JSON> --gx-controller <DLL> --clipboard-policy preserve`，候选省略 `operation`。使用准确结构名、登记副本和 GX PID。提交前核对保存源的成员和整实例引用，保存后对每个 Global 根分别回读完整手工与自动地址，执行 GX 重新分配后再保存重开。

### 全自动分配的命名三维内层结构

build883 已验普通根及保持根与普通自动根共享定义的两种 FX5U 原生布局。更名沿用上节 DINT 命令。重排用 `file registered fx5u struct order` 或 `daily structure order-preflight/order`，提供完整 TSV，列为当前GX行、目标结构体行、标签名、数据类型。BOOL 可跨过相邻 DINT，各字成员的相对顺序须一致。使用 GX 已转换保存档，逐根读取 `file registered fx5u global array-device-read`。保存重开后检查数组界限、156 条自动路径及原实例身份。编辑器使用 `--clipboard-policy preserve`。

### 全自动命名三维布局的 DINT 到 REAL 改型

build884 验收了普通全自动根和普通／保持双全自动根共享定义。以实际目录身份核对内层 RowID 2、旧名、原类型和引用。文件模式用 `file registered fx5u struct patch-member-preflight/patch-member`，定义示例为 `{"operation":"retype","name":"diCounter","expectedType":"DINT","dataType":"REAL","preserveBindings":true}`。编辑器用 `daily structure retype-member --definition <JSON> --gx-controller <DLL> --clipboard-policy preserve`，定义省略 `operation`。核对待转换状态时每根保持 120 条自动地址，目标 36 条路径等待分配。GX 重新分配、保存关闭并重开后用 `file registered fx5u global array-device-read` 核对完整路径及原根身份。该命名布局的手工 D/M 改型继续写前拒绝。

### 命名三维双手工组 DINT 到 REAL 保址改型

build885 实测普通及保持 D/M 双手工组。文件模式采用 `file registered fx5u struct patch-member-preflight/patch-member`，候选 `{"operation":"retype","name":"diCounter","expectedType":"DINT","dataType":"REAL","preserveBindings":true}`。编辑器用 `daily structure retype-member --definition <JSON> --gx-controller <DLL> --clipboard-policy preserve`，候选省略 `operation`。使用准确结构定义身份、原类型和 RowID 2，调用前以原存档对照 D/M 首址、偏移及占用。编辑器在同一会话复绑两组并回读，文件一次事务保留地址。GX 重新分配后保存关闭，再用 `file registered fx5u global array-device-read` 逐根核对 156 条手工路径，以及保持布局普通同伴的 156 条自动路径。仅 D、仅 M 仍于写前拒绝。

### 命名三维单手工组 DINT 到 REAL 保址改型

build886 实测普通和保持两类中的仅 D 或仅 M。文件模式采用 `file registered fx5u struct patch-member-preflight/patch-member`，候选 `{"operation":"retype","name":"diCounter","expectedType":"DINT","dataType":"REAL","preserveBindings":true}`。编辑器用 `daily structure retype-member --definition <JSON> --gx-controller <DLL> --clipboard-policy preserve`，候选省略 `operation`。使用准确结构定义身份、原类型和 RowID 2，调用前以原存档对照 D/M 首址、偏移及占用。编辑器在同一会话复绑原手工组并回读，文件一次事务保留地址。GX 重新分配后保存关闭，再用 `file registered fx5u global array-device-read` 逐根核对 156 条路径。仅 D 的 114 条手工和 42 条自动路径保持。仅 M 的 42 条手工和 78 条非目标自动路径保持，36 条目标自动路径由 GX 重建。保持布局另核对普通同伴的整根 156 条自动路径。

### 命名三维全自动布局 REAL 到 DINT 改型

build887 实测普通全自动及保持全自动，保持布局包含普通自动同伴。文件模式用 `file registered fx5u struct patch-member-preflight/patch-member`，候选 `{"operation":"retype","name":"diCounter","expectedType":"REAL","dataType":"DINT","preserveBindings":true}`。编辑器同一对象使用 `daily structure retype-member --definition <JSON> --gx-controller <DLL> --clipboard-policy preserve`，候选省略 `operation`。核对定义和 RowID 2。每根保留 120 条非目标自动路径及原投影身份，36 条目标路径由 GX 重新分配。保存关闭后用 `file registered fx5u global array-device-read` 逐根核对 156 条。build887 的手工组反向改型在写入前拒绝。

### 命名三维手工组 REAL 到 DINT 保址改型

build888 覆盖普通及保持两类的仅 D、仅 M 和 D/M。使用上一节相同命令、候选及 RowID 2 身份。文件模式一次事务保址，编辑器同会话复绑后回读原首址和步长。仅 D 保留 114 条手工及 42 条自动路径，仅 M 保留 42 条手工及 78 条非目标自动路径，GX 重建 36 条目标路径。D/M 保留全部 156 条手工路径。保持布局另核对普通自动同伴的整根 156 条。重新分配、保存关闭和重开后用原生磁盘命令全量回读。

### 命名三维内层 BOOL 与 REAL 相邻换位

build889 在已转换保存的 FX5U 命名三维布局中，支持 BOOL RowID 1 与 REAL RowID 2 相邻换位。普通和保持各已验证全自动、仅 D、仅 M 及 D/M。文件使用 `file registered fx5u struct order --order-file <TSV>`，编辑器使用 `daily structure order-preflight/order --order-file <TSV>` 并核对 PID、工程和登记 SHA，默认保护剪贴板。完整 TSV 列为「当前GX行」「目标结构体行」「标签名」「数据类型」，以保存档回读的完整行序和类型为准。重新分配、保存关闭、重开后用 `file registered fx5u global array-device-read` 核对每根 156 条路径。D、M 组内相对顺序须保持。

### 命名三维内层 REAL 保址更名

build890 为已转换的命名三维内层结构 RowID 2 提供 REAL 原位更名。普通和保持各已验证全自动、仅 D、仅 M 及 D/M。文件模式用 `file registered fx5u struct patch-member-preflight/patch-member`，候选例如 `{"operation":"rename","name":"diCounter","expectedType":"REAL","newName":"rNamedSequence"}`。带上准确结构名称、对象 ID、工程 SHA 和登记 SHA。编辑器模式用 `daily structure rename-member --definition <JSON> --gx-controller <DLL> --clipboard-policy preserve`，沿用同一候选字段并省略 `operation`，指定准确工程及 PID。GX 重新分配并保存关闭，再重开及回读。用 `catalog labels` 核对原行身份，用 `file registered fx5u global array-device-read` 核对每根 156 条路径。每根只有 36 条目标叶的名称改变，地址与占用保持。

### 命名三维内层 DINT 尾成员保址更名

build902 支持已转换的普通自动分配三维内层 DINT 尾成员更名。实测外层 `[4..6]`、内层 `[1..2,5..7,0..1]`，使用方为单一普通 Global 结构数组。第五行须按现有完整定义核对。两种模式均逐项保留 192 条地址及投影身份。

文件模式继续用 `file registered fx5u struct patch-member-preflight` 和 `patch-member`，传关闭副本、准确结构体对象 ID、最新工程 SHA 及登记 SHA。候选例如 `{"operation":"rename","name":"diTailNative","expectedType":"DINT","newName":"diTailRenamed"}`。编辑器用 `daily structure rename-member --definition <JSON> --gx-controller <DLL> --clipboard-policy preserve`，候选去掉 `operation`，指定准确工程、结构名称和 PID。保存、GX 重新分配及重开后，用 `catalog labels` 和 `array-device-read` 验证名称与地址。

build903 补齐保持型 Global 实例已有仅 M 位组、并与一个普通全自动 Global 实例共用定义的布局。两根外层均为 `[4..6]`，M 位组偏置 16。沿用以上两种更名入口。保持样本的目标新名可为 `diTailRetainedRenamed`。保存重开后逐根核对 192 条地址，其中保持根有 42 条原手工 M 地址。另核对两根各 36 条目标路径的名称。

build904 再覆盖保持全自动根和普通全自动同伴共用定义，以及唯一普通 Global 根已有仅 M 位组的两种布局。更名候选可用 `{"operation":"rename","name":"diTailNative","expectedType":"DINT","newName":"diTailLayoutRenamed"}`。普通仅 M 样本的偏置为 16，需保留 42 条手工地址。按各根回读 192 条路径，并核对实际地址、RowID 和投影身份。

build905 支持普通单实例仅有 D 手工组的 DINT 尾成员回读和更名。适用已转换外层 `[4..6]`、内层 `[1..2,5..7,0..1]`、D 组步长 96、每个外层占用 87 个字的已验布局。文件候选可用 `{"operation":"rename","name":"diTailNative","expectedType":"DINT","newName":"diTailDGroupRenamed"}`，编辑器定义省略 `operation`。逐条核对 150 条手工路径覆盖的 261 个字、42 条自动路径和原行／实例身份。文件回读入口仍为 `file registered fx5u global array-device-read`。此处只维护现有分配下的名称，尾成员新增、删除和绑定变更受各自的写前检查约束。

build906 增加普通单实例同时有 D 和 M 手工组的已转换 DINT 尾成员回读与更名。示例候选 `{"operation":"rename","name":"diTailNative","expectedType":"DINT","newName":"diTailDmGroupRenamed"}`。编辑器定义省略 `operation`。从已保存的 D／M 双组存档起步，核对 D 组每元素 87 字和步长 96，以及 M 组每元素 14 位和步长 16。更名并保存重开后核对 150 条 D 路径、261 个占用字、42 条 M 路径和原身份。保留既有组时不重新绑定。

build907 增加保持型仅 D 字组与普通全自动同伴共用定义时的 DINT 尾成员改名和回读。文件候选可用 `{"operation":"rename","name":"diTailNative","expectedType":"DINT","newName":"diTailRetainedDComplete"}`，编辑器定义省略 `operation`。保持实例的 D 组须为已验证的 87 字宽和 96 步长。两种模式均在 GX 保存重开后逐项核对保持实例 150 条 D 路径、42 条自动路径、普通同伴 192 条自动路径及两根的原身份。

build908 增加保持实例有 D／M 双手工组、普通全自动同伴共用定义的尾部 DINT 更名与回读。文件候选可用 `{"operation":"rename","name":"diTailNative","expectedType":"DINT","newName":"diTailRetainedDmComplete"}`，编辑器定义省略 `operation`。从实际已转换存档核对保持组 D 每元素 87 字／步长 96，M 每元素 14 位／步长 16。保存重开逐条核对保持实例的 150 条 D 路径及 42 条 M 路径、普通同伴的 192 条自动路径和原行／实例身份。

### 命名三维内层 REAL 保址删除

build891 在已转换的命名三维布局中支持删除 RowID 2 的 REAL，范围为普通或保持全自动、普通或保持仅 M。文件模式用 `file registered fx5u struct patch-member-preflight/patch-member`，候选为 `{"operation":"delete","name":"diCounter","expectedType":"REAL","preserveBindings":true}`，带上准确对象 ID、工程 SHA 和登记 SHA。编辑器用 `daily structure delete-member --definition <JSON> --gx-controller <DLL> --clipboard-policy preserve`，省略候选中的 `operation` 并指定准确工程和 PID。仅 M 原生删除会清除设备组，CLI 在同一次操作核对原组并恢复 M 首址和步距。待转换每根保留 120 条路径，M 组保留原 42 条手工地址。重新分配并保存关闭后重开，再用 `catalog labels` 和 `file registered fx5u global array-device-read` 核对完整结果。带手工 D 组、已证之外的使用图或存在冲突时，在写入前拒绝。

### 命名三维内层 REAL 保址追加

build892 支持在已转换的命名三维内层尾部追加 REAL。实际验证普通和保持各全自动、仅 M。文件模式用 `file registered fx5u struct append-local-preflight/append-local`，候选例如 `{"name":"rThresholdProbe","dataType":"REAL","commentZhCn":"工具取证","preserveBindings":true}`，带上准确结构名、对象 ID、工程 SHA 和登记 SHA。编辑器用 `daily structure append --definition <JSON> --gx-controller <DLL> --clipboard-policy preserve`，指定准确工程和 PID。仅 M 的原生追加和原组恢复在同一次编辑器操作完成。待转换每根保留 156 条已有地址，36 条新路径尚未分配。GX 重新分配、保存关闭并重开后，用 `catalog labels` 复核原行、目标 REAL 和简中列，用 `file registered fx5u global array-device-read` 核对每根 192 条路径。带 D 手工组的布局写前拒绝。

build910 提供单一普通全自动 Global 结构数组的 DINT 尾成员增删。build911 扩展到普通仅 M，以及保持全自动或保持仅 M 与同类型普通全自动同伴。使用外层 `[4..6]`、内层 `[1..2,5..7,0..1]`、第二行 REAL 的已转换原生布局。候选字段 `allowAutomaticReallocation` 为 `true` 时，向调用方公开原分配和待转换分配。该字段与 `preserveBindings` 互斥。有 D 字手工组或未知关联布局时，写入前拒绝。

- 追加用 `file registered fx5u struct append-local-preflight/append-local`，JSON 为 `{"name":"diTail","dataType":"DINT","commentZhCn":"尾部双字","allowAutomaticReallocation":true}`。
- 删除用 `file registered fx5u struct patch-member-preflight/patch-member`，JSON 为 `{"operation":"delete","name":"diTail","expectedType":"DINT","allowAutomaticReallocation":true}`。同时核对正文中没有该成员引用。
- 编辑器用 `daily structure append` 或 `daily structure delete-member`，传 `--definition`、准确结构名和 PID、`--gx-controller` 和 `--clipboard-policy preserve`。候选 JSON 须位于该工作区的 `experiments/daily-cli`，删除候选省略 `operation`，保留 `expectedType` 和显式允许重分配的字段。
- 两套文件命令均传准确的结构名、对象 ID、登记 SHA 和当前关闭档 SHA。GX 重新分配、保存关闭后，用 `file registered fx5u global array-device-read` 比对每根地址，并用 `catalog labels` 核对目标定义和简中列。样本实测新增和删除时，每根有 72 条既有自动地址在重新分配时变化，调用方在写入前需明确接受该变化。已有 M 位组时，核对原起始地址、偏置和 42 条手工路径。

build912 的 `array-device-preflight/array-device-bind` 和 `daily label array-devices-preflight/array-devices-apply` 增加对已有 DINT 第五行的三维结构数组组绑定。每个外层元素占 87 字或 14 位。D 使用步长 96，M 使用步长 16。每次只提交一组，重新分配、保存关闭后再处理另一组。D 步长 64 在写入前拒绝。普通与保持实例分别校验整段地址和 CPU 锁存，保留其他组和普通同伴。具体提交与验收阶段见同包 `VALIDATION.json`。

以 `array-device-read` 回读的 `change.after.name`、`rowId`、结构对象 ID 和 `declarationClass` 为准。首次绑定 D 时追加 `"expected":{"address":"","wordOffset":0}` 及 `"binding":{"address":"D500","wordOffset":96}`。首次绑定 M 时使用 `expectedBits` 和 `bitBinding`，其字段为 `address` 和 `bitOffset`。D500 为普通验收样本地址，实际地址须从调用方确定的映射读取。预检先核对 36 个尾成员各占两字及完整范围，再提交已核对的候选。build912 已另验两种模式的实际改绑、解绑与保存重开。

build913 可对已取证的四成员和五成员命名三维结构数组显式迁移 D 字组。执行前确认实际设备映射及引用。带 D 组直接增删仍会被拒绝。一次只提交一组，每次提交后执行 GX 重新分配、保存关闭并读取新 SHA。

1. 用分组命令按 `expected` 提交原 D 首址和步长，`binding` 提交 `{"address":"","wordOffset":0}`。已有 M 组保留。
2. 读回 D 组为空后，用上述结构命令和 `allowAutomaticReallocation:true` 增删尾部 DINT。保存关闭后复核成员、注释、实例身份和自动地址。
3. 用分组命令按 `expected` 空地址和步长 0 提交新 D 首址。四成员占 63 字／步长 64，五成员占 87 字／步长 96。预检核对三个完整 D 段、双字第二个字及锁存边界，完成后逐项回读。如某阶段结果不明，先查实际保存档、指纹和事务回执。

```powershell
$file = @('--workspace',$workspace,'--project',$project,'--name',$structName,'--object-id',$structId,
    '--gx-controller',$controller,'--expected-project-sha256',$projectSha,'--expected-registration-sha256',$registrationSha,
    '--definition-file',$candidate,'--project-closed','true','--json')
& $cli file registered fx5u struct append-local-preflight @file
& $cli file registered fx5u struct append-local @file
```

### REAL 尾部追加后的相邻换位

build893 支持在命名三维内层追加 REAL 并重新分配、保存后，原 BOOL RowID 1 与 REAL RowID 2 相邻换位。保留第五行 REAL、简中和各根 192 条地址。普通与保持各验证全自动和仅 M。文件模式使用 `file registered fx5u struct order --order-file <TSV>`，同时指定准确工程、登记和工程 SHA。编辑器使用 `daily structure order-preflight/order --order-file <TSV> --clipboard-policy preserve`，指定正确工程与 PID。TSV 应包含当前所有五行，只有两条目标行的「目标结构体行」互换。保留各地址组内部顺序。用 GX 重新分配、保存关闭、重开后，用 `catalog labels` 与 `array-device-read` 核对新 REAL 及简中、全部地址与实例身份。

### 删除已转换的 REAL 尾成员

build894 支持删除命名三维内层已保存、已转换的第 5 行 REAL。普通或保持、全自动或仅 M 均保留原四行及每根剩余 156 条地址，目标 36 条自动路径删除。

文件模式使用 `file registered fx5u struct patch-member-preflight/patch-member --definition-file <JSON>`，候选含 `operation: delete`、目标 `name`、`expectedType: REAL` 和 `preserveBindings: true`。指定实际工程、登记和工程 SHA、结构名及对象 ID。编辑器使用 `daily structure delete-member --definition <JSON> --clipboard-policy preserve`，候选省略 `operation`。核对实际 GX 窗口与工程，保存关闭后用 `catalog labels` 和 `array-device-read` 回读，再执行 GX 重新分配、保存重开并核对地址。带 D 手工组或有未解决引用的布局在预检阶段拒绝。

### 已转换 REAL 尾成员更名

build895 支持对命名三维内层已保存、已转换的第 5 行 REAL 更名。普通或保持、全自动或仅 M 均核对 192 条原地址。每根更新 36 条目标路径名称，保留定义、实例、简中列和原行 ID。

文件模式使用 `file registered fx5u struct patch-member-preflight/patch-member --definition-file <JSON>`。候选包含 `operation: rename`、原 `name`、`expectedType: REAL` 和 `newName`。指定登记和工程 SHA、结构名及对象 ID。编辑器用 `daily structure rename-member --definition <JSON> --clipboard-policy preserve`，候选省略 `operation`，并指定已核对的 GX PID 和工程。用 GX 重新分配、保存关闭、重开，再用 `catalog labels` 和 `array-device-read` 核对名称和地址。

### DINT 尾成员回读和原生导出续读

build896 的 `file registered fx5u global array-device-read` 支持已核验的普通全自动命名三维结构数组，读取已保存的 DINT 尾成员待转换和 GX 重排后的实际地址。指定登记和工程 SHA、Global 对象 ID、实例行 ID、类型对象 ID 和普通声明类。配合 `catalog labels` 核对尾行 DINT、原位和简中。原生样本有 72 条非目标自动地址重新分配。该布局的保址改型命令在提交前拒绝。

编辑器的结构原生导出在未观察到初始对话框，且准确工程、原生窗口、焦点、剪贴板序号和输出路径仍符合条件时，可重试一次只读导出。编辑本身只提交一次。发现未知弹窗或中途状态不明时保留现场并回读。

### 保持和 M 组的 DINT 尾成员回读

build897 沿用 `file registered fx5u global array-device-read`，覆盖经核验的普通和保持命名三维结构数组，含全自动与仅 M 手工组。四种布局共六个实例根。每根按实际实例和结构类型 ID 用独立定义读取，声明类分别填 `VAR_GLOBAL` 或 `VAR_GLOBAL_RETAIN`。待转换档逐项返回 36 条目标未分配路径。GX 重新分配和保存关闭后，按新 SHA 回读 192 条实际地址，并分别查看自动分配和手工 M 组。保址改型写入门禁沿用 build896，按录入事实处理自动地址重排。
