# JustADiary iOS 架构与维护约定

本仓库是产品交互与功能语义的主基准；Android 需保持功能结果、数据语义和页面结构一致，平台组件遵守 Material 3。旧鸿蒙版本仅供历史参考，不作为当前实现或规范来源。

## 目录职责

- `JustDiary/App`：启动、场景生命周期与依赖装配。
- `JustDiary/Views/RootView.swift`：主导航、路由和跨页状态连接。
- `JustDiary/Views/Home`、`Diary`、`Footprint`、`Search`、`Settings`：按界面放置组合视图与页面专属子组件；新增实现应归入对应界面目录。
- `JustDiary/Views/Components`：跨界面通用控件、Liquid Glass 组件、唯一自适应布局模型。
- `JustDiary/ViewModels`：页面状态与用户动作协调；视图不直接承载数据库 SQL。
- `JustDiary/Services`：位置、媒体、提醒、备份、分享、主题和本地化等系统/基础设施服务。
- `JustDiary/Data`：SQLite 与仓储；`Models`：领域和持久化模型。
- `JustDiary/Resources`：本地化与资源；`JustDiaryTests` / `JustDiaryUITests`：单元与交互验证。

## 解耦规则

1. 页面视图负责呈现和把动作交给 ViewModel；ViewModel 协调领域逻辑；Repository/Service 执行持久化或系统能力。
2. 跨页面复用的纯 UI 放入 `Views/Components`；只服务一个页面的子视图留在页面目录。避免建立无边界的 `Utils` 或巨型通用组件。
3. 页面状态不要通过全局单例互相读写。共享持久数据通过 Repository/明确定义的通知或状态流传播。
4. 跨端对齐语义、字段、流程结果与可访问性；触控反馈、系统导航、材料和排版按各平台规范实现。
5. 自适应只使用窗口几何、安全区及 Duo 系统提供的折叠区域，不按 iPad 设备类型构造界面。普通手机横屏与 Duo 已有实现保持可用；后续 Duo 新布局只按 `docs/landscape-and-duo.md` 记录，不在本轮扩展。

## 视觉基线

控制层遵循 Apple Liquid Glass，内容层保持可读的系统分组背景。令牌与玻璃使用边界见 [`design-system.md`](design-system.md)。

## 页面规范

- [首页](screens/home.md)
- [日记阅读与编辑](screens/diary.md)
- [足迹](screens/footprint.md)
- [搜索](screens/search.md)
- [设置](screens/settings.md)
- [横屏与 iPhone Duo](landscape-and-duo.md)

Android 对应实现目录与 Material 3 视觉规范见 Android 仓库 [`docs/architecture.md`](../../JustGDiary/docs/architecture.md)。
