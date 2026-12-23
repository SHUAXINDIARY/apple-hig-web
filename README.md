# Apple HIG for Web

`apple-hig-web` 是一个面向前端开发与设计评审的 Codex Skill。它将 Apple Human Interface Guidelines（HIG）的 6 个栏目、158 个主题转成适用于响应式网页、Web App、PWA 和组件库的实现规则。规范以语义 HTML、浏览器交互惯例及 WCAG 2.2 AA 为默认基线，并保留每个主题的 Apple 官方出处。[Apple HIG](https://developer.apple.com/design/human-interface-guidelines/) · [WCAG 2.2](https://www.w3.org/TR/WCAG22/)

## 仓库内容

| 文件或目录 | 用途 |
| --- | --- |
| [SKILL.md](SKILL.md) | Codex 的调用入口，说明工作方法和按任务查阅的规范。 |
| [agents/openai.yaml](agents/openai.yaml) | Codex 界面中的 Skill 名称与简介。 |
| [references/foundations.md](references/foundations.md) | 无障碍、图标、色彩、布局、材质、排版与其他设计基础。 |
| [references/getting-started.md](references/getting-started.md) · [references/inputs.md](references/inputs.md) | 各平台体验原则，以及键盘、触控、鼠标和其他输入方式。 |
| [references/patterns.md](references/patterns.md) | 表单、搜索、拖放、反馈、加载、权限、媒体和撤销。 |
| [references/components.md](references/components.md) · [references/components/](references/components/) | 8 类、64 个组件主题，覆盖组件选型、状态、语义、键盘和焦点行为。 |
| [references/technologies.md](references/technologies.md) | Apple Pay、Sign in with Apple、Wallet 等服务及其在 Web 上的适用范围。 |
| [references/verification.md](references/verification.md) | 响应式、无障碍、交互、降级和异常恢复验收清单。 |
| [references/source-index.md](references/source-index.md) | Apple HIG 官方栏目、主题链接与对应 Web 规则。 |
| [demo/](demo/) | 两个可离线打开的照片管理原型，以及对比报告和截图。 |

## 照片管理 Demo 对比

两版使用同一组 12 张样图，共用本地目录读取、星标收藏、分类和预览逻辑，均支持三档宫格与全屏预览。下载或克隆仓库后，在浏览器打开对应的 HTML 即可体验。

| 版本 | 布局与操作体验 |
| --- | --- |
| [Skill 版 · 原片](demo/hig.html) | 按 `$apple-hig-web` 设计。桌面并排展示分类侧栏、照片宫格和详情，连续分类时无需反复开关弹窗。1440 px 宽度下标准宫格为 3 列，支持跟随系统明暗主题。 |
| [直出版 · 相集](demo/direct.html) | 顶部集中放置筛选，分类通过卡片弹窗完成。相同宽度下标准宫格为 4 列，浏览时每行多显示一张照片。窄屏上「已收藏」和「待分类」仍直接可见。 |

两版均在桌面 Chrome 验证了含子目录的导入、分类与收藏、方向键换图、全屏切换以及关闭预览后的焦点恢复。320 px 和 390 px 模拟视口下，三档宫格均无页面横向溢出。Safari、移动真机和屏幕阅读器待验证。 [完整对比报告](demo/comparison.md)

桌面截图：[Skill 版](demo/screenshots/hig-desktop.jpg) · [直出版](demo/screenshots/direct-desktop.jpg)。窄屏截图：[Skill 版](demo/screenshots/hig-mobile.jpg) · [直出版](demo/screenshots/direct-mobile.jpg)。

## 适用场景

- **设计新页面**。把用户任务转换成页面层级、响应式布局、组件选择和关键状态。
- **实现或修改组件**。结合现有技术栈和设计系统，落实语义、键盘操作、焦点管理及浏览器降级。
- **评审设计稿或现有页面**。按任务路径定位问题，记录复现步骤、用户影响、修复建议和验收条件。

## 安装与调用

1. 将整个 `apple-hig-web/` 文件夹复制到 Codex 的用户 Skill 目录，默认位置为 `~/.codex/skills/`。复制后应能找到 `~/.codex/skills/apple-hig-web/SKILL.md` 和同级的 `references/`。
2. 在要设计、实现或评审的前端项目中打开 Codex，新建会话并输入 `$apple-hig-web` 和任务描述。只想查阅规范时，可直接从上表进入对应文档。

### 可复制的提示词

~~~text
使用 $apple-hig-web 评审订单管理页。覆盖手机和桌面，重点检查导航、搜索建议、表格和删除确认。按优先级列出问题、复现步骤、修复建议和验收条件。
~~~

~~~text
使用 $apple-hig-web 实现设置页。复用项目现有组件和设计令牌，补齐窄屏布局、键盘焦点、保存中、保存失败和重试状态，并记录实际验证的浏览器和待验证项。
~~~

## 使用建议

- 提供页面地址或文件路径、用户关键任务、目标浏览器和设备。已有设计稿、组件库或设计令牌时，把对应资料一起交给 Codex。
- 说明需要的交付物，例如页面规范、代码改动或评审报告。评审优先检查任务能否完成，再根据用户影响排序视觉与交互问题。
- 涉及 Liquid Glass 时，先确定需要显示上下文的导航或工具层，再明确实色后备、文字对比和减少透明度场景。[材质规则](references/foundations.md#materials--材质)
- 涉及 Apple 品牌资产或服务时，按目标浏览器、安装宿主和服务资格核对官方要求。实现后用实际设备验证关键任务、键盘、缩放及失败恢复。[技术与服务](references/technologies.md) · [验收清单](references/verification.md)
