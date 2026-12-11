# AOI 独立副本验证

先绑定当前独立副本和 GX 进程。`$cli`、`$workspace`、`$project`、`$dll`、`$library` 和候选文件变量均使用绝对路径。`$gxPid` 为打开该副本的实际 GX PID。`$sha`、`$reg`、`$mainId` 和 `$progId` 用当前 `catalog list` 结果。

```powershell
$scope = @('--workspace',$workspace,'--project',$project,'--json')
$native = $scope + @('--gx-controller',$dll)
$editor = $scope + @('--pid',$gxPid)
& $cli file registered catalog list @native
& $cli editor library-fb import @editor --gx-controller $dll --library $library --name MC_Stop_CCLinkIEFBasic_F --expected-project-sha256 $sha --expected-registration-sha256 $reg
& $cli daily label list @editor --scope local --owner-kind FB --owner FB_AxisBasic
& $cli daily label list @editor --scope local --owner-kind PRG --owner ProgPou
& $cli daily st read @editor --kind FB --name FB_AxisBasic
& $cli daily st read @editor --kind PRG --name ProgPou
```

文件操作需要副本保存关闭，每次提交后使用最新 SHA。

```powershell
& $cli file registered fx5u prg append-labels @native --name ProgPou --object-id $progId --definition-file $appendJson --project-closed true --expected-project-sha256 $sha --expected-registration-sha256 $reg
& $cli file registered fx5u prg add @native --name PRG_AoiTiming --definition-file $declarations --comments-file $comments --code-file $st --execution-target-id $mainId --execution-order 3 --project-closed true --expected-project-sha256 $sha --expected-registration-sha256 $reg
```

在指定 GX 实例中打开副本后，依次运行下列步骤。每一步先读结果再推进。如 GX 仍显示第二层重新分配确认，再执行一次 `confirm-rebuild --conversion-mode reallocate`。只确认实际观察到的对话框。保存重开后再次关闭并运行目录、声明和 ST 回读。

```powershell
$steps = $editor + @('--registered-copy','true')
& $cli editor validation-step @steps --action rebuild
& $cli editor validation-step @steps --action confirm-rebuild --conversion-mode reallocate
& $cli editor validation-step @steps --action wait-conversion --conversion-mode reallocate
& $cli editor validation-step @steps --action save
& $cli editor validation-step @steps --action project-menu
& $cli editor validation-step @steps --action close
& $cli editor validation-step @steps --action open-dialog
& $cli editor validation-step @steps --action open-project
& $cli editor validation-step @steps --action status
```

在支持的构建中，重开后可先用 `--action status-native` 核对 PID、工程路径、窗口和原生弹窗。该动作无 UIA 查询，无转换计数。若 UIA 在命令发送前超时，`EditorValidationUiUnavailable` 附原生状态。若等待转换时原 PID 退出，则返回 `EditorVerificationProcessExited`。`confirm-rebuild` 已发送确认后原进程退出时会返回同一错误及 `partial=true`，退出码为 3。此时从磁盘核对副本，使用新 PID 重新定位，按观察结果决定是否继续。

build197 的 `confirm-rebuild` 和 `cancel-rebuild` 直接核对已观察到的 GX 原生确认框。首层的实际模式必须与参数相符；若选中状态不同，用 `conversion-options` 打开选项，调用 `set-conversion-mode --conversion-mode reallocate` 并核对回执，然后确认。第二层要求重新分配时，先看当前弹窗，再显式选择该模式。确认后的状态不明确时先读 `status-native` 与保存档，避免重复发送确认。

build49 对空库树走 GX 原生登记，详见[厂商库操作](mslm-library-fb.md)。如果 `close` 后 GX 显示「是否保存工程？」，可显式使用 `editor validation-step --action confirm-save-close` 保存并关闭该副本。遇到退出或结果不明时，用 `doctor` 核对进程、磁盘状态和日志，再决定恢复点。

build496 可显式撤回独立登记副本的关闭请求。`editor validation-step --action cancel-close --registered-copy true` 使用当前副本绝对路径和 GX PID，选择原生保存提示的「取消」。成功后返回 `closeCancellation.savedProjectSha256` 和 `projectRemainsOpen`，随后按准确对象回读草稿。若返回 `EditorValidationForegroundUnavailable` 且 `details.session.locked` 或 `disconnected` 为真，须先回到运行 GX 的 Windows 会话并解锁，再核对原弹窗。已在 GX 实测取消、同一工程保持打开及 4,440 字符草稿精确回读。
