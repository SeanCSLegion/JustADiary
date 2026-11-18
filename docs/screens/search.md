# 搜索

入口 `Views/Search/SearchView.swift`，查询状态与防竞态逻辑由 `SearchViewModel` 管理，分词和 FTS 由 `SearchUtil` / `FtsSegment` / `DiaryRepository` 承担。

搜索支持全文关键词及日期、地点等条件；条件应可见、可单项撤销和一键清空。加载、空查询、无结果、失败和结果列表为独立状态。过期的异步查询不得覆盖新条件对应的结果。点结果进入对应日记并突出匹配内容。

界面遵循 Liquid Glass 控制层约定，搜索输入与筛选反馈保持可访问性。横屏仅压缩/并排筛选以适应高度，不因宽屏增加桌面布局。查询规则见 [`design-system.md`](../design-system.md)。
