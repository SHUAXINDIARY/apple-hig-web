# 设计原则与各平台

在普通 Web 上按窗口、输入能力及任务情境适配。跨平台规格以项目的目标浏览器和宿主为准。

## Web 实现规则

- **Design principles**。用主任务衡量每项 UI 改动。通过熟悉控件降低学习成本，用明确授权、可见结果、取消与撤销留给用户控制权。让设计适配使用环境，以清楚的状态和稳定的细节体现完成度。 [Design principles](https://developer.apple.com/design/human-interface-guidelines/design-principles)
- **Designing for iOS**。优先处理单手触控、较小可用宽度和系统键盘。重要任务与反馈尽量就近呈现，保留浏览器返回、页面缩放及系统手势。 [Designing for iOS](https://developer.apple.com/design/human-interface-guidelines/designing-for-ios)
- **Designing for iPadOS**。同时支持手指、触控笔、指针与键盘，在分屏和窗口调整中维护选中项、面板和草稿。为宽幅画布提供上下文侧栏，保留通过触控可见的操作入口。 [Designing for iPadOS](https://developer.apple.com/design/human-interface-guidelines/designing-for-ipados)
- **Designing for macOS**。为长时间编辑和多窗口工作提供稳定导航、键盘操作、可调整工作区与明确保存状态。菜单、工具栏和快捷键对同一命令保持一致。 [Designing for macOS](https://developer.apple.com/design/human-interface-guidelines/designing-for-macos)
- **Designing for tvOS**。在远距浏览器或遥控环境放大文字与可见焦点，为方向导航验证相邻项和滚动顺序。无指针时用可见动作替代悬停菜单。 [Designing for tvOS](https://developer.apple.com/design/human-interface-guidelines/designing-for-tvos)
- **Designing for visionOS**。常规网页优先支持舒适窗口中的阅读与操作。明确需要空间体验时，提供主动进入、暂停、退出和二维替代，保留可见目标及多种输入路径。 [Designing for visionOS](https://developer.apple.com/design/human-interface-guidelines/designing-for-visionos)
- **Designing for watchOS**。借鉴抬手即读的优先级，先给关键状态与单步操作，完整编辑留在有足够空间的页面。原生表盘排布与系统能力由 watchOS 处理。 [Designing for watchOS](https://developer.apple.com/design/human-interface-guidelines/designing-for-watchos)
- **Designing for games**。让玩家尽快进入游戏，提供重映射、暂停、可选教学和文字或声音设置。按实际支持校验触控、键鼠及手柄，避开浏览器系统快捷键。 [Designing for games](https://developer.apple.com/design/human-interface-guidelines/designing-for-games)
- **Designing for iPhone Duo**。窗口和姿态变化时基于可用空间重排，保持进度和任务连续。可用的折叠或分段能力须逐环境验证，默认提供单视口布局并避免控件跨越遮挡区。 [Designing for iPhone Duo](https://developer.apple.com/design/human-interface-guidelines/designing-for-iphone-duo)

[Getting started](https://developer.apple.com/design/human-interface-guidelines/getting-started)
