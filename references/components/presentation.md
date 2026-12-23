# 呈现

按任务是否需要阻断背景区选择容器，核对尺寸、入口、退出和焦点。

## Web 实现规则

- **Action sheets**。仅在用户动作确实需要选择时展示相关选项和取消。移动端底部呈现须处理安全区、短视口与焦点；模态时遵守对话框行为。 [Action sheets](https://developer.apple.com/design/human-interface-guidelines/action-sheets)
- **Alerts**。高影响确认写清对象、后果和可执行动作，给出安全退出。紧急阻断确认使用合适对话框语义，表单错误与日常结果优先就地反馈。 [Alerts](https://developer.apple.com/design/human-interface-guidelines/alerts)
- **Page controls**。让当前与总页数有可读标识，提供前后按钮及必要的页定位。轮播在移动及聚焦时保留控制，不让隐藏页面进入 Tab 顺序。 [Page controls](https://developer.apple.com/design/human-interface-guidelines/page-controls)
- **Panels**。为活跃工作区提供就近的辅助信息或参数。非模态面板允许背景交互，显式提供关闭及返回触发点的键盘路径。 [Panels](https://developer.apple.com/design/human-interface-guidelines/panels)
- **Popovers**。贴近触发点、检测碰撞和滚动后定位。按内容选择说明、菜单、非模态交互区域或模态对话框语义，落实关闭及专属键盘行为。 [Popovers](https://developer.apple.com/design/human-interface-guidelines/popovers)
- **Scroll views**。优先原生滚动，限制同轴嵌套。用可见边缘提示和合理滚入帮助理解位置，保留从键盘访问超出区域的内容，并检查固定工具栏遮挡。 [Scroll views](https://developer.apple.com/design/human-interface-guidelines/scroll-views)
- **Sheets**。同一上下文的独立小任务可用 sheet 或 dialog，清楚标明标题、完成及取消。窄屏和系统键盘下保持操作可达，复杂长流程可路由化。 [Sheets](https://developer.apple.com/design/human-interface-guidelines/sheets)
- **Windows**。用页面、标签页或独立路由承载可长期操作的任务。适当支持深链接、多窗口与历史导航，主动打开新窗时明确告知用户。 [Windows](https://developer.apple.com/design/human-interface-guidelines/windows)

[Presentation](https://developer.apple.com/design/human-interface-guidelines/presentation)
