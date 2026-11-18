# 足迹

入口 `Views/Footprint/FootprintView.swift`，状态和聚合查询在 `FootprintViewModel` / `FootprintDataService`。页面呈现地点统计、趋势和国家/省/市层级地点；数据查询不放在 SwiftUI 子视图。

用户可展开地点层级查看关联记录并回到对应日记。无地点数据时展示可理解的空态；定位精度与历史回填规则遵循 [`location-recording.md`](../location-recording.md)。横屏并排仅按窗口几何触发，竖屏保持连续阅读；图表需提供文字摘要与 VoiceOver 标签。

控件使用系统材质与项目语义色，避免将玻璃效果铺在长文本或图表内容上。页面现状和自适应规则见 [`adaptive-layout-plan.md`](../adaptive-layout-plan.md)。
