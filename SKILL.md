---
name: apple-hig-web
description: 将 Apple Human Interface Guidelines 转成可实现、可验收的 Web UI 规范。用于设计、实现或评审响应式网页、Web App、PWA 和组件库中的布局、配色、排版、无障碍、交互模式和多输入体验，也适用于明确要求 Apple HIG 或 Liquid Glass 风格的 Web 任务。
---

# Apple HIG for Web

从用户关键任务、内容层级和清晰反馈出发。优先沿用现有品牌、设计令牌、组件和浏览器惯例。把 HIG 的产品体验原则落实到 HTML、CSS、浏览器能力和辅助技术，Apple 品牌资产及服务依照相应的官方使用条件。

## 工作方法

1. 识别任务路径、目标用户、设备和输入方式。涉及既有项目时，查看当前入口、组件和状态，沿用能满足需求的实现。
2. 按任务选择下方参考。设计稿或规范标出组件用途、内容层级、状态、断点和输入行为。实现时优先选择语义 HTML 和浏览器原生控件，自定义复杂控件时根据对应的 ARIA APG 模式实现完整键盘行为。
3. 改动设计系统时，按文字、表面、边界、焦点、状态和交互的用途复用语义令牌。为实际会发生的加载、空结果、错误、不可用和成功状态提供清楚的反馈与恢复路径。
4. 验收实际受影响的路径。依据 [验收清单](references/verification.md) 选择窄屏、缩放、主题、键盘、屏幕阅读器和降级场景。评审结果写清复现条件、用户影响、建议修复和对应条款。记录实际验证的浏览器、输入方式及待验证项。

默认用 WCAG 2.2 AA 作为 Web 验收基线，项目已有标准时遵循其目标。移动触控的尺寸采用 CSS px 衡量。Apple 原生点值、Dynamic Type、SF Symbols 和 Liquid Glass 规格用于理解设计意图。浏览器支持和权限以运行时能力、目标环境和官方服务文档为依据。

## 按任务读取

| 任务 | 参考 |
| --- | --- |
| 页面层级、断点、无障碍、图标、色彩、主题、材质、排版、动效和本地化 | [设计基础](references/foundations.md) |
| 手机、平板、桌面、跨屏、远距、空间和游戏的设计取舍 | [设计原则与各平台](references/getting-started.md) |
| 表单流程、反馈与加载、搜索、账户、权限、媒体、拖放、设置和撤销 | [交互模式](references/patterns.md) |
| 选控件或确定组件状态、语义及键盘操作 | [组件导航](references/components.md) |
| 触控、键盘、指针、遥控、传感器和输入替代 | [输入方式](references/inputs.md) |
| Apple Pay、Sign in with Apple、Wallet、AI、地图及平台服务边界 | [技术与服务](references/technologies.md) |
| 设计走查、实现验收、报告复现步骤 | [验收清单](references/verification.md) |
| 查询官方标题、链接或核对覆盖范围 | [Apple HIG 主题索引](references/source-index.md) |
