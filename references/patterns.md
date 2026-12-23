# 交互模式

先明确用户的意图、任务范围和恢复路径。涉及控件语义与焦点实现时同时参考 [组件选择](components.md)。

## Web 实现规则

- **Charting data**。先确认读者要比较、排序还是看变化，再选择图形和尺度。标注单位、范围和关键数据来源，用摘要和表格承接读屏、导出和精确比较。 [Charting data](https://developer.apple.com/design/human-interface-guidelines/charting-data)
- **Collaboration and sharing**。分享前显示对象、角色和权限范围，完成后说明生效结果。区分本地修改、同步中与冲突，提供撤回访问、链接复制及分享失败恢复。 [Collaboration and sharing](https://developer.apple.com/design/human-interface-guidelines/collaboration-and-sharing)
- **Drag and drop**。明确可拖对象、落点、移动或复制语义与完成反馈。为同一操作提供非拖拽的单指针和键盘入口，跨容器失败时恢复原顺序。 [Drag and drop](https://developer.apple.com/design/human-interface-guidelines/drag-and-drop)
- **Entering data**。用持续可见的标签、正确类型、自动填充与输入提示减少键入。保留有效输入，字段旁说明具体错误并可借错误摘要跳转。允许粘贴、密码管理器和输入法组合输入。 [Entering data](https://developer.apple.com/design/human-interface-guidelines/entering-data)
- **Feedback**。按严重度选择内联结果、低打扰状态或阻断提示。保留可读的反馈时间，异步结果和可恢复动作靠近触发位置，必要时同步给辅助技术。 [Feedback](https://developer.apple.com/design/human-interface-guidelines/feedback)
- **File management**。使用浏览器文件选择和下载，清楚区分已保存、待同步和失败。支持有意义的文件名、格式说明、预览和导出，并保留未保存工作及冲突恢复入口。 [File management](https://developer.apple.com/design/human-interface-guidelines/file-management)
- **Going full screen**。由用户动作进入全屏，明确显示如何退出。退出后恢复原来的播放或阅读位置、焦点和滚动；全屏能力不可用时保留页面内模式。 [Going full screen](https://developer.apple.com/design/human-interface-guidelines/going-full-screen)
- **Launching**。优先渲染真实结构和首个可用动作，按路由恢复上下文。首屏资源暂不可用时显示结构、重试或离线提示，启动时点保留浏览器历史语义。 [Launching](https://developer.apple.com/design/human-interface-guidelines/launching)
- **Live-viewing apps**。将直播画面置于核心位置，明确直播点、延迟及回看范围。节目表保持时区与时间轴一致，提供跳到直播、字幕、重连与录制状态反馈。 [Live-viewing apps](https://developer.apple.com/design/human-interface-guidelines/live-viewing-apps)
- **Loading**。时长可测时显示真实进度；进度未知时告知正在进行的工作。保留可读旧内容或稳定占位，长操作提供取消或后台继续，失败允许局部重试。 [Loading](https://developer.apple.com/design/human-interface-guidelines/loading)
- **Managing accounts**。仅在任务确有需要时要求登录，保留登录前的目标与输入。账户设置提供清晰的退出和删除入口，解释后果，支持可用的身份验证方法。 [Managing accounts](https://developer.apple.com/design/human-interface-guidelines/managing-accounts)
- **Managing notifications**。用户理解价值后再触发浏览器许可，设置中可按主题和频率管理。拒绝权限或浏览器不支持时提供站内通知等替代，营销订阅单独选择。 [Managing notifications](https://developer.apple.com/design/human-interface-guidelines/managing-notifications)
- **Modality**。阻断型流程只承载当前必须完成的任务，保留明确退出。为模态声明名称，管理初始焦点、背景不可交互、Escape 和关闭后焦点。重编辑流程可使用独立页面。 [Modality](https://developer.apple.com/design/human-interface-guidelines/modality)
- **Multitasking**。调整窗口、切换标签或恢复页面时保留上下文和草稿，明显提示正在后台进行的任务。对并发编辑和会话过期提供恢复或冲突选择。 [Multitasking](https://developer.apple.com/design/human-interface-guidelines/multitasking)
- **Offering help**。把帮助放在困难发生的位置。用可达提示说明字段格式或命令，复杂功能链接到相关说明。引导支持跳过、关闭和再次打开。 [Offering help](https://developer.apple.com/design/human-interface-guidelines/offering-help)
- **Onboarding**。尽快让用户完成第一件有用的事。在首次用到功能时提供可跳过的适量指引，把账户、许可和营销请求放在有明确上下文的步骤中。 [Onboarding](https://developer.apple.com/design/human-interface-guidelines/onboarding)
- **Playing audio**。由用户启动有声播放并提供暂停、静音和音量。保留播放状态与中断恢复，媒体状态变化有可感知反馈，适用内容提供文字稿。 [Playing audio](https://developer.apple.com/design/human-interface-guidelines/playing-audio)
- **Playing haptics**。把触觉作为视觉或声音的补充。仅在明确交互且设备支持时增强，可关闭。核心状态在触觉不可用时完整呈现。 [Playing haptics](https://developer.apple.com/design/human-interface-guidelines/playing-haptics)
- **Playing video**。原生媒体控件能满足目标时直接使用。补齐字幕、可访问的控制、加载和失败处理。全屏、画中画和退出时保留播放上下文，避免未经请求的有声自动播放。 [Playing video](https://developer.apple.com/design/human-interface-guidelines/playing-video)
- **Printing**。优先使用浏览器打印，提供 @media print 样式。隐藏交互装饰，保留标题、正文、来源及必要表格，检查 A4 或 Letter 的分页和长表重复表头。 [Printing](https://developer.apple.com/design/human-interface-guidelines/printing)
- **Ratings and reviews**。任务达成后适时邀请自愿评价，支持跳过并限制频率。反馈与客服入口清晰可达，用户的负面体验也有相同的提交机会。 [Ratings and reviews](https://developer.apple.com/design/human-interface-guidelines/ratings-and-reviews)
- **Searching**。标清全站、当前集合或文档的搜索范围。管理过时请求与键盘选项，区分空查询、无结果、错误和加载。返回结果页时恢复查询、筛选与滚动位置。 [Searching](https://developer.apple.com/design/human-interface-guidelines/searching)
- **Settings**。提供合理默认值，按主题组织设置，将当下任务的选项留在任务内。显示保存方式、当前值和失败，可能影响全局的调整说明范围。 [Settings](https://developer.apple.com/design/human-interface-guidelines/settings)
- **Undo and redo**。保持可预测的撤销粒度和作用域，暴露操作名与结果。支持浏览器及编辑控件的常见命令，并使异步状态与撤销保持一致。 [Undo and redo](https://developer.apple.com/design/human-interface-guidelines/undo-and-redo)
- **Workouts**。运动中优先显示少量关键指标，大触控，明确暂停、继续和结束。保留断开或离线时的任务状态，敏感数据与共享用途需清楚可控。 [Workouts](https://developer.apple.com/design/human-interface-guidelines/workouts)

[Patterns](https://developer.apple.com/design/human-interface-guidelines/patterns)
