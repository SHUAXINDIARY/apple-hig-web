# 组件选择

先确定操作语义，再从相应类别选取组件。常规网页的导航采用链接与展开控件，表单优先使用原生字段。设计自定义交互时，根据 WAI-ARIA Authoring Practices Guide 的组件模式核对语义、键盘动作、焦点顺序和可访问状态。[ARIA APG](https://www.w3.org/WAI/ARIA/apg/patterns/)

| 需要解决的任务 | 组件类别 |
| --- | --- |
| 呈现图表、图像、多行文本或嵌入内容 | [内容](components/content.md) |
| 组织卡片、列表、层级、分栏或同页标签页 | [布局与组织](components/layout-and-organization.md) |
| 发出命令、打开菜单、分享、就近放置工具 | [菜单与操作](components/menus-and-actions.md) |
| 切换路由、展示路径、搜索与词元搜索 | [导航与搜索](components/navigation-and-search.md) |
| 选择对话框、弹出层、滑出面板或滚动容器 | [呈现](components/presentation.md) |
| 编辑内容、选择单值、调节范围和管理二态设置 | [选择与输入](components/selection-and-input.md) |
| 显示分值、级别、指标和进度 | [状态](components/status.md) |
| 处理操作系统入口、通知、组件与持续任务 | [系统体验](components/system-experiences.md) |

## 容易混用的 Web 语义

- 跳转用链接，发出命令用按钮。站点或应用栏目用带当前位置的导航链接，同页内容面板用 tabs，保存一个值用单选组、复选框、switch 或 select。
- 选择固定值使用原生 select 或选择组。输入并筛选候选可用 combobox。发出上下文命令可用菜单按钮。给控件一个能说明用途的可访问名称。
- 简短补充说明用帮助文本或 tooltip，需要操作的内容用菜单、弹出区域或 dialog。只有背景确实需失活时采用模态，并实现退出和焦点返回。

复杂组件实现时查阅相应键盘模式。[弹窗](https://www.w3.org/WAI/ARIA/apg/patterns/dialog-modal/) · [搜索建议](https://www.w3.org/WAI/ARIA/apg/patterns/combobox/) · [命令菜单](https://www.w3.org/WAI/ARIA/apg/patterns/menu-button/) · [同页标签](https://www.w3.org/WAI/ARIA/apg/patterns/tabs/) · [可调分栏](https://www.w3.org/WAI/ARIA/apg/patterns/windowsplitter/)

[Apple HIG · Components](https://developer.apple.com/design/human-interface-guidelines/components)
