# 三菱原生库 FB 定义预检与回读

build46 已在 FX5U、GX Works3 1.128J 的独立登记副本验证。工程须保存关闭。参数取实际登记、工程状态和库文件。以下 PowerShell 示例使用绝对路径变量。

build49 会激活部件选择并观察库树。当库树持续为空时，命令使用 GX 的「工程 → 库操作 → 登录至库一览 → 库」提交同一条已校验 SHA 的 `.mslm` 路径。GX 按当前 Windows 登录用户保存库列表。仅确认已识别的登记提示和文件对话框。未知弹窗须按实际内容复核后继续。已有可用库树时沿用现有列表。

```powershell
$target = 'MC_Stop_CCLinkIEFBasic_F'
$projectSha = (Get-FileHash -LiteralPath $project -Algorithm SHA256).Hash.ToLowerInvariant()
$librarySha = '0efda0d8981c7c8f7b11e82db90144dc0b51db12fc31dd90f835a3a65b10905e'
$common = @('--workspace',$workspace,'--project',$project,'--gx-controller',$controller,'--name',$target,'--json')
& $gx3 file registered library-fb read @common
& $gx3 file registered library-fb preflight @common --library $library --expected-library-sha256 $librarySha --expected-project-sha256 $projectSha --expected-registration-sha256 $registrationSha
```

登记 SHA 从 `file registered status` 的 `data.registrationSha256` 读取。对于给定 SHA 的三菱 CC-Link IEF Basic 运动库，预检核对库归档与已登记工程的身份。 `source.fbMembershipVerified` 和 `source.dependenciesVerified` 为 false，须由 GX 原生导入对照验证。

- `absent` 表示保存的工程原生注册表中没有该 FB 定义。GX 库列表的可见性由 GX 核对。
- `present_source_unverified` 表示找到一个同名定义。记录对象 ID、厂商类型、版本及可读接口。需要导入时先核实来源，禁止覆盖或重放。
- `ambiguous` 表示存在多个匹配定义。停在预检并报告。

## 显式编辑器导入

在闭合状态下先做上述预检，取当前 SHA 和登记 SHA。目标必须是已用 `daily project copy` 建立、并用 `file project register` 登记的独立副本。用指定的 GX 进程打开该副本，保持无其他未保存编辑。导入时让指定窗口使用前台和鼠标，不使用剪贴板。

```powershell
& $gx3 editor library-fb import @common --pid $gxPid --library $library --expected-project-sha256 $projectSha --expected-registration-sha256 $registrationSha
```

build900 的正式编辑器入口支持同一已验证 SHA 的库中的 `MC_Stop_CCLinkIEFBasic_F`、`MC_Halt_CCLinkIEFBasic_F` 和 `MC_MoveVelocity_CCLinkIEFBasic_F`。示例的 `$target` 每次填写一个准确名称。Bridge 核对输入库的 SHA，按 GX 库树显示名称、分组和 FB 属性定位。GX 控件未提供已登记库文件的路径，命令不能证明该路径与传入文件一致。成功返回 `definition_present_in_editor`，目标为导航树 `FBFILE`，保存与转换由调用方显式执行。证据目录包含保存档备份、`before-drop.json`、`drop-attempt.json` 和成功时的 `after-drop.json`。

在验收工程缺少对应库标签时，GX 导入 `MC_MoveVelocity_CCLinkIEFBasic_F` 会登记其原生方向常量表 `MC_DIRECTION_CCLinkIEFBasic_F`，新增四个无设备地址的库常量。验收样本中原有 `Global`、程序和手工绑定保持。若已有同名依赖，先核对来源与版本，遇到依赖冲突或未知提示时停止。

`editor library-fb prepare-view --view hidden|folded|expanded` 使用相同的副本、库、PID 和指纹参数，用于回归测试的界面准备。常规导入直接运行 `import`。成功输出中的 `partsStart` 记录导入入口观察到的布局。

- `LibraryFbAlreadyPresent` 表示在保存档或工程树发现同名定义，命令在拖放前拒绝。禁止覆盖。
- `partial=true` 表示已尝试拖放但结果未证实。保留工程、提示及日志，核对实际定义后再决定下一步。
- 在 GX 执行全部转换（重新分配）、保存关闭和重开后，再关闭工程并运行 `read`。 `hasNativeProtectionMarker` 表示检测到原生标记，`nativeEncryptedFlag` 是正文自身的原生标志。CLI 返回接口表公开字段和类型码。
