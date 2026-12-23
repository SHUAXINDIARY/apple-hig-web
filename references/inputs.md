# 输入方式

按运行时输入能力提供增强，允许操作过程中切换设备。核心路径始终可由目标环境中的可访问输入完成。

## Web 实现规则

- **Action button**。系统硬件按钮由设备或宿主分配。Web 体验可提供用户可达的一键主操作和可发现的快捷入口，在所有输入方式下说明执行结果。 [Action button](https://developer.apple.com/design/human-interface-guidelines/action-button)
- **Apple Pencil and Scribble**。需要绘制时以 Pointer Events 区分触笔及压感，保留鼠标、触控或可访问的编辑替代。文本优先使用原生控件以承接系统书写输入。 [Apple Pencil and Scribble](https://developer.apple.com/design/human-interface-guidelines/apple-pencil-and-scribble)
- **Camera Control**。网页拍摄在用户动作后请求摄像头，呈现取景、拍摄、确认及权限失败状态。同时允许选用已有文件，硬件 Camera Control 行为依赖系统。 [Camera Control](https://developer.apple.com/design/human-interface-guidelines/camera-control)
- **Digital Crown**。借鉴连续调节与焦点反馈，用原生滚动、滑块或增减按钮承接 Web 操作。展示当前值并保留键盘和触控路径。 [Digital Crown](https://developer.apple.com/design/human-interface-guidelines/digital-crown)
- **Eyes**。将注视兼容性依托浏览器或辅助技术的标准交互。目标清晰、间距充足，敏感动作需要明确激活；空间项目提供实测的替代输入。 [Eyes](https://developer.apple.com/design/human-interface-guidelines/eyes)
- **Focus and selection**。焦点表示下一次键盘动作的目标，选中表示产品状态。用不同线索呈现两者。依组件模式管理方向键和 Tab，关闭浮层后恢复到触发点或合理后继。 [Focus and selection](https://developer.apple.com/design/human-interface-guidelines/focus-and-selection)
- **Game controls**。显示当前设备对应的操作提示，支持适用的重映射。处理手柄断开、页面失焦和暂停，并提供键盘或触摸路径。验证 Gamepad 能力及连接行为。 [Game controls](https://developer.apple.com/design/human-interface-guidelines/game-controls)
- **Gestures**。沿用浏览器滚动、捏合和触控惯例，为多指、路径、长按和滑动操作提供可见替代。合理限定 touch-action，处理指针取消和手势中断。 [Gestures](https://developer.apple.com/design/human-interface-guidelines/gestures)
- **Gyroscope and accelerometer**。只在任务相关且用户理解用途时请求运动数据。识别拒绝、不支持及暂停，提供按钮或键盘完成同一任务，并可关闭运动触发。 [Gyroscope and accelerometer](https://developer.apple.com/design/human-interface-guidelines/gyro-and-accelerometer)
- **Keyboards**。保证完整路径的键盘操作。使用语义控件和自然 Tab 序，按模式提供方向键与 Escape。保留浏览器快捷键和原生编辑，单字符快捷键符合 WCAG 的关闭、重映射或焦点限制条件。 [Keyboards](https://developer.apple.com/design/human-interface-guidelines/keyboards)
- **Nearby interactions**。明确谁与什么设备可以连接或共享，允许主动发现、确认和停止。近距硬件依赖特定平台；可提供可撤销的链接或代码作为普通网页入口。 [Nearby interactions](https://developer.apple.com/design/human-interface-guidelines/nearby-interactions)
- **Pointing devices**。点击、焦点和触控均能发现核心动作。悬停作为提示增强，触屏无需悬停完成任务。按实际位置设置光标，避免替换系统鼠标行为。 [Pointing devices](https://developer.apple.com/design/human-interface-guidelines/pointing-devices)
- **Remotes**。远距体验按目标遥控器实测方向键、确认、返回和退出。保证焦点可见、方向直观、当前项自动滚入，并为浏览器键盘和其他输入保留通路。 [Remotes](https://developer.apple.com/design/human-interface-guidelines/remotes)

[Inputs](https://developer.apple.com/design/human-interface-guidelines/inputs)
