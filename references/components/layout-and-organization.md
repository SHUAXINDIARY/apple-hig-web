# 布局与组织

先确定文档顺序与父子关系，再决定视觉排列和宽窄布局。

## Web 实现规则

- **Boxes**。以标题和语义容器组织相关内容，选择足够区分相邻区域的留白、边界或表面。可点击区域对应清楚的单一语义。 [Boxes](https://developer.apple.com/design/human-interface-guidelines/boxes)
- **Collections**。用列表加 CSS Grid 或 Flexbox 表示重复内容，保持阅读与焦点顺序一致。筛选、增量加载及空状态可理解，浏览后返回能定位到原条目。 [Collections](https://developer.apple.com/design/human-interface-guidelines/collections)
- **Column views**。层级内容可逐列展开，每列标明父项并显露当前选中。窄屏转为逐级路径，保留祖先导航和返回位置。 [Column views](https://developer.apple.com/design/human-interface-guidelines/column-views)
- **Disclosure controls**。简单展开使用 details 与 summary，自定义使用有名称的按钮及 aria-expanded。隐藏内容移出焦点顺序，收起时处理落在内部的焦点。 [Disclosure controls](https://developer.apple.com/design/human-interface-guidelines/disclosure-controls)
- **Labels**。可复制的静态文本保留文本语义。表单标签使用 label 连接控件，辅助说明单独关联；长翻译不覆盖输入区域。 [Labels](https://developer.apple.com/design/human-interface-guidelines/labels)
- **Lists and tables**。重复条目使用列表，行列数据使用带标题和表头关系的 table。排序按钮放在表头，适用时以 aria-sort 公布当前排序。需要单元格编辑时再评估 grid。 [Lists and tables](https://developer.apple.com/design/human-interface-guidelines/lists-and-tables)
- **Lockups**。缩略图、标题和说明可组成一个链接或动作。卡片含次级命令时提供独立控件，保持主目标及每个命令的可访问名称，避免嵌套交互元素。 [Lockups](https://developer.apple.com/design/human-interface-guidelines/lockups)
- **Outline views**。层级展示优先用嵌套列表和展开控件。采用 tree 或 treegrid 时按对应模式落实方向键、展开、层级与选中，并保留滚动定位。 [Outline views](https://developer.apple.com/design/human-interface-guidelines/outline-views)
- **Split views**。宽屏并列列表和详情，窄屏保持可恢复的逐级视图。可调分隔条有键盘操作、最小尺寸和可读的当前值；调整宽度和关闭面板时管理焦点。 [Split views](https://developer.apple.com/design/human-interface-guidelines/split-views)
- **Tab views**。同一视图的互斥内容区遵循 APG tabs 关系与键盘行为。只有切换足够快时采用自动激活。独立路由用导航链接保持 URL 与历史记录。 [Tab views](https://developer.apple.com/design/human-interface-guidelines/tab-views)

[Layout and organization](https://developer.apple.com/design/human-interface-guidelines/layout-and-organization)
