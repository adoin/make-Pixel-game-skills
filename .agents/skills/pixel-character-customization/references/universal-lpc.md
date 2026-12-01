# Universal LPC 角色素材与拼装

Universal LPC 是配有在线拼装器的角色部件库。美术风格、视角和原生尺寸合适时，可从体型、头发、衣甲及武器组合角色，适合 NPC 原型、同风格角色批量变体和逐帧纸娃娃。

1. 先做一个基础角色、两套装备和最复杂的必需动作。检查每件部件在目标体型、朝向和动作的覆盖，以及手、盾、长发和斗篷的前后关系。LPC、ULPC、LPCR、LPCE 的动作和资产覆盖有差异，用预览旁的帧周期与所选部件实图确定顺序。ULPC 常规格为 64×64，某些武器或工具动作使用 128×128 或 192×192。逐个动作核对格子和脚底原点，再用 FrameRonin 切片。
2. 固定外观时，从在线生成器下载合成 PNG 和 Credits CSV 或文本，再用 `Export to Clipboard (JSON)` 把选件配置保存为角色 JSON。将这些文件与动作布局说明一起保存。角色配置 JSON 用来重建外观，引擎切片所需的帧矩形、朝向和时长应按实际导入格式准备。
3. 游戏内实时换装时，从 `spritesheets/` 取得实际使用的部件。对照在线拼装结果，把前后遮挡需要的子层保留下来，按体型、部位、动作和朝向整理图层。一套服装可能用不止一层。保持各层的裁切、坐标与帧序一致，用同一逻辑帧合成，并按项目规定处理缺失动画。
4. 按导出 Credits 与上游 `CREDITS.csv` 核对每项素材的作者、来源和实际可选许可。生成器代码的许可证与每项美术的许可证分别核对。按所选许可保存署名与许可文本，并在分发时提供可发现的鸣谢。计划商用、修改再分发或上带 DRM 的渠道时，按各部件的实际许可确认条件及组合兼容性，优先评估确实提供 CC0 或 OGA-BY 的部件以简化 DRM 场景的选材。

[在线拼装器](https://liberatedpixelcup.github.io/Universal-LPC-Spritesheet-Character-Generator/) · [上游许可与署名说明](https://github.com/LiberatedPixelCup/Universal-LPC-Spritesheet-Character-Generator#licensing-and-attribution-credits) · [部件署名表](https://github.com/LiberatedPixelCup/Universal-LPC-Spritesheet-Character-Generator/blob/master/CREDITS.csv)
