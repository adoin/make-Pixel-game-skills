---
name: pixel-sprite-generation
description: 使用 sprite-gen 从角色参考图生成像素角色的动作、朝向和序列帧，选择图集或视频转动画流程，并检查动作循环、锚点和透明输出。
---

# 用 sprite-gen 生成角色动作

先锁定参考图、镜头视角、像素尺寸、脚底锚点和动作表。每条动作记录朝向与循环或单次播放。独侧护甲、单手武器等需要保持左右关系的元素要单列。先生成一个动作和一个方向，以游戏尺寸通过后再扩展。

- **图集路线**适合需要动作行、朝向和引擎切片信息的任务。按上游 quickstart 在独立 Python 虚拟环境安装。使用 `prepare`、`gen` 或 `gen-set`、`extract`、`compose-atlas`。交付 `sprite-sheet-alpha.png` 和包含 `frame_layout` 的 `manifest.json`，由引擎按帧矩形、FPS 和循环标志读取。
- **视频路线**适合需要从连续运动提取姿势的任务。按当前上游视频文档选择 `video-canvas`、`video`、`video-frames` 和 `video-loop`。走路、跑步检查触地、步态周期和接缝，单次动作检查起势、动作点和收势。步态样片可能过不了验收，保留需重做的动作及问题帧。
- 镜像前逐方向检查左右手、标记和配件。需要原生另一侧姿势时按上游 `--facing`、`--handed` 说明单独生成。复查全套输出的透明边缘、角色比例和脚底漂移，播放 GIF 或引擎预览后交付。

调用生成前确认可用 provider、参考资产和计费路径。LPC 风格和动作覆盖符合需求时，可先用 [Universal LPC 拼装现成角色](../pixel-character-customization/references/universal-lpc.md)。已有可绑定的分层立绘且希望精确控制动作时，参考 [Rigby2D 骨骼与烘焙流程](../pixel-character-customization/references/rigby2d.md)。已有合适的视频且只需拆帧、抠图或排表时，走 FrameRonin。

[sprite-gen 快速开始](https://github.com/aldegad/sprite-gen#quickstart) · [视频动作流程](https://github.com/aldegad/sprite-gen/blob/main/docs/video-pipeline.md)
