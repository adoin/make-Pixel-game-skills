---
name: pixel-hd2d
description: 设计和验证 3D 转像素帧、低分辨率 3D 或 2D 精灵与 3D 场景混合的 HD-2D 工作流，使用 Ink Studio 做像素化渲染与导出样片。
---

# 做 3D 转像素和 HD-2D 样片

根据最终交付选择渲染位置。先固定原生视口、相机角度、像素密度和光照，做一个角色配一块地面，验证行走、转向和遮挡再扩大场景。

- **离线 3D 转像素**适合需要在 2D 引擎里复用角色的动作、朝向或装备变体。现有蒙皮资产可用 Blender 或 Godot 的正交相机渲染，并锁定画布、角度、取样时刻和脚底投影原点。评估 Ink Studio 时，从一个场景用 `render` 出静帧，`turn` 查多视角、`sheet` 查动作。上游提供像素风格 Gaussian splat 渲染和多种导出方式。示意表先检查标注、透明度和帧布局，再决定用 PNG 序列或图集作为交付。
- **实时混合 HD-2D**适合镜头、场景深度、阴影或 3D 地形参与玩法的任务。原型中让 2D 角色和 3D 环境共用相机视点，检查透明边缘、角色脚底与地面接触、前景遮挡和镜头移动时的采样稳定性。若选用 Ink Studio，将可烘焙背景、道具或光效先作为素材引入。研究 GLB 或实时接入时，用目标引擎单独验证材质、动画、灯光和性能。

在 1× 和目标整数缩放下验收。像素化样片需要核对透视或正交设置、边缘闪烁、锚点漂移、阴影位置和角色可读性。用 FrameRonin 处理离线帧的去背、切片和重排，并保留能复现渲染的场景和相机参数。

[Ink Studio 上游使用与导出说明](https://github.com/siliconjungle/shapeshift-labs-ink-studio) · [资产交换文档](https://github.com/siliconjungle/shapeshift-labs-ink-studio/blob/main/docs/asset-interchange.md)
