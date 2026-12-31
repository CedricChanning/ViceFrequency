<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/readme/ViceFrequency-Coast.png">
  <source media="(prefers-color-scheme: light)" srcset="assets/readme/light/ViceFrequency-Coast.png">
  <img src="assets/readme/light/ViceFrequency-Coast.png" alt="ViceFrequency">
</picture>

<h1 align="center">
Turn your iPhone or iPad into a subtitle display for GTA VI<br>
让 iPhone 和 iPad 成为 GTA VI 的中文字幕副屏<br>
讓 iPhone 和 iPad 成為 GTA VI 的繁中字幕副螢幕<br>
iPhone과 iPad를 GTA VI 한국어 자막 전용 화면으로
</h1>

**English** · [简体中文](README.md) · [繁體中文](README.zh-Hant.md) · [한국어](README.ko.md)

> The beta for iPhone and iPad is open. [Join on TestFlight ↗](https://testflight.apple.com/join/3f5DC64k)<br>
> iPhone 和 iPad 版已开放测试。[通过 TestFlight 加入测试 ↗](https://testflight.apple.com/join/3f5DC64k)<br>
> iPhone 和 iPad 版已開放測試。[透過 TestFlight 加入測試 ↗](https://testflight.apple.com/join/3f5DC64k)<br>
> iPhone 및 iPad용 베타 테스트가 진행 중입니다. [TestFlight로 참여하기 ↗](https://testflight.apple.com/join/3f5DC64k)

[Get the app](#get-the-app) · [Features](#features) · [Quick start](#quick-start) · [How it works](#how-it-works) · [FAQ](#recognition-tips-and-faq) · [Feedback and contact](#feedback-and-contact)

## About ViceFrequency

Some stories in GTA VI are easy to miss if you’re not listening.

There’s the banter between radio hosts, a story unfolding on a podcast, a stray line from a song, a conversation you catch on the street, or a police dispatcher calling out the latest turn in a chase. It’s all part of what makes the world feel alive.

ViceFrequency is a native app that turns your iPhone or iPad into a second screen for GTA VI subtitles. Set it beside you and play the game through your TV or speakers as usual. The app uses the microphone to recognize the game audio and display subtitles in sync.

The app interface and subtitle translations are available in Simplified Chinese, Traditional Chinese, and Korean. English isn’t an interface or translation option. For English-language audio, you can read the original English on iPad when a transcript is available.

On iPhone, you’ll see translated subtitles. Hold your phone upright to see the surrounding lines, or turn it sideways to focus on the current line. On iPad, you can also read the original text on its own or alongside a translation. The original language depends on what’s playing.

You don’t need a capture card or a direct connection to your console. Once you’ve installed the packs you need, audio recognition works offline on your device.

> **Subtitle updates and more languages**
>
> Subtitle translations come from the community project [liusihang / GTAVI-LocalizationPlus-Translations](https://github.com/liusihang/GTAVI-LocalizationPlus-Translations).
>
> The translation language follows the app’s interface language. When you switch languages, the app reuses compatible packs and prompts you to download any missing subtitles. Your other language packs and reading preferences stay in place. Where a translation is missing, the app shows the original text if available.
>
> By default, the subtitle pack for your current language updates automatically over Wi-Fi while you’re using the app. You can turn off automatic updates in the app’s settings.
>
> We plan to support more languages as the community translation project grows.

## Features

- **Radio** · Follow the hosts, news, and ads on every in-game station. The station logo and theme color change automatically as you tune in.
- **Songs and lyrics** · See the title and artist of the song that’s playing and follow along with synced lyrics when available.
- **Police dispatch** · Keep up with incident reports, suspect descriptions, and pursuit updates as they come in.
- **Podcasts** · Read along with every in-game podcast channel.
- **NPC dialogue** · Follow conversations with color-coded subtitles for each speaker. Customize the subtitle style and choose when dialogue takes priority.
- **Reading on iPad** · Read the original and the translation together. Choose between immersive and focus modes and try different layouts.
- **Reading on iPhone** · See the surrounding lines in portrait or focus on the current line in landscape. Rotating your phone won’t interrupt recognition.
- **Appearance** · Choose light or dark mode, or follow your system settings.
- **Offline recognition** · Once you’ve installed the necessary packs, your device can recognize game audio without an internet connection.

## Get the app

ViceFrequency is available as a free beta through TestFlight. There are no ads or in-app purchases, and you don’t need to create a ViceFrequency account.

- **iOS** · iOS 26.0 or later · [Join on TestFlight ↗](https://testflight.apple.com/join/3f5DC64k) · The current build hasn’t been optimized specifically for iPhone Duo.
- **iPadOS** · iPadOS 26.0 or later · [Join on TestFlight ↗](https://testflight.apple.com/join/3f5DC64k)
- **macOS** · We plan to release a Mac version through TestFlight first and offer a standalone installer on GitHub Releases later.

**Installing for the first time**

1. Download and install [TestFlight](https://apps.apple.com/app/testflight/id899247664) from the App Store.
2. Open the [ViceFrequency beta invitation](https://testflight.apple.com/join/3f5DC64k) on your iPhone or iPad.
3. Follow the prompts to accept the invitation and install ViceFrequency.

## Quick start

1. **Set up the app**<br>
   Open ViceFrequency, follow the in-app tutorial, and allow microphone access when prompted.

2. **Download recognition packs**<br>
   Choose one or more packs based on what you’d like to follow.

   - **Base pack** · Radio shows, podcasts, songs, and lyrics
   - **Police radio pack** · Police dispatches
   - **NPC dialogue pack** · In-game NPC conversations

   The app automatically selects the subtitle pack that matches your interface language. Once the packs are installed, you can use the app offline.

3. **Start listening**<br>
   Place your iPhone or iPad near your TV or speakers and play GTA VI with the sound coming through them. Tap the microphone icon on the main screen in ViceFrequency. When the app recognizes audio from an installed pack, subtitles appear in sync.

For details and updates, see [liusihang](https://github.com/liusihang)’s [audio recognition database](https://github.com/liusihang/Veyra-LocalizationPlus) and [subtitle translation project](https://github.com/liusihang/GTAVI-LocalizationPlus-Translations).

## How it works

ViceFrequency works much like an app that identifies a song by listening to it.

It creates an audio fingerprint from the game sound picked up by your microphone and compares it with a database on your device. A match tells the app what’s playing and where you are in the recording, so it can display prewritten subtitles at the right moment.

Recognition runs entirely on your device, even when you’re offline. Audio from your microphone is never saved as a recording or sent to a server.

ViceFrequency can only recognize game audio that’s already in its database. It can’t translate arbitrary speech in real time.

The app uses SwiftUI for its native interface and C++ for its audio recognition engine.

## Recognition tips and FAQ

If subtitles come and go, try moving your iPhone or iPad closer to your TV or speakers and reducing background noise. Overlapping dialogue, music, gunfire, and engine noise in the game can also make some clips harder to recognize.

- **Do I need to connect my device to the console?**<br>
  No. ViceFrequency listens to the game through your device’s microphone. You don’t need a direct connection or a capture card.

- **Can I play with headphones on?**<br>
  Yes, as long as your TV or speakers are playing the game audio too. If the sound only goes to your headphones, your device’s microphone won’t pick it up.

- **Why do some parts have no subtitles?**<br>
  Check the resource manager in the app’s settings to make sure you’ve installed the right pack. Subtitles won’t appear if a clip isn’t in the pack or the app can’t recognize it.

- **Does the app cover every NPC conversation?**<br>
  Not yet. Once you install the NPC dialogue pack, you’ll see subtitles when the app recognizes a conversation included in that pack.

- **Why don’t I see NPC dialogue while the radio or music is playing?**<br>
  In the app’s NPC dialogue settings, check whether radio shows and music take priority. If they do, NPC subtitles won’t appear during a show or song. To see recognized dialogue during playback, choose the option to always show NPC dialogue. Police dispatches take priority in either case.

- **Why do I sometimes see only the original text?**<br>
  If you haven’t downloaded the subtitle pack for your current language, or a line hasn’t been translated yet, the app shows the original text when available. If you always see just the original on iPad, check whether the subtitle language is set to show only the original.

- **How do I change the subtitle language?**<br>
  Translations follow the app’s interface language. Change the language for ViceFrequency in your device’s Settings, reopen the app, and follow the prompts to download any missing subtitle packs.

- **Why can’t I see the original and the translation together on iPhone?**<br>
  The current version shows one language at a time to keep subtitles readable on the smaller screen. On iPad, open the subtitle language menu and choose whether to show the translation or the original on top.

- **Do I need to stay online?**<br>
  No. You need an internet connection to download packs and check for updates. After installation, recognition works offline.

- **What if a pack fails to download?**<br>
  Check your connection and available storage, then tap the retry button. If the app offers to download a verified version, you can choose that option to continue. After initial setup, you can also install missing packs from the resource manager in the app’s settings.

- **Does the app record or upload my voice?**<br>
  No. Microphone audio is processed on your device. It’s never saved as a recording or sent to a server. See the [Privacy Policy](https://github.com/CedricChanning/ViceFrequency/blob/main/PRIVACY.md#english) for details.

- **Does it cost anything?**<br>
  ViceFrequency is free, with no ads or in-app purchases. You don’t need to create an account to use the app.

- **Why isn’t there an Android or Windows version?**<br>
  ViceFrequency focuses on Apple platforms. For Android and Windows, see the independent projects listed under [Credits and related projects](#credits-and-related-projects).

## Feedback and contact

If you run into a problem or have a feature in mind, we’d love to hear from you. Your feedback helps improve ViceFrequency.

- **TestFlight (recommended)** · Send crash logs, report a problem with a screenshot, or share your experience with the beta.
- [GitHub Issues](https://github.com/CedricChanning/ViceFrequency/issues) · Report bugs publicly, suggest features, or follow an issue’s progress.
- [smartsnail2002@gmail.com](mailto:smartsnail2002@gmail.com) · Send feedback privately, ask a privacy question, or get in touch about anything else.

**Sending feedback through TestFlight**

- **If the app crashes** · Tap “Share” when prompted and briefly describe what you were doing just before the crash. Crash logs are essential for tracking down the cause and fixing it.
- **For other issues** · Take a screenshot and choose “Share Beta Feedback” in the screenshot preview. Include as much detail as you can about what was happening, the steps you took, what you expected, what actually happened, and whether it happens every time.

> **If you’re comfortable doing so, please include your email address with your feedback.**
>
> This lets the developer follow up about how to reproduce the issue or ask you to help test a fix. Your email address is optional. You can submit feedback without it.

If the app has trouble recognizing game audio, please include your device model, app version, installed packs, and what was happening in the game.

Please keep contact details, private information, and personal audio recordings out of public GitHub issues.

Thank you to everyone who’s testing the app. I may not be able to reply to every report right away, but I read each one and do my best to fix the problems you encounter.

## Credits and related projects

ViceFrequency builds on the work of the following projects and their contributors.

- **Windows** · [liusihang / Veyra-LocalizationPlus](https://github.com/liusihang/Veyra-LocalizationPlus)<br>
  Thanks to liusihang and the Veyra contributors for their work on GTA VI audio recognition, the audio fingerprint database, and subtitle resources.

- **Android** · [cuicui-V5 / gtavi-radio-zh-android](https://github.com/cuicui-V5/gtavi-radio-zh-android)<br>
  Thanks to cuicui-V5 for bringing offline audio recognition to mobile devices. ViceFrequency’s recognition engine was ported from this project and adapted for Apple platforms.

- **Subtitle translations** · [liusihang / GTAVI-LocalizationPlus-Translations](https://github.com/liusihang/GTAVI-LocalizationPlus-Translations)<br>
  Thanks to everyone who transcribes, translates, proofreads, and maintains the subtitles. Your work brings the stories of Vice City to players in more languages.

**Special thanks to these subtitle contributors**

- [liusihang](https://github.com/liusihang) · Simplified and Traditional Chinese subtitles, subtitle update tools, and maintenance of the translation project
- [跨藏哦 (k1447266100-alt)](https://github.com/k1447266100-alt) · Lyric translations into Simplified and Traditional Chinese, corrections to the original text, and adjustments to subtitle breaks and timing
- [SongGrylls (sogngrylls)](https://github.com/sogngrylls) · Korean translations of radio shows, podcasts, NPC dialogue, and police dispatches

Thanks also to the developers and contributors behind [audfprint](https://github.com/dpwe/audfprint), [ORBT](https://github.com/Daniil15DDD/ORBT), [WelcomeKit](https://github.com/atoll-studio/WelcomeKit), and [Zstandard](https://github.com/meta/zstd).

## Copyright and disclaimer

ViceFrequency is a free, independently developed, unofficial companion app. It is not affiliated with, endorsed by, or sponsored by Rockstar Games or Take-Two Interactive.

Grand Theft Auto VI and all associated trademarks, game visuals, dialogue, radio station logos, music, and lyrics belong to their respective rights holders.

Under the [translation project’s license notice](https://github.com/liusihang/GTAVI-LocalizationPlus-Translations/blob/v1.5.0/LICENSE-TRANSLATIONS.md), original translations and terminology for which community contributors hold the rights are licensed under [Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0)](https://creativecommons.org/licenses/by-sa/4.0/). This license does not cover the game’s original dialogue, lyrics, or other third-party content.

The source code for ViceFrequency is currently private. This repository is for product information, usage instructions, issue tracking, and release distribution.

In the app’s settings, open the section about ViceFrequency and look for third-party licenses to find copyright and license information for each component.

[Privacy Policy](https://github.com/CedricChanning/ViceFrequency/blob/main/PRIVACY.md#english)
