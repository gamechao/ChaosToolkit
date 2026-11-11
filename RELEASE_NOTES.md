# ChaosToolkit v1.3.2

- 批量安装时列出未通过检查的 MOD 和原因，可跳过这些项目并继续安装其余 MOD，也可取消整批。重新处理失败的已安装项目保留当前安装。
- 游戏热更后批量更新 MOD 时，贴图容量适配提供前后对照。可确认使用整图重编码候选、跳过该 MOD，或取消整批。适配后仍超限的项目会列出原因。
- 批量导入成功后直接切到「我的 MOD」，通过状态栏显示导入结果。导入失败时仍会列出失败的制作包及原因。

- Batch installation lists failed MODs and their reasons. Skip them and install the remaining MODs, or cancel the batch. A failed rebuild preserves the currently installed version.
- Post-update MOD reinstallation offers before-and-after texture previews. Approve the full-texture re-encode, skip that MOD, or cancel the batch. MODs that still exceed capacity are listed with their reasons.
- Successful batch imports switch to My MODs and report the count in the status bar. Import failures still show per-package details.
