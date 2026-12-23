# Changelog

本项目遵循 [Keep a Changelog](https://keepachangelog.com/zh-CN/1.1.0/) 与 [语义化版本](https://semver.org/lang/zh-CN/)。

## [1.4.0] - 2026-12-24

### 新增/变更
- **支持 Via 7.7.0**：适配 `com.tuyafeng.support.dialog.a` 的 `o0(int,int)`（手指定位），
  锚定方法 `p0(View)` / `n0(View,boolean)`，字段 `a`/`c`/`e` 保持不变。
  一份模块覆盖 7.3.3 / 7.3.4 / 7.5.0 / 7.6.x / 7.7.0。
- 修正控件锚定标记 `flagAnchorCalls` 的参数签名为 `(View, boolean)`。

## [1.3.0] - 2026-12-10

### 新增/变更
- **支持 Via 7.6.0 / 7.6.1**：适配新版菜单类 `com.tuyafeng.support.dialog.a`（`h0` 方法），
  一份模块覆盖 7.3.3 / 7.3.4 / 7.5.0 / 7.6.x。
- 修正 141px 固定偏移，替代之前迭代式位置校正（避免可见的"移动一下"）。
- 移除对菜单高度字段 `c` 的依赖（新版读到 2800 > 屏幕高，不可信）。

### 修复
- `versionCode` 硬编码在 manifest 覆盖 aapt2 参数的问题，直接改 manifest 为 4 / 1.3.0。

## [1.1.0] - 2026-10-10

### 新增
- **支持 Via 7.3.3**（`mark.via` 国内版 与 `mark.via.gp` Google Play 版）：实测 7.3.3 与 7.3.4 的 R8 名称映射一致
  （`w5/k.java` 行数相同、类/方法/字段签名零差异，仅构建标记注释不同），因此**一份模块通吃全部三个包**。
- **框架层兜底路径**：精准 hook 找不到目标（Via 改名）时自动降级为 hook
  `Window.setContentView` + `Window.setAttributes`，完全不依赖混淆名；可用 `FORCE_FALLBACK` 强制验证。
- 启动日志打印 Via 包名/版本与当前生效的路径。

### 变更
- 作用域与包名判断扩展为 `mark.via` + `mark.via.gp`。
- `versionCode` 2。

## [1.0.0] - 2026-10-09

### 新增
- 首个版本：Via 浏览器长按菜单改为**恒定从手指向下展开**。
- 下方空间不足时整张菜单自动上移，贴着可视区下沿，保证每一项都能点到。
- `CENTER_ON_FINGER` 开关：可切换为「菜单垂直居中于手指」。
- 仅作用于手指定位的菜单；工具栏/标签栏按钮的控件锚定菜单保持原行为。

### 修复
- 修正 `h0` / `i0` 标记 hook 未生效的问题（`findAndHookMethod` 的 callback 参数位置错误）。
- 去掉「布局后自校正」：入场动画期间与系统窗口夹取时 `getLocationOnScreen()` 不可信，会带偏位置。

### 说明
- 在 OnePlus 13 (Android 16) + KernelSU/Zygisk Next/LSPosed 上实测通过，Via 7.3.4 (versionCode 20260920)。
- 本项目由 **DeepSeek** 辅助完成（反编译定位、hook 逻辑、工程化）；DeepSeek 与本项目无隶属或背书关系。
