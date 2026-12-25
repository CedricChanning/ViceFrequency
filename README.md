![ViceFrequency](assets/readme/ViceFrequency-Coast.png)

<h1 align="center">让 iPhone 和 iPad 成为 GTA VI 的字幕副屏</h1>

> iPhone 和 iPad 版已开放测试。[通过 TestFlight 加入测试 ↗](https://testflight.apple.com/join/3f5DC64k)

**简体中文** · [English](README.en.md)

[获取应用](#获取应用) · [功能展示](#功能展示) · [快速开始](#快速开始) · [工作原理](#工作原理) · [常见问题](#识别效果与常见问题) · [反馈与联系](#反馈与联系)

## 关于 ViceFrequency

GTA VI 的世界里，有些故事需要用耳朵去发现。

电台主持人的闲聊、播客里讲述的故事、歌曲里的只言片语，以及警用无线电中不断更新的追捕消息，都是这个世界的一部分。

ViceFrequency 是一款使用 SwiftUI 开发、为 GTA VI 打造的原生字幕副屏应用。将 iPhone 或 iPad 放在身边，它就能通过麦克风识别游戏外放的声音，同步显示对应的字幕。

在 iPhone 上，竖屏可以跟随字幕阅读上下文，横屏则专注于当前一句。在 iPad 上，你可以同时阅读英文原文与简体中文翻译。

无需连接游戏主机，无需采集卡。安装所需资源后，即可在设备端离线识别。

> **未来支持 · NPC 对话**<br> 我们计划为 GTA VI 中的 NPC 对话提供同步双语字幕。当前版本支持游戏内所有电台和所有播客频道，也支持歌曲和警用通讯。

> **字幕更新与更多语言**<br> iPhone 显示简体中文字幕，iPad 同时显示英文原文和简体中文译文。字幕翻译来自 [liusihang / GTAVI-LocalizationPlus-Translations](https://github.com/liusihang/GTAVI-LocalizationPlus-Translations)。从 0.4.0 起，应用默认通过 Wi-Fi 自动更新与已安装资源兼容的字幕包。你也可以选择手动检查或自动检查、确认后下载。升级后会保留已保存的选择。上游新增字幕语言后，我们会尽快适配。

## 功能展示

- **电台与播客**　覆盖游戏内所有电台和所有播客频道，自动匹配频道标志与专属主题色
- **歌曲与歌词**　识别歌曲名称与歌手，同步显示歌词
- **警用通讯**　跟进案件通报、嫌疑人描述与追捕动态
- **iPhone 阅读体验**　竖屏阅读上下文，横屏突出当前句，旋转屏幕不中断监听
- **iPad 阅读体验**　同步显示中英双语字幕，提供沉浸与专注两种阅读模式，支持分栏和居中布局
- **外观适配**　支持浅色与深色外观，可跟随系统自动切换
- **离线识别**　安装所需资源后，音频识别在设备端完成

<table>
  <tr>
    <td width="50%"><a href="assets/readme/01.webp"><img src="assets/readme/01.webp" width="100%" alt="麦克风收听游戏外放声音，同步显示双语字幕"></a></td>
    <td width="50%"><a href="assets/readme/02.webp"><img src="assets/readme/02.webp" width="100%" alt="全部游戏电台的节目识别、台标与主题色"></a></td>
  </tr>
  <tr>
    <td width="50%"><a href="assets/readme/03.webp"><img src="assets/readme/03.webp" width="100%" alt="节目与歌曲识别、双语歌词、曲名与歌手"></a></td>
    <td width="50%"><a href="assets/readme/04.webp"><img src="assets/readme/04.webp" width="100%" alt="案件通报与追捕信息"></a></td>
  </tr>
  <tr>
    <td width="50%"><a href="assets/readme/05.webp"><img src="assets/readme/05.webp" width="100%" alt="沉浸与专注模式、分栏与居中布局"></a></td>
    <td width="50%"><a href="assets/readme/06.webp"><img src="assets/readme/06.webp" width="100%" alt="浅色与深色外观随系统切换"></a></td>
  </tr>
</table>

## 获取应用

- **iOS** · iOS 26.0 及以上版本 · [TestFlight](https://testflight.apple.com/join/3f5DC64k) · iPhone Duo 专项优化仍在计划中
- **iPadOS** · iPadOS 26.0 及以上版本 · [TestFlight](https://testflight.apple.com/join/3f5DC64k)
- **macOS** · 计划支持，优先通过 TestFlight 分发，后续计划同时通过 GitHub Releases 提供独立安装包

## 快速开始

1. **准备设备**。将 iPhone 或 iPad 放在电视或音响附近，确保麦克风能清晰收听 GTA VI 的外放声音。应用提示时，请允许访问麦克风
2. **安装识别资源**。按需选择并下载资源包，安装完成后即可离线识别。资源详情与更新信息见原作者 [liusihang](https://github.com/liusihang) 的[音频识别库](https://github.com/liusihang/Veyra-LocalizationPlus)与[字幕翻译项目](https://github.com/liusihang/GTAVI-LocalizationPlus-Translations)
3. **开始监听**。打开 GTA VI，在 ViceFrequency 待机界面轻点麦克风图标。识别到已安装资源覆盖的游戏音频后，应用会自动显示字幕

## 工作原理

ViceFrequency 的工作方式与你熟悉的听歌识曲应用类似。

它通过麦克风收听游戏外放的声音，提取音频指纹，并与设备上已安装的识别资源进行匹配，确定正在播放的内容及其播放位置，随后同步显示对应的字幕。

整个识别过程都在设备端完成，无需联网。麦克风收听到的声音不会被保存为录音，也不会上传至服务器。

ViceFrequency 目前仅支持识别资源库中已收录的游戏内容，暂不支持任意语音的实时翻译。

## 识别效果与常见问题

如果字幕时有时无，试着将设备靠近音响，减少周围的杂音。游戏中多个声音重叠时，部分片段也可能难以识别。

- **需要连接游戏主机吗？**<br>不需要。设备通过内置麦克风收听外放声音，无需连接主机或采集卡。
- **戴耳机玩游戏可以使用吗？**<br>如果游戏声音只从耳机播放，设备就听不到。请确保电视或音响也在播放游戏声音。
- **为什么有些内容没有字幕？**<br>先检查对应的资源包是否已安装。即使已安装，资源未收录的片段也不会显示字幕。
- **支持游戏中的所有 NPC 对话吗？**<br>目前尚未支持 NPC 对话。我们计划加入这项功能，具体覆盖范围取决于届时可用的识别资源和字幕。
- **使用时需要保持联网吗？**<br>不需要。下载资源和检查更新时需要联网，安装完成后可以离线识别。
- **会录制或上传我的声音吗？**<br>不会。麦克风音频只在设备上处理，详见[隐私政策](https://github.com/CedricChanning/ViceFrequency/blob/main/PRIVACY.md#简体中文)。
- **需要付费吗？**<br>免费，无广告、无内购，使用应用无需注册账号。
- **为什么没有 Android 或 Windows 版本？**<br>ViceFrequency 专注于 Apple 平台。其他平台的玩家可以查看[致谢与相关项目](#致谢与相关项目)中的独立项目。

## 反馈与联系

- [GitHub Issues](https://github.com/CedricChanning/ViceFrequency/issues)　公开报告问题、提出建议或跟踪进展
- **TestFlight**　通过 TestFlight 直接反馈测试版本的问题
- [smartsnail2002@gmail.com](mailto:smartsnail2002@gmail.com)　私下反馈或咨询隐私问题

报告识别问题时，请尽量注明设备型号、应用版本、已安装的资源包和当时的游戏场景。请勿在公开的 Issue 中附上个人信息或私人录音。

## 致谢与相关项目

- **Windows** · [liusihang/Veyra-LocalizationPlus](https://github.com/liusihang/Veyra-LocalizationPlus)<br>感谢 liusihang 和 Veyra 贡献者在 GTA VI 音频识别技术与识别资源方面的工作。
- **Android** · [cuicui-V5/gtavi-radio-zh-android](https://github.com/cuicui-V5/gtavi-radio-zh-android)<br>感谢 cuicui-V5 在移动端离线识别方面的工作。ViceFrequency 的识别核心基于该项目移植和适配。
- **字幕翻译** · [liusihang/GTAVI-LocalizationPlus-Translations](https://github.com/liusihang/GTAVI-LocalizationPlus-Translations)<br>感谢参与字幕听写、翻译、校对和维护的社区贡献者。

同时感谢 [audfprint](https://github.com/dpwe/audfprint)、[ORBT](https://github.com/Daniil15DDD/ORBT) 和 [Zstandard](https://github.com/facebook/zstd) 的开发者与贡献者。

## 版权与声明

ViceFrequency 是一款独立开发、免费提供的非官方辅助应用，与 Rockstar Games 或 Take-Two Interactive 无隶属关系，亦未获得其官方认可或赞助。

Grand Theft Auto VI 及相关商标、游戏内容、电台标志、音乐和歌词等归各自权利人所有。

根据[译文许可声明](https://github.com/liusihang/GTAVI-LocalizationPlus-Translations/blob/v1.2.0/LICENSE-TRANSLATIONS.md)，[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 仅适用于贡献者享有权利的原创译文及术语内容。

ViceFrequency 目前未开放应用源代码。本仓库用于产品介绍、使用指南、问题反馈及版本分发。

第三方组件的版权和许可信息见应用内「设置」→「关于」→「第三方许可」。

[隐私政策](https://github.com/CedricChanning/ViceFrequency/blob/main/PRIVACY.md#简体中文)
