# FX5U ladder programs · FX5U 梯形图

Build 1744. Use a registered, closed copy and a matching local GX Works3 controller. Keep a recovery copy. Never use a connected PLC for these checks.

1. Use `file registered ld list` and `file registered ld read` with the registration and project SHA-256 values. Verify kind, name and object ID.
2. Keep the original `editablePlan`. To restore selected rungs, supply `restoreRungs.reference` with that entire exported object, `indices` with distinct increasing zero-based indices, and `expectedChanges` with the positive number of actual differences. All rung IDs and their order must match. Do not mix this operation with other edits.
3. Review `file registered ld preflight` before `file registered ld apply`. Use the same plan and unchanged project fingerprint. The JSON limit is 262144 bytes. After offline conversion, save and reopen in GX Works3. Read the project again and compare both selected and untouched logic.

仅在已登记、已关闭的独立副本上操作，保留恢复档。通过 `file registered ld list` 和 `file registered ld read` 核对工程与登记指纹、对象类型、名称、ID。将参考版本的完整 `editablePlan` 填入 `restoreRungs.reference`，用 `indices` 指定递增且不重复的零基索引，`expectedChanges` 填实际有差异的梯级数（正整数）。所有梯级 ID 和顺序须一致。选中但未变化的梯级会跳过，不与其他编辑混用。

可附最终条件、输出、注释、FB 接线、调用次数、共享及索引写入检查。预期清单必须反映选段恢复后的整体状态。索引检查统计可能相交的绑定，不推断实际运行值。先预检再写入，输入上限 262144 字节。写入成功后须离线转换、保存重开并核对目标和非目标内容。未验证真实 PLC 或 Windows 11。

[Registration / 副本登记](registered.md) · [Validation / 证据范围](../../../VALIDATION.json)

## Build 1744 · Branches, FB calls and diagnostics

Use the read result to identify each rung. For parallel input branches, set prependConditions.moveBranch to [stage, from, to] using zero-based indices. Specify the original expectedPrefix, expectedBranchSizes and expectedFirst. Use an empty conditions array. Include expectedNote on annotated prefix conditions. Count a comparison once and omit padding wires.

For a repeated FB instance, scope fbPinReplacements to the intended rungIds. Confirm definition, instance, direction, pin, from, to and expectedCount. Set requireNoFbPeerOverlaps to true for strict direct D-word review. Read back with --check-fb-peers true. Check skipped, unlistedLdPrograms and excludedPrograms. Review ST and indirect writes separately.

在已登记副本中用 file registered ld read 核对实际梯级。并联输入调序时，在 prependConditions 条目填写 moveBranch、expectedPrefix、expectedBranchSizes 和 expectedFirst，conditions 填空数组。例 [0,1,0] 将第一段第二路移至首行。按原顺序填写条件及 expectedNote，每个比较计一次，补线不计。

同一 FB 实例多次调用时，用 fbPinReplacements 的 rungIds 限定目标，逐项核对实例、定义、方向、引脚、原值、新值及命中次数。顶层 requireNoFbPeerOverlaps 设为 true 可严格复核直接 D 字写入。回读加 --check-fb-peers true，核对未读取、未列出及排除的程序，另查 ST 和间接写入。

Use doctor --diagnostics conversion-runtime to check local dependencies. In an isolated session, editor background conversion-status --stop-on-empty true can return BackgroundConversionStatusUnavailable early. Empty output never establishes zero errors. Verify the saved archive with file registered catalog conversion --require-reallocation true and compare again after reopening.

后台仅用独立窗口站和隔离剪贴板。空列表提前结束时仍须核查保存归档，不得据此判为零错误或再次提交转换。保存异常后先用 file registered ld save-review 对照备份、当前磁盘和候选计划，确认实际落盘内容后再决定是否恢复。
