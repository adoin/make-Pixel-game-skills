---
name: pixel-godot-art-workflow
description: 规划和交付面向 Godot 的像素游戏美术，适用于用 Scenario Skills 制作图片、动画、视频和部分 3D 素材，或接入 Universal LPC 角色帧与 Rigby2D 骨骼动画。
---

# 组织 Godot 像素美术生产

从 Godot 项目提取实际要求，包括镜头视角、原生像素尺寸、地图格子、调色板、角色锚点、输出格式和目标版本。先定一张风格参考和一个最小引擎样例。结合当前环境选用上游的对应技能。

| 交付目标 | 上游技能 | 样例验收 |
|---|---|---|
| 角色、道具、图块和背景 | `scenario-game-assets`、`scenario-image`，横版套件用 `scenario-side-view-game-kit` | 同屏风格统一，图块可平铺，视差层可单独使用 |
| GIF 或角色动作帧 | `scenario-sprite-animation` | 帧序、脚底锚点、透明度和循环接缝能在 Godot 中复现 |
| 现成像素角色和装备变体 | [Universal LPC](../pixel-character-customization/references/universal-lpc.md) | `SpriteFrames` 按实际动作格切片，试播各朝向，独立图层换装时同步进度 |
| 可实时换装的骨骼动画，或烘焙后的角色帧 | [Rigby2D](../pixel-character-customization/references/rigby2d.md) | 验证目标版本的骨骼 runtime 和皮肤切换，或将烘焙帧导入 `SpriteFrames` |
| 视频原片或动作参考 | `scenario-video`，需要动作数据时用 `scenario-video-to-motion` | 参考片段镜头稳定，动作边界清楚。动作数据另查骨架兼容性 |
| 3D 道具、场景或角色原型 | `scenario-3d` | 对目标 Godot 版本试导 GLB，检查比例、坐标、材质和动画轨道 |

找不到相应技能或 Scenario MCP 时，查看上游安装入口。实际生成前确认连接、账户、素材可传范围和预计消耗，先试一份。已有视频转帧用 FrameRonin，低点数清理用 TruePixel，Godot 逐帧事件与框体接入用 XSXB Frame Tuner。Godot 专家技能的命令随平台和版本核对，在项目里做一次实际导入和场景预览。交付可编辑源、游戏可导入素材和各自需保留的规格。

[Scenario Skills 目录和安装方式](https://github.com/scenario-labs/skills) · [Godot 专家技能](https://github.com/scenario-labs/skills/tree/main/skills/game-engines/godot)
