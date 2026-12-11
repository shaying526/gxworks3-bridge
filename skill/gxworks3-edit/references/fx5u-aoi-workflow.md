# FX5U AOI 标签、结构体和 GX 转换

适用 build40、GX Works3 1.128J 与已登记 FX5U AOI 副本。用 `file registered status` 与 `file registered catalog list` 核对登记 SHA、工程 SHA 和对象 ID。文件写入期间工程须关闭。下列变量分别为配套 CLI、工作区、工程、控制器 DLL、登记 SHA 及当前工程 SHA，路径用绝对路径。

```powershell
$registered = @('--workspace',$work,'--project',$project,'--gx-controller',$controller,
    '--expected-registration-sha256',$registrationSha)
$write = $registered + @('--expected-project-sha256',$projectSha,'--project-closed','true')
& $gx3 file registered fx5u prg append-labels @write --name PRG_AOI --object-id $prgId --definition-file $labelsJson --json
& $gx3 file registered fx5u struct append @write --name ST_AOI_COMM --object-id $structId --definition-file $membersJson --json
& $gx3 file registered fx5u struct order @write --name ST_AOI_COMM --object-id $structId --order-file $bindingTsv --json
& $gx3 file registered catalog labels @registered --kind STRUCT --name ST_AOI_COMM --object-id $structId --json
```

每次写入后先用返回的 SHA 和 `catalog labels` 完整回读，再刷新 `$write`。PRG 追加 JSON 每行提供 `name`、`dataType`、`declarationClass` 和 `comment`。普通 `VAR` 支持 BOOL、INT、DINT、REAL，`VAR_CONSTANT REAL` 另提供字符串 `constant`，如 `"370.0"`。结构体追加 JSON 每行提供 `name`、`dataType: "BOOL"` 和 `comment`。追加与重排支持已知扁平结构及一个直接 Global 实例。重排 TSV 提供「当前GX行」「目标结构体行」「标签名」「数据类型」，每个当前行和目标行须各出现一次。重排保持 RowID 和现有绑定，地址列供调用方在回读时按成员名逐项比对。

已登记 FX5U 结构体的 `rename`、`set-type` 和 `delete` 子命令只执行拒绝诊断，传入 `--member`。错误详情列出保存 ST 中可能引用的程序及原生分配记录。无匹配时仍需其他引用证据。专用旧布局命令的适用范围见 [登记命令](registered.md)。

GX 验收须按实际窗口状态逐步执行。以下命令中 `$gxPid` 是独立副本实际打开的 GX 进程。

```powershell
$gx = @('--workspace',$work,'--project',$project,'--pid',$gxPid,'--registered-copy','true')
& $gx3 editor validation-step @gx --action rebuild --json
& $gx3 editor validation-step @gx --action confirm-rebuild --conversion-mode reallocate --json
# 首层模式只读且未选目标时，在该弹窗内执行以下三步
& $gx3 editor validation-step @gx --action conversion-options --json
& $gx3 editor validation-step @gx --action set-conversion-mode --conversion-mode reallocate --json
& $gx3 editor validation-step @gx --action confirm-rebuild --conversion-mode reallocate --json
# 仅当 status 观察到 GX 的重新分配二次确认时，执行该确认
& $gx3 editor validation-step @gx --action confirm-rebuild --conversion-mode reallocate --json
& $gx3 editor validation-step @gx --action wait-conversion --conversion-mode reallocate --json
```

`wait-conversion` 读取 GX 输出面板的实际模式和错误警告计数。面板隐藏时先在确认转换完成后显示输出。选择模式通过 GX 的转换选项生效，调用方可用 `maintain` 恢复原选项。保存关闭后，以原生 `ConvertData/Progress.txt` 和完整磁盘回读核对本轮结果。

编辑器 `daily label add --scope local` 等待文件提交后的原生替换确认，核对窗口、工程、标签表和候选指纹后才确认。发生部分成功或结果不明时保留原生现场和日志，通过只读检查明确状态后再处理。
