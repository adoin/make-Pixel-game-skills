# 像素游戏制作技能

一组面向像素游戏美术制作与引擎接入的 Agent Skills，以 FrameRonin 为现有素材的拆帧、清理和精灵表整理入口。技能定义放在项目的 `.agents/skills/`，可在本项目对话中按 `$技能名` 指定使用。上游工具、账户和运行环境各自独立，按任务选择即可。

| 当前任务 | 选择技能 | 上游工具 |
|---|---|---|
| 已有视频、GIF、PNG 序列或精灵表，需要拆帧、去底、对齐或重排 | [pixel-frame-processing](.agents/skills/pixel-frame-processing/SKILL.md) | [FrameRonin 网站](https://frameronin.com/) · [源码](https://github.com/systemchester/FrameRonin) |
| 有角色参考图，需要新动作、新朝向或循环序列帧 | [pixel-sprite-generation](.agents/skills/pixel-sprite-generation/SKILL.md) | [sprite-gen](https://github.com/aldegad/sprite-gen) |
| AI 图像素网格不齐，或需要 16 / 24 / 32 像素级的透明素材 | [pixel-art-normalization](.agents/skills/pixel-art-normalization/SKILL.md) | [TruePixel Studio](https://github.com/orikami048/ai-pixel-art-pipeline) |
| 角色有成套帧，需逐帧校准、绑定音效或调碰撞框 | [pixel-character-tuning](.agents/skills/pixel-character-tuning/SKILL.md) | [XSXB Frame Tuner](https://github.com/sparklecatta-lang/XSXB-Frame-Tuner) |
| 做火焰、冲击、天气、拾取等特效，或给浏览器游戏接入程序化特效 | [pixel-vfx](.agents/skills/pixel-vfx/SKILL.md) | [pixelfx](https://github.com/patch-gg/pixelfx) |
| 制作 Godot 用的角色、地图图块、背景、动画、视频或 3D 素材 | [pixel-godot-art-workflow](.agents/skills/pixel-godot-art-workflow/SKILL.md) | [Scenario Skills](https://github.com/scenario-labs/skills) |
| 让像素精灵响应移动光源 | [pixel-normal-lighting](.agents/skills/pixel-normal-lighting/SKILL.md) | [Sprite Fusion Sprite Normals](https://github.com/Hugo-Dz/spritefusion-sprite-normals) |
| 从 3D 烘焙像素帧，或做 2D 精灵与 3D 场景共存的 HD-2D 样片 | [pixel-hd2d](.agents/skills/pixel-hd2d/SKILL.md) | [Ink Studio](https://github.com/siliconjungle/shapeshift-labs-ink-studio) |
| 选择或实现纸娃娃、骨骼附件、装备插槽、3D 转像素换装 | [pixel-character-customization](.agents/skills/pixel-character-customization/SKILL.md) | 按项目引擎和资产类型选择 |

常见组合是用 sprite-gen 生成动作，用 FrameRonin 整理帧，再用 Frame Tuner 校准到游戏里。如果原图只是看起来像像素画，先用 TruePixel 验证目标网格和轮廓。换装项目先选路线并定好分层、锚点和时间轴，再批量生产素材。
