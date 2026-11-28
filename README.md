湘忘 1.0

vivo 设置 / 系统增强模块的配套设置界面

• 包名：com.XiangWang.zr
• 版本：1.0（versionCode 8）
• 适用：Android 13+（液态玻璃依赖 AGSL RuntimeShader；低版本自动回落实底）
• 签名：CN=DSH（覆盖安装需同签名）




v1.0 
界面
• 全量 Miuix Compose UI：首页 / 模块 / 外观 / 背景设置四个页面，全部使用
Miuix 组件（Scaffold、TopAppBar、Card、SwitchPreference、
SliderPreference、RadioButtonPreference、ArrowPreference、BasicComponent、
官方 miuix-icons），不再使用自绘 View。
• iOS 液态玻璃底栏：
• 基于 io.github.kyant0:backdrop，每帧采样页面内容做 vibrancy + 模糊 + 折射；
• 选中"水滴"带边缘折射与 RGB 色散，长按后仅高度增加，可从底板上层溢出；
• 支持长按拖拽跟手、松手吸附最近页签；长按开始与回弹结束各有一次震动；
• 触感震动受「外观 → 触感反馈」开关控制。

• 主题：跟随系统 / 浅色 / 深色 / 纯黑，16 色强调色，状态栏/导航栏图标自动反色。
• 背景设置：选择/清除背景图、遮罩浓度、深色遮罩、轻微模糊、叠加模式。

首页
• 顶部为静态提示卡：使用前请先确保已注入 LSPosed 或 Zygisk hook 模块并激活；
• 设备信息、运行状态（SELinux、系统指纹）；
• 「链接」栏目：
• QQ 频道
• Telegram 频道
• 检查更新
• 开源许可




安装
方式一：KernelSU 模块（推荐）
1. 下载 湘忘-KSU-v1.3.zip；
2. KernelSU 管理器 → 模块 → 从本地安装，选择该 zip，然后重启一次；
3. 模块以系统应用方式挂载 system/app/XiangWang/XiangWang.apk，开机扫描后即出现在桌面，不依赖 pm install；
4. service.sh 会在开机后卸载旧包 并在系统应用未被扫描到时用 pm install 兜底；日志在 /data/adb/modules/xw_settingsbg/install.log。

早前 v1.0 用 pm install 安装，在 KernelSU 的 customize 环境里报
Can't find service: package，所以改为系统应用挂载方案。

模块只负责安装/更新 App 与随包分发，不含 hook 注入。

由于包名变更，刷入时会卸载旧包，旧包内的偏好设置与背景图会被清空，需要重新设置。

方式二：直接安装 APK
下载 湘忘-1.0.apk 安装即可（与旧版同签名可覆盖）。

功能注入
App 本身负责设置界面与参数存储。以下功能依赖注入框架（LSPosed 或 Zygisk hook 模块）：

• 忘本：系统「设置」背景注入；
• 前台多小窗：解除 vivo 前台小窗数量限制；
• 原子工作台：FucWB 相关增强。

请先在 LSPosed（或对应 Zygisk hook 模块）中启用并授权，再使用本 App 调整参数。




已知限制
• 液态玻璃需要 Android 13+ 与 RuntimeShader，低版本回落为半透明实底；
• 仅在 vivo V2361A / Android 16 上做过开发验证，其他机型未逐一测试；
• KSU 模块当前只做安装与分发，不含 hook 注入；
• 项目内的 ABI stub（androidx.window）为最小实现，折叠屏姿态恒为空。




开源许可
本项目使用了以下开源项目，版权归各自作者所有：

项目 用途 许可
[Miuix](https://github.com/compose-miuix-ui/miuix) UI 组件与设计规范 Apache-2.0
[Jetpack Compose](https://developer.android.com/jetpack/compose) Android UI 框架 Apache-2.0
[Kotlin / kotlinx.coroutines](https://github.com/JetBrains/kotlin) 语言与协程 Apache-2.0
[Kyant0 AndroidLiquidGlass / backdrop](https://github.com/Kyant0/AndroidLiquidGlass) 液态玻璃、实时折射与色散 Apache-2.0
[AndroidX](https://github.com/androidx/androidx) lifecycle / savedstate / core / window Apache-2.0





链接
• QQ 频道：pd46048479
• Telegram：[https://t.me/WBL666XT](https://t.me/WBL666XT)

校验

文件 ：湘忘-1.0.apk 湘忘-KSU-v1.3.zip
大小 ：10,354,545 B 9,991,921 B 
SHA-256:20358a13dfc027e627f496e6503e42117dd921d2c930dd8c9e3c6c1b2503f5e0 55df397fafa0f5ea4ebecc1db0bf03b487660b2454abd2b461110eea0d771147
 

