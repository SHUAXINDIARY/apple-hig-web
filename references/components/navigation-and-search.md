# 导航与搜索

让路径、当前项、查询与结果保持可恢复。

## Web 实现规则

- **Path controls**。用有名称的 breadcrumb 导航表达层级。祖先使用链接，当前路径项标明当前位置。压缩时优先保留必要的返回路径。 [Path controls](https://developer.apple.com/design/human-interface-guidelines/path-controls)
- **Search fields**。用有标签的 search 输入和清除操作描述范围。搜索建议可通过方向键与 Escape 操作，按 combobox 模式同步活动项，结果变化适度播报。 [Search fields](https://developer.apple.com/design/human-interface-guidelines/search-fields)
- **Sidebars**。用有名称的 nav 区域展示一组相关路径，当前项用 aria-current。窄屏折叠后有清楚入口，并在关闭时恢复必要的焦点。 [Sidebars](https://developer.apple.com/design/human-interface-guidelines/sidebars)
- **Tab bars**。顶层栏目保持位置、标签与活跃指示稳定。栏目使用可书签化的链接和 aria-current，底部栏须预留安全区及末尾滚动空间。 [Tab bars](https://developer.apple.com/design/human-interface-guidelines/tab-bars)
- **Token fields**。输入项转为可访问的词元，明确添加、校验、移除和错误行为。保留普通文本编辑及输入法组合，在粘贴多个值时给出可纠正的结果。 [Token fields](https://developer.apple.com/design/human-interface-guidelines/token-fields)

[Navigation and search](https://developer.apple.com/design/human-interface-guidelines/navigation-and-search)
