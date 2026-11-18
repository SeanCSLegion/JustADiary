# 日记阅读与编辑

## 职责与代码边界

阅读页入口 `Views/Diary/DiaryPageView.swift`，富文本渲染、编辑器、媒体、分享与装饰各在同目录拆分；状态协调在 `DiaryViewModel`。格式序列化属于 `Models/ContentPart.swift`，文件/图片操作归 `MediaStore` 与相关 Service。

## 用户流程

从首页某日进入阅读页；当天可进入编辑，旧日期只编辑其记录；编辑保存后刷新首页、搜索与足迹。放弃未保存内容需二次确认。图片插入、时间与位置记录、块级/行内格式、待办与分享都遵循语义内容模型。

## 不变量

- 段落保存语义样式和行内属性，不保存字体点数；读取旧格式时兼容升级。
- 图片按原图保存并由媒体存储管理；删除、覆盖导入与备份必须保持引用一致。
- 阅读和编辑列宽一致；键盘出现不能遮住当前编辑行或格式栏。
- 返回手势在编辑有未保存内容时不得绕过确认；可访问性操作与触控操作等价。

布局、富文本和编辑器行为详见 [`editor-format-behaviors.md`](../editor-format-behaviors.md)、[`editor-typography.md`](../editor-typography.md) 与 [`design-system.md`](../design-system.md)。
