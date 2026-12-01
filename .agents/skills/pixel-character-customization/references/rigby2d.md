# Rigby2D 骨骼动画与引擎交付

Rigby2D 适合绑定分层美术、制作可复用动作与换装皮肤，也可用场景和 Film 工作区制作多人分镜、摄像机动画、音频和口型。现有的逐帧像素画可继续走纸娃娃路线。如果从 LPC 转用骨骼路线，先把逐帧部件整理成各关节可独立运动的静态肢体图层，补齐被遮挡的关节区域，再制作骨架。

1. 按肢体准备分层 PSD、Aseprite、分层 SVG 或独立 PNG，并区分左右、关节重叠与默认姿势。对适合 AutoRig 的分层文件试自动绑定，逐项核对骨骼枢轴、权重、IK 和绘制顺序。把同一位置的替换件放在同一插槽，用皮肤组织成套外观。像素素材选 `Nearest`，在目标原生尺寸检查旋转、变形和接缝，必要时用刚性附件或手调关键姿势保住轮廓。
2. 若迁移 Spine 或 DragonBones，保留原工程，从目标版本支持的导出文件试导入一个代表角色。Spine 可先用迁移检查器核对骨架版本与部分支持的特性。对照原动画和目标引擎实际播放，核对约束、皮肤切换、裁切、事件和绘制顺序，再决定能否替换现有管线。编辑源保存为 `.rigby`。
3. 需要运行时换皮肤、插槽或混合动作时，按目标 runtime 选择骨架 JSON 或 `.skel`，连同 `.atlas` 和所有图集页一起交付。Godot 可在上游支持的 4.3+ 项目试用 `RigbySkeleton2D`。验收一个循环和一个有换件或事件的单次动作，核对项目中的缩放、贴图过滤、排序及实际接线。
4. 只需要像素序列帧时，导出透明 PNG 帧或带元数据的精灵表。固定采样尺寸、FPS、动作原点和帧边界，再用 FrameRonin 核对布局或用 Frame Tuner 调动作节奏。烘焙结果对应导出时选定的外观，需要多个固定外观时分别导出。多人场景、影片或口型任务可另用 Scenes 或 Film，按交付目标检验场景 runtime、透明 PNG 序列或视频。脚本化任务可按需查看 CLI、Python 或 MCP 文档。

Rigby2D 源码采用 MIT 或 Apache-2.0 双许可，示例美术与品牌另有条款。使用示例资源时单独核对其许可。

[Rigby2D 源码与许可](https://github.com/jaisurya-dev-art/rigby2d) · [导入美术](https://rigby2d.com/docs/importing-art.html) · [Spine 迁移](https://rigby2d.com/docs/migrating-from-spine.html) · [DragonBones 迁移](https://rigby2d.com/docs/migrating-from-dragonbones.html) · [导出格式](https://rigby2d.com/docs/export.html) · [Godot Runtime](https://github.com/jaisurya-dev-art/rigby2d/blob/develop/runtimes/godot/addons/rigby2d/README.md)
