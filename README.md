# 搞机工具箱 Web - 网页版 Android 玩机工具
<br><p align="center" ><a href="https://trendshift.io/repositories/343132?utm_source=trendshift-badge&amp;utm_medium=badge&amp;utm_campaign=badge-trendshift-343132" target="_blank" rel="noopener noreferrer"><img src="https://trendshift.io/api/badge/trendshift/repositories/343132/daily?language=HTML" alt="CzJam%2Fgjgjxweb | Trendshift" width="250" height="55"/></a></p><br>

《搞机工具箱》是一款ADB图形化工具。

本项目移植于个人开发的 [《搞机工具箱》PC版](https://www.bilibili.com/video/BV1QvHhzLELb) 。借助 [Tango](https://github.com/yume-chan/ya-webadb) 实现了 WebADB，并通过 [xterm.js](https://github.com/xtermjs/xterm.js) 打通 Android 原生 Shell 交互式终端，可运行在基于Chromium内核的浏览器中，实现免下载、免安装的跨平台使用体验。

当前版本：**v1.1.0**（2026-12-19）。本版新增「手机控制」网页投屏入口，改动说明见 [更新日志](#更新日志)。

### <p align="center" ><a href="https://www.bilibili.com/video/BV1TB456ZEoo">使用教程</a>&emsp;&emsp;<a href="https://czjam.github.io/gjgjxweb/">在线体验</a></p>

## 功能

| 页面 | 主要功能 |
| --- | --- |
| 主页 | 设备与系统信息、CPU 频率、主板 ID 隐藏、重启、关机、重启至 Bootloader / Fastbootd / Recovery / EDL |
| 手机控制 | 跳转到同目录 `scrcpy/` 的网页投屏页：画面投屏、触控操作、可选声音转发、虚拟键盘、拖拽传文件、文本与剪贴板互通 |
| 软件管理 | 包名与前台活动读取、启用/禁用、运行、强行停止、卸载与保留数据卸载、清除数据、软件信息、恢复系统软件、卸载锁定、操作记录、Google 套件批量管理 |
| 安装与文件传输 | APK 安装、拆分 APK 安装、推送文件、提取安装包 |
| 显示控制 | 分辨率、显示密度（DPI / dp）、按键模拟、截图 |
| 系统界面 | 状态栏图标隐藏、时钟与快捷设置、沉浸模式、Wi-Fi 网络检测相关设置 |
| 电池管理 | 电池信息、电池参数模拟与恢复、定时统计、可选功率记录、CSV 导出 |
| 无极调节 | 字体大小倍数、窗口/过渡/程序动画倍率、自动锁屏时间 |
| 控机脚本 | 脚本编辑与导入导出、命令插入、文件关联、部分 BAT 语法解释执行 |
| ADB 终端 | Android Shell 交互会话、ANSI 显示、命令历史、补全、复制、清屏与中断 |
| 软件设置 | 默认启动页、主题配色、界面缩放、CPU 更新间隔、文件接收路径、安装与截图选项、设置导入导出 |

当前界面提供 **USB 有线连接**。功能是否生效取决于设备的 Android 版本、ROM 和 ADB Shell 权限。进入 Fastboot 的按钮仅发送重启命令，本工具暂不提供 Fastboot 刷机功能。

### 手机控制（网页投屏）

「手机控制」位于左侧功能导航的第二项（主页下方），点击后打开同目录 `scrcpy/` 中的投屏页。投屏页是独立页面，同样通过 USB + WebUSB 直接连接手机，不经过任何远程服务。

- **画面**：H.264 视频流（默认 8 Mbps），清晰度可选 流畅 960p / 均衡 1280p / 清晰 1600p / 原始分辨率，帧率可选 30 / 45 / 60 / 90 / 不限。
- **触控**：在画面上点击、长按、滑动即可操作手机；顶部提供返回、桌面、任务、电源、音量 ± 六个按键。
- **声音**：可把手机声音转发到电脑（Opus 128 kbps），并可选让手机同时外放。
- **键盘与文本**：默认启用虚拟硬件键盘（UHID），不触发手机输入法；也可把电脑剪贴板内容粘贴到手机，或把手机内容复制回电脑。
- **传文件**：把文件拖到页面上松手，即推送到手机 `/sdcard/Download`（保留文件夹层级）。
- **辅助面板**：可展开声音、ADB 命令、日志、设备信息四个面板；页面还会在手机熄屏或处于安全界面时给出提示层。
- **兼容模式**：浏览器不支持 WebCodecs 解码时，会自动退回逐帧截屏模式，画面刷新率明显降低。

投屏页首次使用时会把内置的 scrcpy-server（3.3.3，约 90 KB）推送到手机的 `/data/local/tmp/`，因此第一次连接会稍慢。

> 工具箱与投屏页都会独占手机的 ADB 接口，**同一台手机不能同时在两个页面里连接**。从一个页面跳到另一个页面时，请先在原页面断开设备，或直接关闭原标签页。

## 快速开始

### 使用条件

- 使用支持 WebUSB 的 Chrome 或 Edge 或 其他基于Chromium内核的浏览器（不分操作系统，手机安装Chrome也能用）。
- 手机开启开发者选项和 USB 调试，使用 USB 数据线连接电脑。
- 通过本机 `localhost` / `127.0.0.1`、`file://` 打开的 `docs/index.html`，或 HTTPS 网站访问页面。
- Windows 需要能够正常识别手机的 ADB USB 接口，且手机端同意授权请求。
- 使用「手机控制」的投屏功能需要浏览器支持 **WebCodecs**（Chrome / Edge 94 及以上）；不支持时只能使用逐帧模式。

源码里包含两套页面：根目录的**分离版**（`index.html` + `css/` + `js/` + `scrcpy/`）和 `docs/` 下的**整合版**（单 HTML，内联全部依赖）。两套页面不是用来混着部署的，**本项目只推荐下面两种用法**：

| 方式 | 用法 | 适合 |
| --- | --- | --- |
| 方式一 | 浏览器直接打开 `docs/index.html` | 自己在本机用，不想装环境 |
| 方式二 | 把根目录全部文件上传到服务器，删掉 `docs/` | 放到网上给别人访问 |

### 方式一：浏览器本地直接运行 `docs/`

1. 解压完整项目，保持目录结构不变。
2. 用 Chrome 或 Edge 直接打开 `docs/index.html`（双击即可）。
3. 点击「连接设备」，在浏览器中选择手机；首次连接时在手机上确认 USB 调试授权。
4. 需要投屏时点左侧导航的「手机控制」，进入 `docs/scrcpy/index.html` 后再点一次「连接手机 (USB)」。

`docs/index.html` 已内联 CSS、JavaScript 与全部第三方依赖，不需要安装 Node.js，也不需要起本地服务器。唯一的外部文件是投屏页，所以 `docs/scrcpy/` 必须和 `docs/index.html` 放在一起，不要只拿走单个 HTML 文件。

如果个别浏览器策略不允许在 `file://` 下弹出 USB 设备授权，就在 `docs` 目录里起一个最简静态服务再访问，例如：

```powershell
cd D:\server\docs
python -m http.server 8124
```

然后打开 [http://127.0.0.1:8124](http://127.0.0.1:8124)。这只影响访问地址，不影响文件摆放。

### 方式二：上传到服务器 / 静态托管（公开访问）

**把源码根目录的全部文件一起上传，并删除 `docs/` 文件夹。**

`docs/` 是整合版副本，内容与根目录重复；传到服务器上只会在站点里多出一份容易被搜索引擎抓到、以后又忘记同步的旧页面。

上传清单：

```text
index.html          # 入口
css/                # 样式
js/                 # 脚本与本地第三方依赖（含 js/vendor/）
scrcpy/             # 手机控制投屏页（app.bundle.js 与 vendor/scrcpy-server.js）
favicon.ico         # 站点图标
README.md / LICENSE # 可选
```

- `scrcpy/` 必须一起上传，否则「手机控制」入口会 404。
- 第三方依赖已在 `js/vendor/` 内，运行时不需要从 CDN 拉取，也不需要部署 ADB 后端。
- 对外提供服务时使用 HTTPS。本机回环地址属于浏览器认可的可信来源，因此本地开发可以用 HTTP。参见 [MDN：安全上下文](https://developer.mozilla.org/en-US/docs/Web/Security/Defenses/Secure_Contexts)。
- JavaScript 应返回有效的 JavaScript MIME 类型，例如 `text/javascript`；CSS 应返回 `text/css`。不要统一返回 `application/octet-stream`。
- 如果自行改为 CDN 引用，脚本、样式与模块依赖同样要用 HTTPS，避免被浏览器按混合内容屏蔽。
- 仓库若附带 `server.cjs`，它只是本地起服务的可选小工具；上面两种用法都不需要它。

#### 部署到子目录

整套页面使用相对路径，可以放在域名的任意子目录（如 `https://example.com/gj/`）下运行：

- 保持 `index.html`、`css/`、`js/`、`scrcpy/` 的相对位置不变即可，不需要改代码里的路径。
- 访问地址建议带上结尾斜杠（`/gj/`）。如果服务器在访问 `/gj` 时不做 301 补斜杠，页面会自动纠正一次基础路径，避免资源被解析到域名根目录。
- 若服务器用伪静态把 `/gj/*` 重写到根目录的 `index.html`，页面样式和脚本会全部加载失败——这属于服务端规则问题，需要把重写目标改成子目录内的文件（如 `try_files $uri $uri/ /gj/index.html`）。
- 静态资源带有 `?v=` 版本参数，更新 `js/`、`css/` 后可调整该参数强制刷新缓存。

WebUSB 的授权和使用条件可参考 [Chrome WebUSB 文档](https://developer.chrome.com/docs/capabilities/usb)。

## 目录结构

```text
.
├── index.html                 # 页面结构与模块入口
├── README.md                  # 项目说明
├── LICENSE                    # 项目 GPLv3 许可证全文
├── server.cjs                 # 本地静态服务器（Node.js 标准库）
├── LICENSE-Tango.txt          # Tango 相关组件许可
├── LICENSE-xterm.txt          # xterm.js 相关组件许可
├── assets/
│   └── favicon.svg            # 页面图标
├── docs/                      # 整合版（方式一本地直接打开；方式二上传服务器时不要带上）
│   ├── index.html             # 完整本地运行文件（整合版，单文件）
│   └── scrcpy/                # 整合版使用到的投屏页
├── scrcpy/                    # 手机控制（网页投屏）
│   ├── index.html             # 投屏页结构与样式
│   ├── app.bundle.js          # 投屏前端打包产物（WebUSB、scrcpy 客户端、解码器、触控与键盘注入）
│   └── vendor/
│       └── scrcpy-server.js   # 内嵌的 scrcpy-server 3.3.3（Base64，运行时推送到手机执行）
├── css/
│   ├── styles.css             # 工具箱样式
│   └── xterm.css              # 终端样式
└── js/
    ├── app.js                 # 页面初始化、交互、连接状态与设置
    ├── core.js                # 命令执行与各功能逻辑
    ├── transport.js           # Tango / WebUSB 连接与传输
    ├── terminal.js            # 交互式终端会话
    ├── batch.js               # BAT 语法子集解释器
    └── vendor/                # 本地第三方依赖
```

## 终端与脚本

### ADB 终端

终端连接的是手机上的 Android Shell，可直接输入 Shell 命令：

```sh
getprop ro.product.model
wm size
settings get system font_scale
```

同一连接中的终端会话保留当前目录和环境变量；切换页面不会重新创建会话。历史记录和补全由设备上的 Shell 提供，`Ctrl+C` 可中断正在运行的命令。断开设备或重新启动终端会结束当前会话。

### BAT 脚本

控机脚本通过 JavaScript 解释部分 BAT 语法，将其中的 ADB 操作转换为浏览器端调用，**不会启动 Windows 的 `cmd.exe` 或执行电脑上的 EXE**。

例如，可以导入并执行以下脚本：

```bat
@echo off
echo 读取设备型号
adb shell getprop ro.product.model
timeout /t 1
adb shell wm size
```

支持的语法包括 `echo`、`rem`、`set`、`set /a`、`set /p`、变量替换、标签与 `goto`、部分 `if` 条件、`if errorlevel`、多行括号形式的 `for /l`、`timeout`、`choice /t`、`pause` 和 `exit /b`。具体支持范围以解释器实现为准。

涉及 `adb push`、`adb install` 等本地文件操作时，需要先在页面中关联对应文件。浏览器无法仅凭脚本中的 Windows 路径读取电脑文件。

这套解释器兼容的是 BAT 语法子集。依赖外部程序、PowerShell、`for /f` 或复杂 CMD 语法的脚本需要调整；遇到不支持的命令时会报告错误。

## 数据保存与文件下载

- **设置、脚本文本、软件操作记录**：保存在当前网站的浏览器本地存储中。清理网站数据会删除这些内容；设置和脚本可通过页面提供的功能导出备份。
- **ADB 身份密钥**：由 Tango 保存在浏览器 IndexedDB 中，投屏页使用同样的方式生成与保存密钥。可在断开设备后，通过软件设置清除；清除后需要重新授权。
- **网站地址变更**：不同协议、域名或端口使用独立的网站存储，迁移部署地址后可能需要重新授权和导入设置。
- **截图与电池统计**：需要及时下载保存，当前页面内的临时数据不会跨刷新保留。投屏页的「保存截图」同样只在当前页面内有效。
- **电池 CSV**：文件名使用连接设备读取到的机型名称和日期时间，例如 `一加 15T_2026-11-03_14-30-00.csv`；无法读取营销名称时回退到系统型号。
- **下载目录**：可在支持的浏览器中授权保存目录；未授权时使用普通浏览器下载。截图“下载后删除手机原图”仅在确认写入所选目录后执行，普通浏览器下载会保留手机原图。

设备命令通过浏览器与手机之间的 USB 连接执行，不经过本项目的远程 ADB 服务。文件与目录访问需要用户通过浏览器选择或授权。

## 常见问题

| 问题 | 排查方法 |
| --- | --- |
| 连接按钮是灰色的 | 使用 Chrome / Edge；方式一打开 `docs/index.html`，方式二通过 HTTPS 访问站点。再检查开发者工具中的模块加载错误、404 和 MIME 类型错误。 |
| 点击「手机控制」没有反应或 404 | 确认 `scrcpy/` 目录已随源码一起上传；入口是普通链接，不依赖脚本，若仍 404 说明服务器上没有该目录。 |
| 提示当前 ADB 接口被占用 | 在任务管理器中结束占用接口的 `adb.exe`，关闭其他 ADB 工具及已连接设备的 WebADB 页面，再重新连接。工具箱和投屏页也会互相占用，先在一个页面断开。 |
| 浏览器找不到设备 | 检查 USB 调试、数据线与 USB 接口，以及 Windows 下的 ADB 驱动；确认数据线支持数据传输。 |
| 手机没有授权弹框 | 解锁手机并检查 USB 调试；已有有效授权时可能不会再次弹框。仍无法连接时，可在手机开发者选项撤销 USB 调试授权后重试。 |
| 投屏页黑屏、只有「未连接设备」 | 先在投屏页点击「连接手机 (USB)」并授权；再看日志面板是否有 `推送到设备` 与 `启动 scrcpy server` 的记录。 |
| 提示「当前浏览器不支持 WebCodecs 解码」 | 升级到 Chrome / Edge 94 及以上；不支持时会退回逐帧模式，画面刷新明显变慢。 |
| 投屏没有声音 | 展开「显示面板」勾选「声音转发到电脑」。部分设备与系统版本不允许捕获系统音频，此时画面正常但没有声音。 |
| 打字时手机弹出输入法 | 保持「虚拟硬件键盘（UHID）」勾选；若日志提示 `/dev/uhid` 被拒绝，会自动退回直接注入文本。 |
| 拖文件进去没反应 | 仅在投屏页有效，且需要已连接；文件会落到 `/sdcard/Download`，请检查手机存储权限与剩余空间。 |
| 资源被屏蔽为 `mixed-content` | HTTPS 页面引用了 HTTP 资源，需将相关资源及其依赖改为 HTTPS。 |
| 提示 `application/octet-stream` 或 MIME 错误 | 检查静态资源服务器的响应头，按扩展名设置正确的 JavaScript / CSS 类型。 |
| 命令返回权限不足、设置不生效 | Android 版本、厂商 ROM 和系统策略可能限制 ADB Shell 权限；部分设备还需开启厂商提供的 USB 调试安全选项。 |
| CPU 频率、功率或主板 ID 无法读取 | 部分设备不开放对应系统节点。功率记录依赖设备提供的电流、电压等数据，不等同于外接充电功率计测量值。 |
| 关闭或刷新页面后连接断开 | USB 会话依附于当前页面，需要重新连接；请提前下载需要保留的数据。 |

## 更新日志

### v1.1.0（2026-12-19）

**新增**

- 新增 **「手机控制」网页投屏**：工具箱功能导航第二项，跳转到同目录 `scrcpy/` 下的独立投屏页。
- 投屏页支持画面投屏、画面内触控、返回/桌面/任务/电源/音量 ± 快捷键。
- 支持可选的声音转发到电脑（Opus 128 kbps），并可让手机同时外放。
- 支持虚拟硬件键盘（UHID）、电脑与手机之间的文本与剪贴板互通。
- 支持把文件拖到页面上直接推送到手机 `/sdcard/Download`。
- 支持清晰度（960p / 1280p / 1600p / 原始）与帧率（30 / 45 / 60 / 90 / 不限）切换。
- 提供声音、ADB 命令、日志、设备信息四个可折叠面板，以及手机熄屏 / 安全界面的提示层。
- 整合版 `docs/index.html` 同步加入「手机控制」入口，并附带 `docs/scrcpy/` 投屏页。

**改进**

- 整套源码改用统一相对路径，支持部署在域名的任意子目录；访问地址缺少结尾斜杠时会自动纠正基础路径，不再把资源请求打到域名根目录。
- 「手机控制」使用原生链接跳转，不依赖脚本执行，脚本加载失败或缓存未更新时也能正常跳转。
- 主要脚本与样式加上 `?v=` 版本参数，便于更新后绕过浏览器缓存。
- 投屏页在浏览器不支持 WebCodecs 时自动退回逐帧截屏模式，并在日志中说明原因。

**说明**

- 工具箱与投屏页各自独占手机的 ADB 接口，同一台手机不能同时在两个页面连接。
- 投屏首次连接需要把 scrcpy-server 推送到手机，耗时比后续连接略长。
- 「手机控制」是页面跳转，不需要工具箱先连上设备；投屏页里需要再点一次「连接手机 (USB)」。

### v1.0.0

首个网页版版本：设备信息、软件管理、APK 安装与文件传输、显示控制、系统界面、电池管理、无级调节、控机脚本、ADB 终端、软件设置。

## 开发与反馈

本分离版直接使用原生 JavaScript ES 模块。修改后启动 `server.cjs` 并刷新页面即可查看效果，无需执行依赖安装或打包命令。

- 修改页面布局：`index.html`。
- 修改样式：`css/styles.css`。
- 修改页面交互与设置：`js/app.js`。
- 修改设备命令和功能逻辑：`js/core.js`。
- 修改 USB 连接、终端或脚本解释：分别查看 `js/transport.js`、`js/terminal.js`、`js/batch.js`。
- 修改投屏页：页面结构与样式在 `scrcpy/index.html`；`scrcpy/app.bundle.js` 是打包产物，改动需回到原始工程重新打包；如需更换 scrcpy 服务端，重新生成 `scrcpy/vendor/scrcpy-server.js` 中的 Base64 内容。
- 同步整合版：修改分离版后，需要把对应改动同步进 `docs/index.html`（单文件内联）以及 `docs/scrcpy/`。
- 更新第三方组件时，检查模块引用与接口兼容性，并保留相应的版权及许可证文件。

欢迎通过仓库的 Issues 反馈问题或提交 Pull Request。反馈时请提供工具版本、浏览器版本、电脑系统、设备型号、Android / ROM 版本、复现步骤和相关错误信息。提交截图或命令输出前，请隐藏设备序列号、主板 ID 等个人设备信息。

涉及设备行为的修改，请说明实际测试设备及结果；未经实机验证的行为请明确注明。

## 第三方项目

感谢以下开源项目：

| 项目 | 使用组件与版本 | 许可 |
| --- | --- | --- |
| [Tango / ya-webadb](https://github.com/yume-chan/ya-webadb) | `@yume-chan/adb` 2.6.4、`adb-daemon-webusb` 2.3.2、`adb-credential-web` 2.1.0、`stream-extra` 2.6.1、`struct` 2.3.2、`event` 2.0.0、`async` 4.1.3、`no-data-view` 2.0.0 | [MIT](LICENSE-Tango.txt) |
| [xterm.js](https://github.com/xtermjs/xterm.js) | `@xterm/xterm` 5.5.0、`@xterm/addon-fit` 0.10.0 | [MIT](LICENSE-xterm.txt) |
| [scrcpy](https://github.com/Genymobile/scrcpy) | 服务端 `scrcpy-server` 3.3.3（内嵌于 `scrcpy/vendor/scrcpy-server.js`） | [Apache-2.0](https://github.com/Genymobile/scrcpy/blob/master/LICENSE) |

投屏页的 `app.bundle.js` 打包了 `@yume-chan/scrcpy`、`@yume-chan/scrcpy-decoder-webcodecs`、`yuv-canvas` 等 MIT 许可的组件，其版权声明保留在打包文件的注释中。

### 项目许可

本项目的原创代码采用 **GNU General Public License v3.0（GPL-3.0-only）**，许可证全文见 [LICENSE](LICENSE)。

Copyright (C) 2026 晨钟酱Official。

第三方组件保留各自的版权与 MIT 许可，详见 [LICENSE-Tango.txt](LICENSE-Tango.txt) 和 [LICENSE-xterm.txt](LICENSE-xterm.txt)。分发时请保留这些声明。

本软件按许可证所述提供，不附带任何担保。

## 使用说明

本工具为全安卓通用软件。使用本工具则代表您有一定玩机知识储备。若盲目操作导致无法开机或丢失数据则后果自负，作者不承担任何责任。
