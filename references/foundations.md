# 设计基础

Apple HIG 首页 **Foundations of design** 精选 Accessibility、App icons、Color、Layout、Materials 和 Typography。其余主题属于完整 Foundations 栏目。尺寸、阈值与实现要素采用 Web 语义。

## 首页精选主题

### Accessibility · 无障碍

- 视觉。按阅读顺序组织文档结构和交互，使用可见的焦点。让状态同时具备文字、图形或结构提示。信息性图片提供用途相符的替代文本，装饰图片使用空替代文本。
- 听觉、行动、语音和认知。为适用媒体提供字幕、文本或音频描述。为拖动、复杂手势、设备运动和口头指令提供显式操作。可见控件文字应包含在可访问名称内，便于语音控制定位。用稳定的布局、明确错误及可恢复的步骤减轻认知负担。
- 尺寸。正文支持 200% 文本放大且功能完整。按 WCAG 2.2 AA，普通文字至少 4.5:1，大号文字至少 3:1，识别控件及其状态所需的非文本视觉信息通常至少 3:1，按相应准则处理例外。24×24 CSS px 是 AA 目标尺寸门槛，准则允许间距等例外。触控关键控件优先以 44×44 CSS px 为设计目标，验收实际点击区域。
- 语义。控件暴露名称、角色、状态和值。按钮使用动词，链接表达目的。用原生标签关联表单字段，用 `aria-describedby` 补充说明。常规动态结果用礼貌播报，紧急消息才用高优先级播报。
- 验收。走查键盘整条任务链、放大和窄屏、屏幕阅读器、输入错误、减少动态和强制颜色。核对弹层退出、焦点恢复和固定区域遮挡。[Apple HIG · Accessibility](https://developer.apple.com/design/human-interface-guidelines/accessibility) · [WCAG 2.2](https://www.w3.org/TR/WCAG22/)

### App icons · 网站与应用图标

- 网站标签、书签使用 favicon。可安装体验用 Web App Manifest 的 `icons` 提供合适尺寸，按目标设备补充 `apple-touch-icon`。分别提供通用和 maskable 图标，核对重要图形位于以图标宽高较小值的 40% 为半径的中心安全圆内。按浏览器和安装环境验证实际取用的资产。
- 从简单、稳定的轮廓和单一识别概念开始。在浏览器标签、安装入口、浅深背景和操作系统裁切中检验识别度。安装图标由宿主负责蒙版的场合交付满幅底图及留白，避免边缘裁切核心形状。Apple 的分层图标与 Icon Composer 规格适用于对应原生包。
- 验收至少查看标签页小尺寸和一个目标安装表面。具备多主题资产时核对选择顺序、默认资产和加载失败表现。[Apple HIG · App icons](https://developer.apple.com/design/human-interface-guidelines/app-icons) · [Web App Manifest](https://www.w3.org/TR/appmanifest/#icon-masks)

### Color · 色彩

- 建立语义颜色令牌，如文字、链接、表面、边界、强调、焦点、成功和错误。相同语义在各页面保持一致。组件状态引用角色颜色，主题调整从令牌层生效。
- 明暗主题分别验收文字、图标、边界、焦点和选中态。错误带解释，选中带可辨标记。对比用前景与实际合成背景测量，覆盖图片、滚动内容、模态遮罩和半透明层。广色域增强应保留可用的 sRGB 后备色及相同语义。
- 用 `color-scheme` 配合主题，并检查 `forced-colors` 中的边界、图标和焦点。以真实系统模式验证主题跟随和手动切换。[Apple HIG · Color](https://developer.apple.com/design/human-interface-guidelines/color)

### Layout · 布局

- 以阅读顺序、对齐和留白组织主内容、任务入口和相关操作。结构采用 landmarks 和标题层级。CSS Grid、Flexbox 与逻辑属性跟随布局和书写方向，DOM 与键盘焦点保持可预期的顺序。
- 用内容决定断点。宽屏可并列导航、列表和详情，窄屏可转成逐级导航，同时保留当前项、可返回路径和未提交输入。嵌入式组件按可用容器宽度适配。使用 `minmax()`、`min-inline-size: 0`、合理换行与伸缩约束处理超长内容。
- 让背景延伸时保护主要内容。全宽部署时按需使用 `env(safe-area-inset-*)`，并保留基础间距。固定导航与操作栏共同占用空间时，用实际遮挡高度设置内容留白及 `scroll-padding`。短视口或软键盘弹出时，次要操作栏可回到文档流。检查最后一项和表单错误能完整滚入视野。
- 在窄屏、横屏、短窗口、放大、RTL 和较长翻译下验证重排。WCAG 重排检查通常以 320 CSS px 宽为基线，允许本质上需要二维布局的内容独立滚动。[Apple HIG · Layout](https://developer.apple.com/design/human-interface-guidelines/layout)

### Materials · 材质

- 用材质表达层级和上下文。内容区以稳定的表面承载阅读。需要保持下层内容感知时，可让导航、工具栏或短暂浮层使用克制的半透明表面。
- 先落地有足够对比的实色底，再将 `backdrop-filter` 放进支持检查作为增强。为复杂背景使用更高不透明度、边界或遮罩。高对比、强制颜色和可用的减少透明度设置下保留实色方案，避免嵌套滤镜及大面积实时模糊拖慢滚动。
- 测试最亮、最暗、图案密集及快速滚动的背景。关闭滤镜后，文字、焦点、功能栏边界和遮挡关系均应可辨。[Apple HIG · Materials](https://developer.apple.com/design/human-interface-guidelines/materials)

### Typography · 排版

- 为标题、正文、辅助信息、控件标签和数字定义尺寸、行高、字重及换行策略。以 `rem`、相对行高和合理的字体后备支持放大与跨语种。正文和小字优先易读字重，按内容控制行宽和段落间距。
- 按语义组织标题，字号、字重和间距应共同保持层级。阅读区允许增高，关键标签、数值及错误文案优先换行或提供完整呈现。表格数字对比时可用等宽数字。
- 验收 200% 文本放大、320 CSS px 重排、自定义文本间距、字体回退、中英文混排和长译文。放大后应保留相对层级和所有操作。[Apple HIG · Typography](https://developer.apple.com/design/human-interface-guidelines/typography)

## Foundations 其余主题

- **Branding**。品牌主要贯穿词汇、关键色、摄影与核心图形，功能控件保留熟悉的识别和行为。并列第三方标识时遵循各自资产规范。 [Branding](https://developer.apple.com/design/human-interface-guidelines/branding)
- **Dark Mode**。默认跟随 prefers-color-scheme。支持手动选择时保存偏好并同步 color-scheme。为浅深表面分别定义令牌，逐项验收图表、阴影、插图和状态。 [Dark Mode](https://developer.apple.com/design/human-interface-guidelines/dark-mode)
- **Icons**。一个图标表达一个概念，同系列保持光学校准与笔画一致。含义不明显的行动附文字，独立图标按钮提供可访问名称，装饰图形从朗读中隐藏。 [Icons](https://developer.apple.com/design/human-interface-guidelines/icons)
- **Images**。用 srcset、sizes、picture 和明确的尺寸服务不同分辨率及裁切。保留关键主体，控制首屏加载和布局偏移，并根据用途提供替代文本。 [Images](https://developer.apple.com/design/human-interface-guidelines/images)
- **Immersive experiences**。通过明确的进入动作切换全屏、空间或沉浸视图。预告变化，提供随时暂停及退出，保留可达的二维路径和减少动效设置。 [Immersive experiences](https://developer.apple.com/design/human-interface-guidelines/immersive-experiences)
- **Inclusion**。使用直接、尊重、易译的词汇和多样化示例。让姓名、称谓与身份字段适应真实差异，只收集任务所需信息，并通过不同语言、文化和能力场景检查体验。 [Inclusion](https://developer.apple.com/design/human-interface-guidelines/inclusion)
- **Motion**。动效用于反馈、状态关系或空间连续性。用 prefers-reduced-motion 提供静态或低动效版本。长时自动运动提供适用的暂停机制，流程在动画缺失时仍可继续。 [Motion](https://developer.apple.com/design/human-interface-guidelines/motion)
- **Privacy**。到实际使用点解释用途、范围与后果，再由明确操作触发权限请求。权限被拒、撤回或技术不可用时提供可行路径。让分享范围、隐私设置和撤销方式易发现。 [Privacy](https://developer.apple.com/design/human-interface-guidelines/privacy)
- **Right to left**。设置语言及文档 dir，通过逻辑属性反转起止位置。方向性返回及推进图标随阅读方向调整。媒体符号、品牌和文字内数字按自身语义呈现，混排输入可用 dir="auto" 或 bdi 隔离。 [Right to left](https://developer.apple.com/design/human-interface-guidelines/right-to-left)
- **SF Symbols**。借鉴统一重量、光学对齐、形态与变体。普通网站采用有 Web 使用权的图标；使用 Apple 品牌图形或符号前查阅对应授权及交付要求。 [SF Symbols](https://developer.apple.com/design/human-interface-guidelines/sf-symbols)
- **Spatial layout**。稳定界面参考系和可读区域，保持焦点目标清晰，避免强制头部移动或剧烈视差。空间项目验证遮挡、深度、观看距离和退出，再为普通视口交付平面体验。 [Spatial layout](https://developer.apple.com/design/human-interface-guidelines/spatial-layout)
- **Writing**。按钮用具体动作，提示写清发生的事和可执行的下一步。全流程使用一致术语，短句直接说明必填、范围、隐私或代价，让本地化文本自然换行。 [Writing](https://developer.apple.com/design/human-interface-guidelines/writing)

[Foundations](https://developer.apple.com/design/human-interface-guidelines/foundations)
