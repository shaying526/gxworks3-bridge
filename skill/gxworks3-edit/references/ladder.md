# FX5U ladder programs · FX5U 梯形图

Build 1647. Use a registered, closed copy and a matching local GX Works3 controller. Keep a recovery copy. Never use a connected PLC for these checks.

1. Use `file registered ld list` and `file registered ld read` with the registration and project SHA-256 values. Verify kind, name and object ID.
2. Keep the original `editablePlan`. To restore selected rungs, supply `restoreRungs.reference` with that entire exported object, `indices` with distinct increasing zero-based indices, and `expectedChanges` with the positive number of actual differences. All rung IDs and their order must match. Do not mix this operation with other edits.
3. Review `file registered ld preflight` before `file registered ld apply`. Use the same plan and unchanged project fingerprint. The JSON limit is 262144 bytes. After offline conversion, save and reopen in GX Works3. Read the project again and compare both selected and untouched logic.

仅在已登记、已关闭的独立副本上操作，保留恢复档。通过 `file registered ld list` 和 `file registered ld read` 核对工程与登记指纹、对象类型、名称、ID。将参考版本的完整 `editablePlan` 填入 `restoreRungs.reference`，用 `indices` 指定递增且不重复的零基索引，`expectedChanges` 填实际有差异的梯级数（正整数）。所有梯级 ID 和顺序须一致。选中但未变化的梯级会跳过，不与其他编辑混用。

可附最终条件、输出、注释、FB 接线、调用次数、共享及索引写入检查。预期清单必须反映选段恢复后的整体状态。索引检查统计可能相交的绑定，不推断实际运行值。先预检再写入，输入上限 262144 字节。写入成功后须离线转换、保存重开并核对目标和非目标内容。未验证真实 PLC 或 Windows 11。

[Registration / 副本登记](registered.md) · [Validation / 证据范围](../../../VALIDATION.json)
