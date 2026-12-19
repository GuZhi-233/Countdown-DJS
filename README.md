<p align="center">
  <img src="docs/images/release_header_5.0.0_dark.png" alt="倒计时·DJS V5 Preview" width="100%">
</p>

<p align="center">
  <a href="https://github.com/GuZhi-233/Countdown-DJS/releases/latest"><img src="https://img.shields.io/github/v/release/GuZhi-233/Countdown-DJS?label=release" alt="Release"></a>
  <a href="LICENSE"><img src="https://img.shields.io/github/license/GuZhi-233/Countdown-DJS" alt="License"></a>
  <img src="https://img.shields.io/badge/platform-Windows-2ea44f" alt="Windows">
  <img src="https://img.shields.io/badge/python-3.10%2B-blue" alt="Python">
</p>

# 倒计时 · DJS

上课前 2 分钟，桌面上的悬浮窗会展开提醒；下课时间到，按项目设置播放提示音。每个倒计时项目是一张独立悬浮窗，位置、大小、字体和背景分别保存。当前版本 <span style="color:#1F883D"><b>5.0.0</b></span>（V5 Preview），运行在 <span style="color:#1F883D">Windows 10 / 11 x64</span>。

> ZX 插件、Windows / Android 远控控制台放在附属仓库：
> **[Countdown-DJS-Addons](https://github.com/GuZhi-233/Countdown-DJS-Addons)**  
> Gitee 镜像：[Countdown-DJS-Addons](https://gitee.com/guzhi233/Countdown-DJS-Addons)

<p align="center">
  <img src="docs/images/main_dark.png" alt="深色悬浮窗" width="49%">
  <img src="docs/images/main_light.png" alt="浅色悬浮窗" width="49%">
</p>

<p align="center"><i>同一项目在深色与浅色下的实际渲染</i></p>

---

## 5.0.0 新功能

<h3><img src="docs/icons/sparkle.svg" width="20" height="20" align="absmiddle"> 插件系统 1.5 与 V5 扩展能力</h3>

- 插件系统升级到 1.5，插件 API 与宿主协议升级到 5，旧清单（api_version ≤ 5）与既有权限位保持兼容。
- 新增 5 个按需权限：`UI_THEME`、`UI_TAKEOVER`、`RENDER_PIPELINE`、`CONTENT_EXTEND`、`WIDGET_OVERLAY`，授权时列出风险与原因。
- 插件可以在主悬浮窗、全局视图或独立控件上锚定透明互动挂件，设置可点击区域让区域外鼠标穿透，气泡由宿主绘制并带有插件署名。
- 插件独立控件、倒计时渲染器、全屏倒计时、整窗渲染管线、皮肤预设、全局主题与界面接管都支持自定义预览；皮肤库可把插件只读预设另存为我的皮肤，并导出 `.djs-skin.json`。
- 插件可提供全局主题令牌与受限 QSS，也可以接管设置中心、项目编辑、全局视图、皮肤库、外观编辑、全屏外观与布局、帮助中心及通用弹窗；停用插件或关闭插件系统后立即回退并移除相关条目。
- 插件帮助条目归入独立分组，支持聚光引导；关闭插件系统或停用插件后，对应帮助条目与引导分组会立即从帮助中心移除。

<h3><img src="docs/icons/sliders.svg" width="20" height="20" align="absmiddle"> 触感反馈实验室</h3>

- 全局设置新增“触感反馈实验室”入口，可以实时开关点击反馈、拖动强度滑块、切换丰富 / 标准 / 精简档位，每次调整都会自动重放演示。
- 默认强度 15%、默认档位精简，强度经 `0.2 + 1.6 * sqrt(t)` 曲线映射，默认配置下即可清晰感知。
- 点击反馈覆盖按钮、卡片、列表行、标签页、下拉框、输入框、复选框、开关、滑块、帮助链接与天气、番茄钟挂件；快速连续点击时波纹缩小为指针附近的轻量波纹。
- 独立控件右键菜单新增 10%–100% 透明度滑块与“恢复 100%”，拖动实时预览，松手或关闭菜单后保存，插件远程控件同步生效。

<p align="center">
  <img src="docs/images/feedback_lab_dark.png" alt="触感反馈实验室" width="72%">
</p>

<h3><img src="docs/icons/gauge.svg" width="20" height="20" align="absmiddle"> 性能监视器</h3>

- 调试控制台（`~` 或 `` ` ``）工具栏新增“性能监控”开关，也可以输入 `perf on` / `perf off`。
- 开启后所有可见窗口右上角显示实时 FPS、1% Low、0.1% Low 与最近约 4 秒的 40 段帧率条形图，鼠标穿透，跟随深色 / 浅色主题，默认关闭且不写入配置。

<p align="center">
  <img src="docs/images/perf_monitor_dark.png" alt="调试控制台与性能监视器" width="82%">
</p>

<h3><img src="docs/icons/clock.svg" width="20" height="20" align="absmiddle"> 启动加载窗重制</h3>

- 未启用插件时，启动改为屏幕居中的 90×90 圆角卡片，主体为去背矢量沙漏图标，下方显示“加载中”，带轻微呼吸动效，关闭时淡出。
- 启用插件时显示 336×104 紧凑加载窗，阶段从“正在加载CAC插件系统”切换到“正在加载主程序”，展示当前插件、进度条与加载环；插件名过长以 `...` 截断，标题过长改为低速跑马灯滚动。

<p align="center">
  <img src="docs/images/startup_plugins_dark.png" alt="插件启动加载窗" width="46%">
  <img src="docs/images/startup_splash_dark.png" alt="启动加载悬浮窗" width="90">
</p>

<h3><img src="docs/icons/widgets.svg" width="20" height="20" align="absmiddle"> 帮助中心与多语言</h3>

- 帮助中心版本信息页顶部新增 V5 Preview 横幅：数字 5 由数千颗恒星组成，随主题切换配色；鼠标进入时指针附近的恒星翻转为互补色并被推离指针，移开后回到原位。
- 版本信息长条目按约 2000 字符一批加载，滑到底部时显示“正在加载”并继续追加。
- 界面、帮助中心与安装向导支持六种语言：中文、English (US)、English (UK)、Русский、日本語、한국어。

---

## 功能

<h3><img src="docs/icons/clock.svg" width="20" height="20" align="absmiddle"> 多项目与循环倒计时</h3>

- 每个项目一张独立悬浮窗，目标时间精确到分钟，新建项目默认 335×213。
- 自然日与工作日两种显示方式，内置中国法定节假日和调休数据；工作日时段支持全局默认与项目覆盖。
- 循环项目支持每周、每月、每年重复，自动计算下一次触发时间。
- 支持起始日、已过天数与逾期正计时，到期后继续显示已过时间。
- 支持到期闪烁、结束提示音与考试模式。
- 独立全局视图实时列出全部项目，可直接聚焦或编辑。
- 项目配置保存在 `data/countdown_config.json`，窗口位置与尺寸随项目一起保存。

<h3><img src="docs/icons/palette.svg" width="20" height="20" align="absmiddle"> 外观、皮肤与布局</h3>

- 背景支持纯色、图片（含 GIF）、渐变、动态壁纸和壁纸轮播。
- 动态背景共 5 种：星空、鼠标粒子、极光、天空、潮汐。极光与天空优先使用 OpenGL + GLSL，驱动不支持时回退 CPU。
- 皮肤库按项目保存，支持浅色 / 深色两套外观与跟随系统切换。
- 布局编辑器可拖拽元素、调整层级、吸附网格、用方向键微调位置与大小。
- 项目名称、倒计时、静态文字等元素可分别设置字体、颜色、透明度、描边、阴影和背景。

<img src="docs/images/editor_dark.png" alt="布局编辑器" width="100%">

<h3><img src="docs/icons/maximize.svg" width="20" height="20" align="absmiddle"> 全屏与独立控件</h3>

- 一键进入全屏，动态壁纸可选 30 / 60 / 120 帧与四档画质。
- 全屏布局按背景类型分别保存，切换背景时恢复各自的位置。
- 全屏内可以直接选中元素、拖动、缩放、调整透明度和显隐。
- 支持翻页时钟与登机牌样式的全屏信息布局。
- 天气、番茄钟、诗词三类独立控件可脱离主窗口存在，支持拖动、缩放、置顶、鼠标穿透、透明度调节和移除。

<img src="docs/images/fullscreen_tide.png" alt="全屏潮汐布局" width="100%">

<h3><img src="docs/icons/shield.svg" width="20" height="20" align="absmiddle"> 插件系统与安全中心</h3>

- CAC 插件系统 1.5 支持动态背景、桌面挂件、设置页、卡片插槽、事件钩子、透明互动挂件、界面接管、整窗渲染管线与公开服务。
- 插件运行在独立子进程，清单 v2 把权限分为基础权限与按需权限；插件 API 与宿主协议版本为 5。
- 共 31 个权限位，覆盖文件、网络、命令、剪贴板、注册表、开机启动、环境变量、界面主题、界面接管、渲染管线、内容扩展与透明挂件等能力。
- 安全中心有 8 个标签页：拦截记录、放行记录、文件操作、插件权限管理、敏感记录、插件日志、防护管理、信任模式。
- 插件系统默认关闭。插件文件放入 `plugins` 目录后，需要在设置中手动启用并授权。
- 官网账号登录令牌在 Windows 上使用 DPAPI 加密存储，非 Windows 平台优先使用系统密钥环。

<p align="center">
  <img src="docs/images/permission_dark.png" alt="深色插件权限申请" width="49%">
  <img src="docs/images/permission_light.png" alt="浅色插件权限申请" width="49%">
</p>

<h3><img src="docs/icons/phone.svg" width="20" height="20" align="absmiddle"> 教室远程控制（附属仓库）</h3>

- ZX 插件安装到主程序 `plugins` 目录，电脑端监听 `48700` 端口并通过 `48690` 端口广播发现。
- 配套 ZX 插件 2.1.0 已适配 5.0.0 的插件 API 5 与按需权限，可从 [附属仓库 Releases](https://github.com/GuZhi-233/Countdown-DJS-Addons/releases/latest) 下载。
- Windows 与 Android 控制台可同时连接多台电脑，分别修改课程表。
- 教师通知支持单台发送，也支持勾选多台群发。
- 已配对设备启动时自动重连，设备详情里可以改备注、重连或解除配对。
- 主程序安装包不包含 ZX 插件，需要从附属仓库单独下载。

<h3><img src="docs/icons/terminal.svg" width="20" height="20" align="absmiddle"> 调试、托盘与数据</h3>

- 设置界面按 `~` 或 `` ` `` 呼出调试控制台，支持 Python 表达式、Tab 补全和 20 多个内置命令，可用 `perf` 打开性能监视器。
- 托盘菜单可显示 / 隐藏所有窗口、重置窗口位置、切换鼠标穿透与考试模式、更新假期数据。
- 支持开机启动与联网校时；校时启动后执行一次，之后每 30 分钟校准一次。
- 备份与还原会把项目、皮肤、壁纸列表和独立控件写入 `data/backups/`。
- 界面与帮助中心支持中文、English (US)、English (UK)、Русский、日本語、한국어六种语言，部分界面需要重启后生效。

<p align="center">
  <img src="docs/images/settings_global_dark.png" alt="深色全局设置" width="49%">
  <img src="docs/images/settings_global_light.png" alt="浅色全局设置" width="49%">
</p>

<h3><img src="docs/icons/folder.svg" width="20" height="20" align="absmiddle"> 内置帮助</h3>

- 帮助中心包含 8 个分组、52 个主题，覆盖倒计时、外观、全屏、插件、安全中心和常见问题。
- 帮助正文随界面语言切换，六种语言各有一份完整帮助文档，支持深色与浅色主题。
- 帮助中心支持插件注入多语言条目与聚光引导，插件停用后自动移除。
- 插件开发示例提供可直接运行的课堂提醒插件，包含清单 v2、卡片插槽、设置页和按需权限。

<p align="center">
  <img src="docs/images/help_dark.png" alt="深色帮助中心" width="49%">
  <img src="docs/images/help_light.png" alt="浅色帮助中心" width="49%">
</p>

---

## 下载与安装

| 内容 | 地址 |
| --- | --- |
| 主程序安装包 5.0.0 | [GitHub Releases](https://github.com/GuZhi-233/Countdown-DJS/releases/latest) |
| 校验值 `SHA256SUMS.txt` | [GitHub Releases](https://github.com/GuZhi-233/Countdown-DJS/releases/latest) |
| ZX 插件 2.1.0、Windows / Android 控制台 | [附属仓库 Releases](https://github.com/GuZhi-233/Countdown-DJS-Addons/releases/latest) |

- 系统：Windows 10 / 11 x64。
- 运行库：需要 Visual C++ 2015-2022 x64。
- 安装位置：默认 <b>C:\DJS</b>，需要管理员权限，会弹出 UAC。
- 安装向导支持中文、English (US)、English (UK)、Русский、日本語、한국어六种语言，包含 MIT License 授权页面。
- 安装前会提示：<span style="color:#B42318"><b>如果安装失败，请尝试关闭安全软件。</b></span>
- 主程序采用<b>单文件打包</b>，`data` 目录随安装包安装，配置与帮助文件保存在该目录。
- 5.0.0 正式发布提供安装程序 `DJS_Setup_5.0.0.exe` 与 `SHA256SUMS.txt`，不提供便携版 ZIP。安装包约 <b>115 MB</b>。
- `DJS.exe` 与安装包已补充版本信息，并使用本地自签名证书签名。该证书未经过受信任 CA，火绒等安全软件仍可能误报，详见“已知限制”。

安装后从桌面或开始菜单启动。ZX 插件与控制台按附属仓库 README 的步骤单独安装。

---

## 从源码运行

```bash
git clone https://github.com/GuZhi-233/Countdown-DJS.git
cd Countdown-DJS
pip install -r requirements.txt
python src/djs_pyqt6.py
```

请从仓库根目录运行。程序会在当前目录读取 `data`，并自动创建 `plugins` 目录。

可选依赖：

- `numpy`：极光背景的 CPU 回退渲染
- `Pillow`：图片背景增强
- `chinese_calendar`：节假日数据回退
- `psutil`：调试控制台的性能监控命令

---

## 已知限制

- 主程序只提供 Windows 桌面端；Android 端目前只有远控控制台，不是独立的倒计时应用。
- 远程控制要求手机 / 电脑与教室电脑在同一局域网。端口被防火墙拦截时无法连接。
- 插件系统默认关闭，没有在线插件市场。插件需要自行放入 `plugins` 并授权。
- GPU 动态背景依赖 OpenGL 3.3。显卡驱动不支持时自动回退 CPU，帧率会下降。
- 不提供云同步和账号体系，配置只保存在本机。
- 火绒可能把 PyInstaller 单文件启动器报为 `Trojan/Python.ShellLoader.am`，这是对打包器的通用误报。安装前已提示关闭安全软件，误报反馈也在跟进中；遇到拦截时请将 `C:\DJS` 加入信任区。
- 卸载程序会删除安装时写入的文件，但不会自动删除你自己创建的项目配置与备份。

---

## 目录结构

| 路径 | 内容 |
| --- | --- |
| `src/djs_pyqt6.py` | 主程序 |
| `data/` | 六语言帮助与词表、诗词、节假日、提示音、背景预览 |
| `docs/` | 截图、SVG 图标与设计文档 |
| `tools/` | 版本号与打包脚本 |
| `archive/legacy/` | 历史版本主程序 |

---

## 开发与打包

升级版本号：

```bash
python tools/bump_version.py 5.0.1
```

构建 Windows 安装包与便携版（需要 PyInstaller 和 Inno Setup 6）：

```powershell
powershell -ExecutionPolicy Bypass -File tools/package/build_main.ps1
```

产物输出到 `dist/installer/`：

- `DJS_Setup_<版本>.exe`
- `DJS_Portable_<版本>.zip`

---

## 反馈与贡献

- Gitee Issues：https://gitee.com/guzhi233/countdown---djs/issues
- GitHub Issues：https://github.com/GuZhi-233/Countdown-DJS/issues
- 邮箱：guzhiawa@qq.com

提交代码前请阅读 [CONTRIBUTING.md](CONTRIBUTING.md)。

---

## 更新日志

完整记录见 [CHANGELOG.md](CHANGELOG.md)。

### 5.0.0

- 插件系统 1.5、插件 API 与宿主协议 5，新增 5 个按需权限，支持透明互动挂件、插件预览、全局主题与界面接管、渲染管线接管、插件帮助与聚光引导。
- 新增性能监视器：调试控制台工具栏开关或 `perf on` / `perf off`，窗口右上角显示 FPS、1% Low、0.1% Low 与帧率条形图。
- 新增触感反馈实验室：实时调整点击反馈开关、强度与动效档位，默认强度 15%、精简档位。
- 独立控件右键菜单新增 10%–100% 透明度滑块与恢复 100%。
- 启动加载窗重制为紧凑圆角卡片；帮助中心版本信息页新增 V5 Preview 恒星横幅，长日志分批加载。
- 界面、帮助中心与安装向导支持中文、English (US)、English (UK)、Русский、日本語、한국어六种语言。
- 修复插件接管界面滚动不重绘、插件帮助条目停用后残留、插件控件重复重建卡顿等问题。

### 4.8.4

- 修复安装路径含“·”时复选框勾选状态、下拉箭头与滚动箭头显示异常。
- 修复反复开关插件系统或安全中心后插件启用无效、界面不注册的问题。

### 4.8.3

- 新建项目默认悬浮窗尺寸调整为 335×213。
- 安装包、便携版与 SHA256 校验值重新构建并签名。

### 4.8.2

- 英文帮助 4.5.5–4.0.7 旧日志重新翻译，删除重复的 4.8.0 条目。
- 玻璃与磨砂的高光、亮边和阴影整体柔化。

### 4.8.0

- 插件权限隔离、SDK 代理与反射硬拦截，新增 `ENV_WRITE`。
- 修复插件宿主、项目编辑、设置中心与全局视图问题。
- 插件系统 1.0、插件 API 4、宿主协议 4、配置版本 11。

### 4.7.0

- 插件可替换倒计时渲染器、扩展项目类型、共享跨插件数据。
- 新增 `PROJECT_TYPE` 权限与受限 Qt 事件桥。

### 4.6.0

- 统一倒计时快照，新增工作时段配置、起始日与逾期正计时。
- 新增独立全局视图与日内倒计时智能格式。

---

## 许可证

本项目使用 [MIT License](LICENSE)。

感谢反馈问题、提交建议和参与测试的朋友。
