---
name: pixel-character-tuning
description: 使用 XSXB Frame Tuner 校准已有的像素角色帧动画，覆盖逐帧偏移和时长、碰撞框、音效和挂件，以及 Godot 项目的运行时同步或 Lite 独立导出。
---

# 用 XSXB Frame Tuner 校准角色

- **Godot 项目接入**适合需要游戏读取框体、逐帧音效或挂件的任务。确认准确的项目根目录、已有绑定与角色 ID。导入 PNG 序列或已有 `SpriteFrames`，同步后检查 `res://xsxb_frame_tuner/` 的变更，并验证实际角色场景与游戏逻辑读取了新数据。现有项目已经接线时复用其运行时入口。
- **Frame Tuner Lite**适合无需改动引擎项目的校准和可移植导出。导入 PNG 序列或 PNG + JSON 精灵表，校准整套角色动作后导出统一画布的 PNG 序列或 Sheet + JSON。Lite 会把附加图层和拖尾合成进主帧。需要独立换装图层时保留分层源素材并单独导出对应层。

优先对齐角色原点和动作级变换，再调个别帧。核对禁用帧、单帧时长、受击框、攻击框和物理碰撞框，验证每个框在预期帧生效。批量导入时核对每组帧数和方向，角色在游戏中应能播放动作、命中目标并正确触发音效。纯素材整理可用 FrameRonin。其他引擎绑定按上游对应说明处理。

[XSXB Frame Tuner 上游文档和原生技能](https://github.com/sparklecatta-lang/XSXB-Frame-Tuner)
