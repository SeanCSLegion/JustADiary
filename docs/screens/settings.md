# 设置

入口 `Views/Settings/SettingsView.swift`，设置读写由 `SettingsViewModel` 与 `AppSettings` 管理；系统提醒、主题、语言、备份导入导出分别调用服务层。

设置项按主题、显示、提醒、数据与关于分组。切换语言或主题后立即生效；调整新一天起始时间前检查归属日冲突并在必要时确认。覆盖导入需明确说明影响并验证备份；应用版本从构建设置读取。

使用系统菜单、确认框与文件选择器，不自行仿制玻璃弹窗。动态字体下标签和值仍完整可读；iPhone 横屏沿用单列滚动内容。细节见 [`design-system.md`](../design-system.md) 与 [`location-recording.md`](../location-recording.md)。
