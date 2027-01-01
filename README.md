<p align="center">
  <img src="docs/images/hero_header.jpg" alt="倒计时·DJS" width="100%">
</p>

<p align="center">
  <a href="https://github.com/GuZhi-233/Countdown-DJS/releases/latest"><img src="https://img.shields.io/github/v/release/GuZhi-233/Countdown-DJS?label=release" alt="Release"></a>
  <a href="LICENSE"><img src="https://img.shields.io/github/license/GuZhi-233/Countdown-DJS" alt="License"></a>
  <img src="https://img.shields.io/badge/platform-Windows-2ea44f" alt="Windows">
  <img src="https://img.shields.io/badge/python-3.10%2B-blue" alt="Python">
</p>

# 倒计时 · DJS

时间到，按项目设置播放提示音。每个倒计时项目是一张独立悬浮窗，位置、大小、字体和背景分别保存。当前版本 <span style="color:#1F883D"><b>5.1.0</b></span>（Official version），运行在 <span style="color:#1F883D">Windows 10 / 11 x64</span>。

> ZX 插件、Windows / Android 远控控制台放在附属仓库：
> **[Countdown-DJS-Addons](https://github.com/GuZhi-233/Countdown-DJS-Addons)**  
> Gitee 镜像：[Countdown-DJS-Addons](https://gitee.com/guzhi233/Countdown-DJS-Addons)

<p align="center">
  <img src="docs/images/main_dark.png" alt="深色悬浮窗" width="49%">
  <img src="docs/images/main_light.png" alt="浅色悬浮窗" width="49%">
</p>

<p align="center"><i>同一项目在深色与浅色下的实际渲染</i></p>

---

## 5.1.0 新功能

<h3><img src="docs/icons/sparkle.svg" width="20" height="20" align="absmiddle"> 动态背景改版</h3>

- 内置动态背景改为 5 种：潮汐、水墨流体、玻璃棱镜、机械时光、等高流线，全部由 CPU + QPainter 绘制并适配深浅色与 4K 屏幕；帧率与画质仍按背景分别保存。
- 水墨流体为静态高清画面叠加矢量朱砂印章，不启动刷新定时器；玻璃棱镜绘制三棱玻璃、光谱扇面、焦散与浮尘；机械时光由 10 枚按齿数比啮合的齿轮、表盘与桥板组成，全屏时表盘显示本地时间并切换为机械风格倒计时主文本；等高流线基于桂林—阳朔漓江真实高程数据，由 OpenGL 实时渲染 3D 喀斯特地形，支持左键拖动旋转与滚轮缩放，全屏时切换为地形测绘风格面板。
- 旧配置中指向已删除背景的项目、皮肤快照与全屏布局加载时自动回退到潮汐。

<p align="center">
  <img src="docs/images/bg_ink_dark.png" alt="水墨流体" width="49%">
  <img src="docs/images/bg_prism_dark.png" alt="玻璃棱镜" width="49%">
</p>
<p align="center">
  <img src="docs/images/bg_clockwork_dark.png" alt="机械时光" width="49%">
  <img src="docs/images/bg_contour_dark.png" alt="等高流线" width="49%">
</p>

<h3><img src="docs/icons/shield.svg" width="20" height="20" align="absmiddle"> 崩溃恢复窗口与安全模式</h3>

- 严重错误且程序确实停止运行时显示恢复窗口，展示错误摘要与完整堆栈，可一键打开 `crash.log`、`LOG.txt` 与数据目录，支持复制错误信息、重新启动或启动安全模式。
- 安全模式会写入禁用所有插件的配置并以 `--safe-mode` 重启；报错但程序仍在运行时沿用原提示框，不再提示“程序已停止运行”。

<p align="center">
  <img src="docs/images/crash_recovery_dark.png" alt="崩溃恢复窗口" width="66%">
</p>

<h3><img src="docs/icons/gauge.svg" width="20" height="20" align="absmiddle"> 性能监控按窗口统计</h3>

- 性能监视器改为统计每个窗口自身的实际绘制帧率，各窗口分别显示 FPS、1% Low、0.1% Low 与历史条形图；控制台新增 `perf windows`、`perf watch <索引>` 与 `perf all`。

<h3><img src="docs/icons/cloud.svg" width="20" height="20" align="absmiddle"> 天气、提示音与其他改进</h3>

- 和风天气迁移到新版 `/weather/v1/` 接口，统一使用 `X-QW-Api-Key` 请求头；单日请求上限 25 次；未指定城市时 Windows 优先尝试系统定位（GPS / Wi-Fi，需开启系统位置服务），失败后回退 IP 定位。
- 独立天气控件在设置中心保存 API Key、API Host 或切换天气源后立即刷新，不再停留在“未配置 API Key”提示。
- 结束提示音的自定义模式支持添加多个音频并下拉切换，可分别试听、编辑片段和移除；移除不删除磁盘文件，旧配置自动迁移。
- 帮助中心“重新观看引导”完整复现首次流程，重播中的示例项目只在内存中演示，不写入现有项目。
- 修复删除全部项目后新建项目仍残留“没有任何项目了”提示、全屏等高线右下角控制按钮被覆盖、退出全屏残留虚线选中框，以及插件页面失焦隐藏或 Traceback 等问题。

---

## V5 平台能力（5.0.0 起）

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

- 帮助中心版本信息页顶部横幅（Official version）：数字 5 由数千颗恒星组成，随主题切换配色；鼠标进入时指针附近的恒星翻转为互补色并被推离指针，移开后回到原位。
- 版本信息长条目按约 2000 字符一批加载，滑到底部时显示“正在加载”并继续追加。
- 界面、帮助中心与安装向导支持六种语言：中文、English (US)、English (UK)、Русский、日本語、한국어。

---

## 功能

<h3><img src="docs/icons/compass.svg" width="20" height="20" align="absmiddle"> 首次启动与引导</h3>

- 首次启动依次经过欢迎页、语言、外观（深浅色主题与主题配色）、字体、账号与加载页；在欢迎页或任一步关闭程序，下次启动从该页继续，完成或跳过后不再显示。
- 账号页先显示“正在连接官网…”，连接成功后显示登录 / 注册，也可以选择“暂不登录，继续”；登录前需勾选《用户协议》与《隐私政策》，条款在程序内的纸张阅读页打开；官网不可用时直接跳到加载页，不影响本地功能。
- 进入主界面后会播放新手引导，依次介绍添加与编辑项目、皮肤管理器与皮肤编辑、独立控件与全局视图、自定义外观、深浅色主题、开机自动启动、悬浮窗缩放、双击打开设置、鼠标穿透与从托盘恢复、帮助中心。
- 帮助中心左侧栏顶部提供“重新观看引导”，重播不会改变首次引导的完成状态。

<p align="center">
  <img src="docs/images/onboarding_welcome_dark.png" alt="首次启动欢迎页" width="72%">
</p>

<h3><img src="docs/icons/clock.svg" width="20" height="20" align="absmiddle"> 多项目与循环倒计时</h3>

- 每个项目一张独立悬浮窗，目标日期精确到分钟（勾选精确时间后到时分），新建项目默认 335×213。
- 自然日与工作日两种显示方式，内置中国法定节假日和调休数据；工作日时段支持全局默认与项目覆盖，内置上班、学生、白班、夜班、自由职业与自定义多时段预设。
- 循环项目支持每周、每月、每年重复，每月 31 号在小月自动取月末，每年 2 月 29 日在平年取 2 月 28 日，自动计算下一次触发时间。
- 支持起始日、已过天数与逾期正计时，可同时显示已过与剩余 / 逾期天数，到期后继续显示已过时间。
- 显示格式支持小数天、天 / 时 / 分、时 / 分 / 秒、智能格式与自定义模板，由每套皮肤分别保存。
- 假期数据支持多源回退（jsDelivr、Fastly、GitHub Raw、ghproxy），只在缺少年份时联网更新，内置数据覆盖 2027 年法定节假日与调休安排，节日名随界面语言显示。
- 独立全局视图实时列出全部项目的名称、目标时间、当前显示值、剩余工作日与节假日，可直接聚焦或编辑。
- 项目编辑可修改名称、目标日期与时间、项目类型、作息时间、起始日、结束提示音、插件渲染器以及插件扩展的项目类型。
- 项目配置保存在 `data/countdown_config.json`，窗口位置与尺寸随项目一起保存。

<h3><img src="docs/icons/palette.svg" width="20" height="20" align="absmiddle"> 外观、皮肤与布局</h3>

- 深浅色主题支持跟随系统、浅色、深色三种模式，切换后全部窗口立即生效；跟随系统时按 Windows 应用模式自动切换。
- 主题配色九套：暖橙（默认）、靛蓝、青绿、玫红、天蓝、紫罗兰、翡翠、青柠、石墨，每套各有深色与浅色两版；全局字体只作用于设置中心、对话框、菜单与按钮等界面文字，倒计时数字与诗词仍在皮肤中单独设置。
- 背景支持纯色、图片（JPG / PNG / BMP / GIF）、渐变、动态壁纸与透明（实验性）。纯色透明度小于 1 且圆角为 0 时启用 Windows 亚克力模糊；磨砂与玻璃采用 Qt 分层高光、折射亮边与内侧阴影，圆角在任意桌面背景下都能正确裁切。
- 动态背景共 5 种：潮汐、水墨流体、玻璃棱镜、机械时光、等高流线，适配深浅色主题与 4K 屏幕。帧率可选 30 / 60 / 120 FPS，画质分高 / 中 / 低，每个背景单独保存自己的设置；机械时光在全屏模式下显示本地时间并切换机械风格倒计时主文本，等高流线由 OpenGL 实时渲染 3D 喀斯特地形，支持拖动旋转与滚轮缩放，全屏时切换为地形测绘面板。旧配置中的已删除背景加载时自动回退到潮汐。
- 壁纸选择器可以管理图片列表并调整顺序，支持循环 / 随机 / 顺序切换、切换间隔、拉伸 / 自适应 / 居中 / 平铺四种填充方式与淡入淡出过渡，可应用到悬浮窗或直接设为系统桌面壁纸，支持双屏分别指定壁纸。
- 皮肤库按项目保存，可分别设计浅色 / 深色两套外观并一键同步到另一套，支持跟随系统切换；内置 Classic 皮肤不可编辑，自建皮肤可编辑、删除或另存，每套皮肤分别保存自己的倒计时显示格式。
- 皮肤与布局编辑器支持元素增删、画布拖拽、网格吸附、参考线与方向键微调，右侧属性分为字体、颜色、背景、通用、特效、布局六个标签页；可编辑项目名称、倒计时、静态文字、诗语轻扬、提示、天气挂件、番茄钟表盘、自定义文字 / 图片与装饰图形。
- 皮肤库支持导出 `.djs-skin.json`，可内嵌图片资源；插件提供的只读预设可以另存为我的皮肤。

<p align="center">
  <img src="docs/images/wallpaper_picker_dark.png" alt="壁纸选择器" width="72%">
</p>

<img src="docs/images/editor_dark.png" alt="布局编辑器" width="100%">

<h3><img src="docs/icons/maximize.svg" width="20" height="20" align="absmiddle"> 全屏与考试模式</h3>

- 一键进入全屏并自动隐藏其他窗口；鼠标移到右下角显示悬浮控制面板，可调整透明度、切换动态壁纸、调整帧率与画质。
- 全屏布局按背景类型分别保存，切换背景时恢复各自的位置；全屏内可以直接选中元素、拖动、缩放、调整透明度和显隐。
- 支持翻页时钟与登机牌样式的全屏信息布局；机械时光全屏时表盘显示本地时间并切换机械风格倒计时，等高流线全屏时切换为带高程标注、罗盘与比例尺的测绘风格倒计时面板。
- 考试模式可以设置考试名称、总时长（分钟 / 小时）、提示文字、是否启用翻页动画、翻页时钟主题（深色 / 浅色）与背景色；进入后全屏显示倒计时，支持暂停 / 继续，退出需要确认。

<p align="center">
  <img src="docs/images/exam_mode_dark.png" alt="考试模式设置" width="42%">
</p>

<img src="docs/images/fullscreen_tide.png" alt="全屏潮汐布局" width="100%">

<h3><img src="docs/icons/widgets.svg" width="20" height="20" align="absmiddle"> 桌面小组件与独立控件</h3>

- 天气：项目内是圆环 + 图标 + 温度 + 城市，外圈颜色随天气变化；独立控件是色标竖条 + 城市描述 + 窄体温度。天气源支持和风天气（自备 API Key 与 Host）与自定义 URL 模板（`{city}` 占位符）；启动 3 秒后、窗口显隐变化时以及之后每 30 分钟刷新，点击挂件可打开未来 7 天预报（逐小时气温、降水概率、AQI、穿衣指数）。未配置 API Key 时挂件会显示提示。
- 番茄钟：项目内表盘（表圈、60 格刻度、指针、循环节拍与相位圆点）与独立时间轴两种形态；默认专注 25 分钟、短休 5 分钟，长休时长与间隔可调，支持表盘配色、进度刻度、自动进入下一阶段与阶段提示音；单击开始 / 暂停，双击重置当前阶段，右键可跳到下一阶段或重置全部。
- 诗词：每个项目可以选择无、初级、中级、高级、课外五种来源，默认 15 分钟以打字机效果轮播，文字可以跟随背景自动反色；诗词库保存在 `data/poems.json`，可自行增删。
- 独立控件不挂在任何项目上，可放到桌面任意位置：按住控件拖动，滚轮缩放（每次 5%，单边最大 760 像素），拖四边与四角调整尺寸，位置与尺寸自动保存。
- 独立控件右键菜单包含置顶、鼠标穿透、配色模式（跟随系统 / 自动（日落）/ 深色 / 浅色）、透明度（10%–100% 滑块，可恢复 100%）、放大、缩小与移除控件；自动模式按日落时刻切换，取不到日落数据时按 20:00 至次日 08:00 为深色。

<h3><img src="docs/icons/mouse.svg" width="20" height="20" align="absmiddle"> 窗口交互</h3>

- 拖动悬浮窗空白区域移动，拖边缘或四角调整大小，触屏同样支持；双击悬浮窗打开设置；右键菜单包含设置、置顶、全屏模式、鼠标穿透、窗口锁定、关闭窗口与退出应用。
- 全部顶层窗口受边界保护：最多拖出屏幕窗口宽或高的一半，至少一半留在屏幕内，不会拖丢；托盘菜单提供“重置窗口位置”。
- 鼠标穿透开启后点击直接传给下层窗口，状态随项目保存；鼠标靠近窗口约 38 像素时窗口平滑变淡到约一半且不低于 32%，移开约 78 像素后恢复，不改写配置中的透明度。开启穿透后需从托盘菜单关闭，独立控件则要在添加控件对话框中移除后重新添加。
- 窗口锁定只禁止拖动与缩放，鼠标交互、右键菜单和内容显示不受影响，状态随项目保存。
- 托盘菜单可以显示 / 隐藏所有窗口与独立控件、重置窗口位置、打开全局视图、切换鼠标穿透与考试模式、更新假期数据。

<h3><img src="docs/icons/bell.svg" width="20" height="20" align="absmiddle"> 到期动画与提示音</h3>

- 项目到期只提醒一次，之后以及重启后保持静态“已到期”；修改目标日期或时间后会重新提醒一次。
- 到期动画：倒计时归零后字符从左到右逐个下滑淡出，红色“已到期”底色渐显，文字从上方滑入；文字稳定后红色圆角边框逐圈向外扩散并淡出，约 3–4 秒后停止发射新光圈，扩散范围不超出悬浮窗。
- 循环切换：到期进入下一周期时旧文本从左向右逐字滑出，新倒计时从右侧滑入；编辑日期保存后旧文字向左上方滑出，新倒计时从右下方滑入。
- 内置 8 种提示音：闹钟（渐响）、叮叮（双频）、嘟——（长音）、海浪潮汐、钢琴、电子合成、哔哔哔（急促）、风铃（柔和），响度已统一调低；可在项目编辑中关闭结束提示音。
- 自定义提示音支持 WAV / MP3 / OGG / FLAC 与多首音频：下拉列表中可切换、试听、编辑片段或移除，移除不会删除磁盘文件；编辑器可以绘制波形或拖动时间轴选择片段，使用 15 / 20 / 23 秒快捷时长、调整音量并试听，保存后只播放所选片段与音量。

<p align="center">
  <img src="docs/images/sound_editor_dark.png" alt="自定义提示音编辑器" width="62%">
</p>

<h3><img src="docs/icons/shield.svg" width="20" height="20" align="absmiddle"> 插件系统与安全中心</h3>

- CAC 插件系统 1.5 支持动态背景、桌面挂件、设置页、卡片插槽、事件钩子、透明互动挂件、界面接管、整窗渲染管线与公开服务。
- 插件运行在独立子进程，清单 v2 把权限分为基础权限与按需权限；插件 API 与宿主协议版本为 5。
- 共 31 个权限位，覆盖文件、网络、命令、剪贴板、注册表、开机启动、环境变量、界面主题、界面接管、渲染管线、内容扩展与透明挂件等能力。
- 权限授权支持四档时效：未授权、允许一次、本会话、永久允许，以及“拒绝并记住”；可在授权弹窗或安全中心修改，保存后立即同步到插件宿主进程。
- 安全中心有 8 个标签页：拦截记录、放行记录、文件操作、插件权限管理、敏感记录、插件日志、防护管理、信任模式；记录支持筛选、排序、查看详情与加入路径白名单。
- 信任模式（L4）按插件独立开启，需要图形验证码与风险确认；开启后放宽该插件的审计与路径白名单，但仍拦截未授权命令、程序受保护文件写入与危险模块导入，开启与撤销都会写入审计记录。
- 可选插件签名验证（Ed25519 `.py.sig`）默认关闭，未配置公钥时不能开启，开启后需重启生效。
- 插件系统默认关闭。插件文件放入 `plugins` 目录后，需要在设置中手动启用并授权；关闭插件系统或停用插件后，其界面、挂件与帮助条目会立即移除。

<p align="center">
  <img src="docs/images/permission_dark.png" alt="深色插件权限申请" width="49%">
  <img src="docs/images/permission_light.png" alt="浅色插件权限申请" width="49%">
</p>

<h3><img src="docs/icons/cloud.svg" width="20" height="20" align="absmiddle"> 官网账号、检查更新与问题反馈</h3>

- 官网地址为 `https://countdowndjs.traesite.cn`，可用环境变量 `DJS_OFFICIAL_SITE` 覆盖。官网账号用于检查更新、问题反馈、官网插件市场与账号管理，本地倒计时、皮肤、主题与插件配置不依赖账号。
- 设置页显示当前登录的官网账号，可以登录、切换账号或确认后退出登录；登录支持用户名或邮箱、密码与可选两步验证码，也可以从账号页或官网注册页注册。
- 检查更新读取官网最新已发布稳定版与构建号，弹窗显示版本号、构建号、强制更新与最低构建号要求，并提供“前往 123 云盘”与“打开 GitHub Releases”按钮；已是最新版本时提示当前版本与构建号。
- 问题反馈可在主程序内选择类型（问题反馈、功能建议、账号相关、插件相关、漏洞反馈、其他），填写标题与详细描述后直接提交到官网，处理进度可在官网个人中心查看。
- 官网不可用时进入维护状态：检查更新与登录按钮锁定并显示小锁，账号状态显示“官网维护中”，问题反馈改为打开帮助中心的“致谢与贡献”；官网恢复后重新打开设置中心即可解除锁定。
- 官网网页端还提供反馈中心、漏洞追踪器与插件市场，插件市场展示已审核插件的版本、兼容性与开发者下载页；主程序侧仍通过 `plugins` 目录安装插件。
- 登录令牌在 Windows 上使用 DPAPI 加密存储，非 Windows 平台优先使用系统密钥环；不提供配置云同步，配置只保存在本机。

<p align="center">
  <img src="docs/images/official_login_dark.png" alt="登录官网账号" width="42%">
</p>

<h3><img src="docs/icons/phone.svg" width="20" height="20" align="absmiddle"> 教室远程控制（附属仓库）</h3>

- ZX 插件安装到主程序 `plugins` 目录，电脑端监听 `48700` 端口并通过 `48690` 端口广播发现。
- 配套 ZX 插件 2.1.1 适配主程序 5.1.0，可从 [附属仓库 Releases](https://github.com/GuZhi-233/Countdown-DJS-Addons/releases/latest) 下载。
- Windows 与 Android 控制台可同时连接多台电脑，分别修改课程表。
- 教师通知支持单台发送，也支持勾选多台群发。
- 已配对设备启动时自动重连，设备详情里可以改备注、重连或解除配对。
- 主程序安装包不包含 ZX 插件，需要从附属仓库单独下载。

<h3><img src="docs/icons/terminal.svg" width="20" height="20" align="absmiddle"> 调试、托盘与数据</h3>

- 在设置界面按 `~` 或 `` ` `` 呼出调试控制台：支持交互式 Python 表达式、命令历史、Tab 补全与 20 多个内置命令，例如 `perf`、`perf_info`、`theme_info`、`app_info`、`list_threads`、`backup_config`、`open_settings`、`clear_cache` 与 `test`；工具栏可以切换日志转发与性能监控。
- 日志等级分 0–3 四档（关闭、错误 / 警告、普通信息、详细调试），日志大小上限可选 256 KB、512 KB、1 MB、2 MB、5 MB，默认 1 MB，超过上限会自动清理并删除旧日志；日志文件为 `data/LOG.txt`。
- 支持开机启动与联网校时；校时在启动时执行一次，之后每 30 分钟校准一次，也可在全局设置点击“立即校时”，采用请求往返时间的一半做补偿；网络不可用时自动回退到本机时间，校准结果同时用于工作日、到期判断、番茄钟与全局视图。
- 备份与还原会把项目、皮肤、壁纸列表和独立控件写入 `data/backups/`，恢复后需要重启应用；自定义图片与音频保存在 `data/user/`。
- 界面与帮助中心支持中文、English (US)、English (UK)、Русский、日本語、한국어六种语言，部分界面需要重启后生效。

<p align="center">
  <img src="docs/images/settings_global_dark.png" alt="深色全局设置" width="49%">
  <img src="docs/images/settings_global_light.png" alt="浅色全局设置" width="49%">
</p>

<h3><img src="docs/icons/folder.svg" width="20" height="20" align="absmiddle"> 内置帮助</h3>

- 帮助中心包含 8 个分组、52 个主题，覆盖倒计时、外观、全屏、插件、安全、常见问题、快捷键与关于，左侧为分组导航，左侧栏顶部可以“重新观看引导”。
- 帮助正文随界面语言切换，六种语言各有一份完整帮助文档，支持深色与浅色主题。
- 帮助中心支持插件注入多语言条目与聚光引导，插件停用后自动移除。
- “关于”分组包含版本信息、致谢与贡献、官网账号与检查更新、官网维护与反馈；版本页顶部有 Official version 横幅，更新日志支持分批加载。
- 插件开发示例提供可直接运行的课堂提醒插件，包含清单 v2、卡片插槽、设置页和按需权限。

<p align="center">
  <img src="docs/images/help_dark.png" alt="深色帮助中心" width="49%">
  <img src="docs/images/help_light.png" alt="浅色帮助中心" width="49%">
</p>

---

## 下载与安装

| 内容 | 地址 |
| --- | --- |
| 主程序安装包 5.1.0 | [GitHub Releases](https://github.com/GuZhi-233/Countdown-DJS/releases/latest) |
| 校验值 `SHA256SUMS.txt` | [GitHub Releases](https://github.com/GuZhi-233/Countdown-DJS/releases/latest) |
| ZX 插件 2.1.1、Windows / Android 控制台 | [附属仓库 Releases](https://github.com/GuZhi-233/Countdown-DJS-Addons/releases/latest) |

- 系统：Windows 10 / 11 x64。
- 运行库：需要 Visual C++ 2015-2022 x64。
- 安装位置：默认 <b>C:\DJS</b>，需要管理员权限，会弹出 UAC。
- 安装向导支持中文、English (US)、English (UK)、Русский、日本語、한국어六种语言，包含 MIT License 授权页面。
- 安装前会提示：<span style="color:#B42318"><b>如果安装失败，请尝试关闭安全软件。</b></span>
- 主程序采用<b>单文件打包</b>，`data` 目录随安装包安装，配置与帮助文件保存在该目录。
- 5.1.0 正式发布提供安装程序 `DJS_Setup_5.1.0.exe` 与 `SHA256SUMS.txt`，不提供便携版 ZIP。安装包约 <b>131 MB</b>。
- `倒计时.exe` 与安装包已补充版本信息；当前构建未做代码签名，火绒等安全软件可能对 PyInstaller 单文件打包器误报，详见“已知限制”。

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

- `numpy`：等高流线高程数据、横幅星光与插件背景渲染
- `Pillow`：图片背景增强
- `chinese_calendar`：节假日数据回退
- `psutil`：调试控制台的性能监控命令

---

## 已知限制

- 主程序只提供 Windows 桌面端；Android 端目前只有远控控制台，不是独立的倒计时应用。
- 远程控制要求手机 / 电脑与教室电脑在同一局域网。端口被防火墙拦截时无法连接。
- 插件系统默认关闭，主程序内没有插件商店；官网提供插件市场页面，插件文件仍需放入 `plugins` 并授权。
- 等高流线依赖 OpenGL 3.3。OpenGL 不可用时回退为渐变底与图廓绘制，无法交互旋转缩放。
- 不提供配置云同步；官网账号用于检查更新、问题反馈与官网插件市场，项目、皮肤、主题与插件配置只保存在本机。
- 独立控件开启鼠标穿透后无法通过自身右键菜单恢复，需要在“添加独立控件”对话框中移除后重新添加。
- 火绒可能把 PyInstaller 单文件启动器报为 `Trojan/Python.ShellLoader.am`，这是对打包器的通用误报。安装前已提示关闭安全软件；遇到拦截时请将 `C:\DJS` 加入信任区。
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

### 5.1.0

- 动态背景改为潮汐、水墨流体、玻璃棱镜、机械时光、等高流线五种，旧配置自动回退到潮汐。
- 新增崩溃恢复窗口与安全模式；报错但程序仍在运行时沿用原提示框并去掉“程序已停止运行”。
- 性能监视器改为按窗口统计实际绘制帧率，支持 `perf windows`、`perf watch <索引>` 与 `perf all`。
- 和风天气迁移 v1 接口并支持 Windows 系统定位，单日请求上限 25 次；独立天气控件保存配置后立即刷新。
- 自定义提示音支持多首音频切换、试听、编辑与移除；引导重播完整复现首次流程。
- 修复全屏等高线控制面板被覆盖、退出全屏残留编辑遮罩、项目列表空状态提示残留等问题。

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
