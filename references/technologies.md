# 技术与服务

选型前确认支持的运行环境、商家与账户资格、用户激活、许可证及品牌资产条件。设计评审须覆盖能力缺失、取消和恢复。

## 按浏览器与服务支持验证

- **AirPlay**。依赖浏览器和系统提供的媒体输出选择。支持时使用官方控件与资产，保持原有播放、音量及字幕操作，断开外部设备后正确恢复。 [AirPlay](https://developer.apple.com/design/human-interface-guidelines/airplay)
- **Apple Pay**。按 Apple 商家及支付渠道文档判断能力和验证要求，使用符合规范的官方按钮及位置。列明费用、金额和订阅条件，处理授权取消、错误和重复提交，并保留其他结账入口。 [Apple Pay](https://developer.apple.com/design/human-interface-guidelines/apple-pay)
- **Maps**。选择目标浏览器支持并获得授权的地图方案。开放位置权限前解释用途，使用地名或地址搜索作后备；地图标注同步到可键盘操作的结果列表。 [Maps](https://developer.apple.com/design/human-interface-guidelines/maps)
- **NFC**。Web NFC 仅在受支持环境和用例启用，明确扫描时机和数据用途并反馈结果。为常见站点通行或链接跳转提供二维码、深链接或手动输入等替代。 [NFC](https://developer.apple.com/design/human-interface-guidelines/nfc)
- **Sign in with Apple**。使用适用的 Apple 按钮和授权流，明确登录行为及数据使用范围，妥善处理邮件中继、重复账户、取消、失败与回到原任务。 [Sign in with Apple](https://developer.apple.com/design/human-interface-guidelines/sign-in-with-apple)
- **Wallet**。提供符合 Apple 资产规范的 Wallet 添加入口及有效凭证，保留浏览器查看或下载选项。展示有效期、地点、更新和失效信息，精简锁屏可能暴露的内容。 [Wallet](https://developer.apple.com/design/human-interface-guidelines/wallet)

## 通用 Web 体验可借鉴的原则

- **Always On**。系统低功耗常显由设备控制。Web 状态面板借鉴低密度与隐私隐藏，妥善处理页面进入后台、数据过期与恢复刷新。 [Always On](https://developer.apple.com/design/human-interface-guidelines/always-on)
- **App Clips**。需要即时入口时设计无需安装的轻任务页，支持可分享的深链接或二维码。使用原生 App Clip 和 App Clip Code 时遵守 Apple 集成和印制要求。 [App Clips](https://developer.apple.com/design/human-interface-guidelines/app-clips)
- **Augmented reality**。提供静态或二维预览，用户主动进入 AR 后再请求必要权限。指导扫描与物体放置，处理丢失定位、退出和不支持，明确尺寸提示与真实环境差异。 [Augmented reality](https://developer.apple.com/design/human-interface-guidelines/augmented-reality)
- **Generative AI**。在相关位置明确 AI 功能、输入使用范围与输出限制。提供发送或发布前审阅、修正和回退，对失败、取消及无结果给出可操作的恢复路径。 [Generative AI](https://developer.apple.com/design/human-interface-guidelines/generative-ai)
- **Live Photos**。网页展示先提供清楚的静态封面。确有动态资源和兼容实现时让用户主动播放，支持暂停，减少动效设置下使用静态版本。 [Live Photos](https://developer.apple.com/design/human-interface-guidelines/live-photos)
- **Machine learning**。标明推荐或判断的依据及使用时机，为低置信和缺失数据提供合理状态。让用户修改、拒绝或撤销预测带来的改动，并核对无模型路径。 [Machine learning](https://developer.apple.com/design/human-interface-guidelines/machine-learning)
- **Photo editing**。网页编辑保留原图和撤销历史，区分预览与导出，说明格式和处理位置。系统 Photos 扩展按原生能力集成。 [Photo editing](https://developer.apple.com/design/human-interface-guidelines/photo-editing)
- **VoiceOver**。保证网页标题、landmark、标签、替代文本与状态可辨。用 Safari + VoiceOver 验证读屏转子、表单、弹层、错误和动态更新，在目标环境补测其他屏幕阅读器。 [VoiceOver](https://developer.apple.com/design/human-interface-guidelines/voiceover)

## 依赖原生宿主或专用服务

- **Apple In-App Purchase**。Apple In-App Purchase 由适用的原生商店集成承接。网站购物流程需要清楚展示价格、续订周期、权益、取消和付款恢复，并保持不同入口的账户权益一致。 [Apple In-App Purchase](https://developer.apple.com/design/human-interface-guidelines/apple-in-app-purchase)
- **CareKit**。CareKit 由原生宿主集成。Web 护理界面可将计划、记录、趋势和联系入口按任务组织，并说明数据来源、授权范围和谁可以访问。 [CareKit](https://developer.apple.com/design/human-interface-guidelines/carekit)
- **CarPlay**。CarPlay 场景与交互受原生平台管理。普通 Web 使用停车后可操作的独立流程，跨设备同步时保存工作进度，避免以网页仿制车载系统入口。 [CarPlay](https://developer.apple.com/design/human-interface-guidelines/carplay)
- **Game Center**。Game Center 功能由相应平台集成提供。Web 游戏可提供自有可选择的排行榜、成就与邀请，向玩家展示参与范围及隐私设置。 [Game Center](https://developer.apple.com/design/human-interface-guidelines/game-center)
- **HealthKit**。HealthKit 数据由授权的原生集成获取。Web 健康功能明确数据来源、用途与共享范围，允许按场景查看或撤回授权，并提供数据缺失状态。 [HealthKit](https://developer.apple.com/design/human-interface-guidelines/healthkit)
- **HomeKit**。HomeKit 的设备与场景依原生或受支持的后端能力。网页如获得这些能力，按住宅、房间、设备组织，清楚显示待执行、执行成功、离线和权限错误。 [HomeKit](https://developer.apple.com/design/human-interface-guidelines/homekit)
- **iCloud**。结合具体产品能力选择受支持的同步服务。让保存、同步、冲突和离线状态可区分。采用相关 Apple Web 能力时查证授权、账户与数据限制。 [iCloud](https://developer.apple.com/design/human-interface-guidelines/icloud)
- **ID Verifier**。线下读取移动证件由 Apple 支持的流程与 App 承接。网页核验收集完成任务所需字段，明确同意、是否保存及核验失败，并提供替代核验渠道。 [ID Verifier](https://developer.apple.com/design/human-interface-guidelines/id-verifier)
- **iMessage apps and stickers**。iMessage 扩展和贴纸属于原生分发。网页通过分享允许用户预览要发送的内容与链接，保留复制或下载。 [iMessage apps and stickers](https://developer.apple.com/design/human-interface-guidelines/imessage-apps-and-stickers)
- **Mac Catalyst**。Mac Catalyst 用于原生迁移。Web 桌面适配重点是可调整区域、键盘和指针、高密度多窗工作、文件操作与浏览器菜单惯例。 [Mac Catalyst](https://developer.apple.com/design/human-interface-guidelines/mac-catalyst)
- **ResearchKit**。ResearchKit 由原生集成承接。网页研究参与流程依次说明研究、资格、知情同意及数据权限，清楚提供退出、联系方式与隐私信息。 [ResearchKit](https://developer.apple.com/design/human-interface-guidelines/researchkit)
- **SharePlay**。SharePlay 系统集成按目标平台验证。网页共同观看或编辑要明确加入、退出、同步范围和参与者，支持断线重连与个人媒体设置。 [SharePlay](https://developer.apple.com/design/human-interface-guidelines/shareplay)
- **ShazamKit**。音频识别依赖受支持的产品接口。网页提供用户启动、麦克风权限解释、聆听和停止状态，并处理无匹配、拒绝权限与文字搜索。 [ShazamKit](https://developer.apple.com/design/human-interface-guidelines/shazamkit)
- **Siri**。Siri 和系统指令通过支持的集成连接。网站为可在语音中表达的任务提供清楚名称、深链接，以及独立于语音的键盘和触控路径。 [Siri](https://developer.apple.com/design/human-interface-guidelines/siri)
- **Tap to Pay on iPhone**。线下感应收款依赖支持的 iPhone 应用和支付提供商。网页结账呈现金额、付款对象、等待和付款结果，区分再次尝试与已扣款。 [Tap to Pay on iPhone](https://developer.apple.com/design/human-interface-guidelines/tap-to-pay-on-iphone)

[Technologies](https://developer.apple.com/design/human-interface-guidelines/technologies)
