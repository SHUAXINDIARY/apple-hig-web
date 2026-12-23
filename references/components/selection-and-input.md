# 选择与输入

依据数据语义与输入方式选择控件，优先复用浏览器和辅助技术支持成熟的行为。

## Web 实现规则

- **Color wells**。可从原生 color 输入开始，展示当前颜色与可读值。有精确颜色输入需求时补充可编辑文本和错误说明，颜色预览保留边界。 [Color wells](https://developer.apple.com/design/human-interface-guidelines/color-wells)
- **Combo boxes**。允许输入并同时选择建议时落实 combobox 的展开、活动项、接受、关闭及空结果。提交语义明确区分自由文本与必须匹配候选的值。 [Combo boxes](https://developer.apple.com/design/human-interface-guidelines/combo-boxes)
- **Digit entry views**。用单个真实输入承接数字键盘、读屏、粘贴和验证码自动填充。保持前导零和自然编辑，错误给出重试操作；分格仅作为视觉呈现时与真值同步。 [Digit entry views](https://developer.apple.com/design/human-interface-guidelines/digit-entry-views)
- **Image wells**。用文件按钮加预览及移除、更换动作。拖入为增强，同时清楚显示允许的类型、大小、上传进度与读取失败。 [Image wells](https://developer.apple.com/design/human-interface-guidelines/image-wells)
- **Pickers**。固定少量选项用单选组或 select，日期与时间按所需格式优先原生输入。自定义选择器须支持键盘，提供清楚的现值、确认和取消。 [Pickers](https://developer.apple.com/design/human-interface-guidelines/pickers)
- **Segmented controls**。互斥选择用单选组，切换同页内容用 tabs，彼此独立的开关用按钮或复选框。各项易比较，窄屏与长文案时可改用等价布局。 [Segmented controls](https://developer.apple.com/design/human-interface-guidelines/segmented-controls)
- **Sliders**。优先使用 range 输入并公布当前值、范围与单位。任意可达值可通过键盘选择，精确任务可补可编辑数字字段。 [Sliders](https://developer.apple.com/design/human-interface-guidelines/sliders)
- **Steppers**。以有标签的数量输入和加减控制支持递增。显示数值、步长及边界，键盘和直接输入均可用，多次快速操作保持状态一致。 [Steppers](https://developer.apple.com/design/human-interface-guidelines/steppers)
- **Text fields**。保留可见标签，匹配输入类型、inputmode 和 autocomplete。支持辅助文本、粘贴和输入法，错误可定位且保留有效输入。 [Text fields](https://developer.apple.com/design/human-interface-guidelines/text-fields)
- **Toggles**。立即生效的二态设置可使用 switch 语义，批量表单选项用复选框，命令的按下态用 aria-pressed。名称保持稳定，失败恢复或明确提示实际状态。 [Toggles](https://developer.apple.com/design/human-interface-guidelines/toggles)
- **Virtual keyboards**。通过输入类型、inputmode 和 enterkeyhint 协助系统选择键盘。真机检查键盘弹出、下一字段和提交位置，自定义输入保留辅助技术和物理键盘路径。 [Virtual keyboards](https://developer.apple.com/design/human-interface-guidelines/virtual-keyboards)

[Selection and input](https://developer.apple.com/design/human-interface-guidelines/selection-and-input)
