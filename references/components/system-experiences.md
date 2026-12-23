# 系统体验

Apple 系统入口依对应原生宿主提供。Web 可落地部分聚焦于功能入口、信息层级和状态的可达性。

## Web 实现规则

- **App Shortcuts**。把高频任务做成可访问的深链接，尊重登录与确认流程。Apple 系统 App Shortcuts 由原生集成实现，网页可在导航或安装入口暴露自有快捷方式。 [App Shortcuts](https://developer.apple.com/design/human-interface-guidelines/app-shortcuts)
- **Complications**。借鉴小面积展示中的及时性，密集面板优先呈现一个关键状态及更新时间，点击到相关详情。watchOS 表盘入口由原生能力提供。 [Complications](https://developer.apple.com/design/human-interface-guidelines/complications)
- **Controls**。对即时命令提供清楚的动作、等待和结果，对二态设置同步当前状态。系统控制中心、锁屏和硬件入口通过平台集成处理。 [Controls](https://developer.apple.com/design/human-interface-guidelines/controls)
- **Live Activities**。持续任务提供一目了然的阶段、更新时间、完成或失败。Web 可在站内同时提供紧凑视图与详情，ActivityKit 的系统展示依赖原生应用。 [Live Activities](https://developer.apple.com/design/human-interface-guidelines/live-activities)
- **Notifications**。在标题和正文中仅保留及时且必须的内容，提供清楚动作与关闭。保护锁屏和共享设备上的敏感信息，浏览器通知不可用时保留站内入口。 [Notifications](https://developer.apple.com/design/human-interface-guidelines/notifications)
- **Snippets**。把简短反馈和必要的确认放在命令当前上下文，提示完成结果或下一步。语音和原生快捷指令的系统呈现依宿主提供。 [Snippets](https://developer.apple.com/design/human-interface-guidelines/snippets)
- **Status bars**。尊重系统状态区和安全区。可安装体验按支持选择主题色，Web 自有状态区用于展示保存、同步或连接等产品状态。 [Status bars](https://developer.apple.com/design/human-interface-guidelines/status-bars)
- **Top Shelf**。面向远距浏览时用精选内容、稳定焦点和清楚标题引导进入任务。Apple TV 首页 Top Shelf 取决于原生集成。 [Top Shelf](https://developer.apple.com/design/human-interface-guidelines/top-shelf)
- **Watch faces**。小屏概要按用户任务优先呈现少量实时信息，保证时间单位、更新状态和可读性。表盘选择、共享与布局由 watchOS 承接。 [Watch faces](https://developer.apple.com/design/human-interface-guidelines/watch-faces)
- **Widgets**。为小尺寸的信息面板选一个主要用途，给出过期或未配置状态并深链到详情。系统 WidgetKit 由原生宿主实现，浏览器内信息卡采用网页组件。 [Widgets](https://developer.apple.com/design/human-interface-guidelines/widgets)

[System experiences](https://developer.apple.com/design/human-interface-guidelines/system-experiences)
