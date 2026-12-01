# 像素游戏制作技能

一组面向像素游戏美术制作与引擎接入的 Agent Skills，以 FrameRonin 为现有素材的拆帧、清理和精灵表整理入口。技能定义放在项目的 `.agents/skills/`，可在本项目对话中按 `$技能名` 指定使用。上游工具、账户和运行环境各自独立，按任务选择即可。

| 当前任务 | 选择技能 | 上游工具 |
|---|---|---|
| 已有视频、GIF、PNG 序列或精灵表，需要拆帧、去底、对齐或重排 | [pixel-frame-processing](.agents/skills/pixel-frame-processing/SKILL.md) | [FrameRonin 网站](https://frameronin.com/) · [源码](https://github.com/systemchester/FrameRonin) |
| 找现成的像素角色素材，或用内置部件在线拼装角色 | [pixel-character-customization](.agents/skills/pixel-character-customization/SKILL.md) | [Universal LPC 像素角色素材库](https://github.com/LiberatedPixelCup/Universal-LPC-Spritesheet-Character-Generator/tree/master/spritesheets) · [在线拼装器](https://liberatedpixelcup.github.io/Universal-LPC-Spritesheet-Character-Generator/) |
| 有角色参考图，需要新动作、新朝向或循环序列帧 | [pixel-sprite-generation](.agents/skills/pixel-sprite-generation/SKILL.md) | [sprite-gen](https://github.com/aldegad/sprite-gen) |
| AI 图像素网格不齐，或需要 16 / 24 / 32 像素级的透明素材 | [pixel-art-normalization](.agents/skills/pixel-art-normalization/SKILL.md) | [TruePixel Studio](https://github.com/orikami048/ai-pixel-art-pipeline) |
| 角色有成套帧，需逐帧校准、绑定音效或调碰撞框 | [pixel-character-tuning](.agents/skills/pixel-character-tuning/SKILL.md) | [XSXB Frame Tuner](https://github.com/sparklecatta-lang/XSXB-Frame-Tuner) |
| 做火焰、冲击、天气、拾取等特效，或给浏览器游戏接入程序化特效 | [pixel-vfx](.agents/skills/pixel-vfx/SKILL.md) | [pixelfx](https://github.com/patch-gg/pixelfx) |
| 制作 Godot 用的角色、地图图块、背景、动画、视频或 3D 素材 | [pixel-godot-art-workflow](.agents/skills/pixel-godot-art-workflow/SKILL.md) | [Scenario Skills](https://github.com/scenario-labs/skills) |
| 让像素精灵响应移动光源 | [pixel-normal-lighting](.agents/skills/pixel-normal-lighting/SKILL.md) | [Sprite Fusion Sprite Normals](https://github.com/Hugo-Dz/spritefusion-sprite-normals) |
| 从 3D 烘焙像素帧，或做 2D 精灵与 3D 场景共存的 HD-2D 样片 | [pixel-hd2d](.agents/skills/pixel-hd2d/SKILL.md) | [Ink Studio](https://github.com/siliconjungle/shapeshift-labs-ink-studio) |
| 做纸娃娃、骨骼附件、装备插槽或 3D 转像素换装 | [pixel-character-customization](.agents/skills/pixel-character-customization/SKILL.md) | [Rigby2D（骨骼路线）](https://github.com/jaisurya-dev-art/rigby2d) |

常见组合是用 sprite-gen 生成动作，用 FrameRonin 整理帧，再用 Frame Tuner 校准到游戏里。如果原图只是看起来像像素画，先用 TruePixel 验证目标网格和轮廓。换装项目先选路线并定好分层、锚点和时间轴，再批量生产素材。

- **Universal LPC 内置大量现成的像素角色素材。** `spritesheets/` 提供身体、头发、服装、护甲、武器等 PNG 部件，许多部件带有现成的多朝向动作帧。可以直接从素材目录选取部件做纸娃娃换装，也可以用在线拼装器组合外观并导出合成精灵表。使用时按所选部件核对许可并保留署名。[素材目录](https://github.com/LiberatedPixelCup/Universal-LPC-Spritesheet-Character-Generator/tree/master/spritesheets) · [Universal LPC 流程](.agents/skills/pixel-character-customization/references/universal-lpc.md)
- 有可拆分的美术并希望复用动作时，用 Rigby2D 绑定骨架。实时换皮肤走骨骼 runtime，固定外观可烘焙为像素帧。角色镜头、口型与多人编排可用 Film 或 Scenes。[Rigby2D 流程](.agents/skills/pixel-character-customization/references/rigby2d.md)
