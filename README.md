# NEON//SCOPE

> 第三方 Fork 发布物
>
> 本项目是 [Tatsukini/Tatsukini-NEON-SCOPE-Audio-Visualization](https://github.com/Tatsukini/Tatsukini-NEON-SCOPE-Audio-Visualization)（**NEON//SCOPE**，实时音频 / MIDI 可视化工作台）的**第三方安卓移植分支**，与官方（Tatsukini）无隶属关系。
>
> - **显示名称**：`NEON//SCOPE`
> - **版本串**：`V0.1.4_AndroidPort_03`
> - **基于上游**：稳定版 `V0.1.4`（commit `a718266ec1b07244ea23f43e4d236ce4cb6b5870`）
> - **许可证**：GPL-3.0-or-later（原样保留，见 [LICENSE](LICENSE)）

---

## 一、这是什么

把 NEON//SCOPE 桌面版（C# WinForms + WebView2 壳 + 纯 Web 前端）移植到 Android 的**原生壳工程**：

- 前端引擎**零改动**内嵌 APK（`app/src/main/assets/web/`）：21 个可视化模块、MIDI 钢琴卷帘、WebGL 背景等全部可用
- 原生层：`WebViewAssetLoader` 以 `https://appassets.androidplatform.net` 提供本地资产（安全上下文，ES Module / Web Audio / WebCodecs 均正常工作）
- 本分支在交互层新增了**移动端触屏界面**（`mobile.html` / `styles-mobile.css` / `js/mobile-app.js`），桌面版界面仍保留（`index.html`）

## 二、相对上游的改动

| # | 改动 | 说明 |
| --- | --- | --- |
| 1 | 安卓原生壳 | Java WebView 壳：SAF 文件导入、下载桥接、沉浸式全屏、返回键映射 |
| 2 | 移动端触屏界面 | Bottom Sheet 面板、Dock 播放条、长按/拖动手势、21 模块卡片库 |
| 3 | 三套界面主题 | NEON / MD3 / 类FL，主题同时作用于界面与舞台背景 |
| 4 | MP4 导出管线 | WebCodecs H.264/AAC 硬编码 + mp4-muxer 封装（WebView 的 MediaRecorder 不支持 MP4 容器且安卓无 FFmpeg） |
| 5 | 导出保存位置 | 视频写入内部存储 `NEOMVideo/`（需「所有文件访问」权限） |
| 6 | 性能调优 | FFT 默认 1024、背景性能渲染架构、切后台暂停渲染循环、导出默认 720P/30fps |

完整机器可读清单见 [FORK.json](FORK.json)。

## 三、安装与使用

1. 安装 `NEON-SCOPE-AndroidPort-V0.1.4_AndroidPort_03.apk`（Android 8.0+，debug 签名）
2. 首次启动会索取**所有文件访问权限**（用于把导出的视频写入 `内部存储/NEOMVideo`）
3. 首次打开自动载入演示音频 + 6 轨 MIDI

### 导出视频

- 格式选 **MP4（H.264 硬编码）** 得到真正 MP4；WebM 仍可用
- 导出为实时录制，耗时约等于成片时长
- 完成后保存在 `内部存储/NEOMVideo/`，相册与文件管理器可见

### 触屏操作（编辑模式 ✎）

- 单指拖动移动模块、拖四角缩放；长按呼出操作菜单；双击打开属性面板
- 底部 Dock：播放/暂停、时间轴拖动、模块库 / 图层 / 外观 / 导出四个入口

## 四、自行构建

要求：JDK 17+、Android SDK（Platform 36 / Build-Tools 36）、Gradle 8.10+（或直接用 Android Studio 打开本目录）。

```bash
# 1. 修改 local.properties 的 sdk.dir 指向你的 SDK
# 2. 构建
gradle assembleDebug
# 产物：app/build/outputs/apk/debug/app-debug.apk
```

## 五、分支信息与可验证性

- **上游仓库**：https://github.com/Tatsukini/Tatsukini-NEON-SCOPE-Audio-Visualization （稳定版频道；本分支克隆自其镜像仓库 ArchHfdq/Tatsukini-NEON-SCOPE-Audio-Visualization-Mobile-Edition）
- **基于的上游提交**：`a718266ec1b07244ea23f43e4d236ce4cb6b5870`
- **分支仓库**：见 [FORK.json](FORK.json) 的 `forkRepo` 字段（发布时请填入你的实际仓库地址）
- **联系**：见 `FORK.json` 的 `contact` 字段
- **版本串规则**：`V<上游版本>_<分支标识>_<序号>`，序号从 01 递增；上游版本号随每次同步上游而更新，不得篡改

## 六、许可

- 源代码遵循 **GPL-3.0-or-later**（与上游一致），LICENSE 未改动
- 本分支对上游的改动已在 [NOTICE](NOTICE) 中注明
- `assets/web/assets/` 下的示例音频、MIDI、字体与图片仍归各自作者所有，不适用 GPL（见上游 NOTICE）
- 本分支不使用「官方」「Official」等标识；如需以其他名称再分发本分支的衍生版本，请同样遵守上游的第三方分支命名规范
