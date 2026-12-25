![ViceFrequency](assets/readme/ViceFrequency-Coast.png)

<h2 align="center">Turn your iPhone or iPad into a subtitle display for GTA VI</h2>

> The beta for iPhone and iPad is open. [Join on TestFlight ↗](https://testflight.apple.com/join/3f5DC64k)

[简体中文](README.md) · **English**

[Get the App](#get-the-app) · [Features](#features) · [Quick Start](#quick-start) · [How It Works](#how-it-works) · [FAQ](#recognition-tips--faq) · [Feedback & Contact](#feedback--contact)

## About ViceFrequency

Some stories in GTA VI are meant to be heard.

The banter between radio hosts, stories told on podcasts, fragments of song lyrics, and ever-changing police dispatches are all part of this world.

ViceFrequency is a native subtitle companion for GTA VI built with SwiftUI. Place your iPhone or iPad nearby, and the app uses its microphone to recognize game audio from your speakers and display subtitles in sync.

On iPhone, read Simplified Chinese subtitles in portrait to see the surrounding lines, or turn your phone sideways to focus on the current line. On iPad, read the original English alongside the Simplified Chinese translation.

No direct connection to your console or capture card is required. Once the necessary resources are installed, recognition works entirely offline.

> **Planned feature · NPC dialogue**<br> We plan to add synchronized bilingual subtitles for NPC dialogue in GTA VI. The current version supports every in-game radio station and podcast channel, as well as songs and police dispatches.

> **Subtitle updates and more languages**<br> On iPhone, subtitles are in Simplified Chinese. On iPad, you can read the original English alongside the Simplified Chinese translation. Translations come from [liusihang / GTAVI-LocalizationPlus-Translations](https://github.com/liusihang/GTAVI-LocalizationPlus-Translations). Starting with 0.4.0, ViceFrequency automatically installs compatible subtitle updates over Wi-Fi by default. You can also check manually or have the app ask before downloading updates. Upgrading preserves your saved preference. We’ll add support for new languages as soon as we can after the project releases them.

## Features

- **Radio and podcasts** — Follow every radio station and every podcast channel in the game, each with its own logo and color palette.
- **Songs and lyrics** — See the song title and artist and follow the lyrics in sync with the music.
- **Police dispatches** — Read incident reports, suspect descriptions, and pursuit updates as they come in.
- **Reading on iPhone** — See surrounding lines in portrait or focus on the current line in landscape. Listening continues as you rotate your phone.
- **Reading on iPad** — Read English and Simplified Chinese together. Choose Immersive or Focus mode and a split or centered layout.
- **Appearance** — Switch between light and dark mode or follow your device’s appearance.
- **Offline recognition** — Download the packs you need once and recognize supported audio without an internet connection.

<table>
  <tr>
    <td width="50%"><a href="assets/readme/01.webp"><img src="assets/readme/01.webp" width="100%" alt="Flash FM with synchronized English and Chinese subtitles"></a></td>
    <td width="50%"><a href="assets/readme/02.webp"><img src="assets/readme/02.webp" width="100%" alt="In-game stations with their own logos and colors"></a></td>
  </tr>
  <tr>
    <td width="50%"><a href="assets/readme/03.webp"><img src="assets/readme/03.webp" width="100%" alt="Emotion 98.3 switches from a radio host to synced lyrics"></a></td>
    <td width="50%"><a href="assets/readme/04.webp"><img src="assets/readme/04.webp" width="100%" alt="Vice City FM and a police pursuit update"></a></td>
  </tr>
  <tr>
    <td width="50%"><a href="assets/readme/05.webp"><img src="assets/readme/05.webp" width="100%" alt="Immersive and focused reading layouts"></a></td>
    <td width="50%"><a href="assets/readme/06.webp"><img src="assets/readme/06.webp" width="100%" alt="Light and dark views of the same broadcast"></a></td>
  </tr>
</table>

## Get the App

- **iOS** · Requires iOS 26.0 or later · [TestFlight](https://testflight.apple.com/join/3f5DC64k) · Optimizations for iPhone Duo are planned.
- **iPadOS** · Requires iPadOS 26.0 or later · [TestFlight](https://testflight.apple.com/join/3f5DC64k)
- **macOS** · We plan to start with TestFlight and later offer a standalone installer through GitHub Releases as well.

## Quick Start

1. **Set up your iPhone or iPad.** Place it where the microphone can clearly pick up GTA VI from your TV or speakers. Allow microphone access when prompted.
2. **Install recognition resources.** Choose and download the packs you need. For details and updates, see [liusihang](https://github.com/liusihang)’s [audio fingerprint libraries](https://github.com/liusihang/Veyra-LocalizationPlus) and [subtitle project](https://github.com/liusihang/GTAVI-LocalizationPlus-Translations).
3. **Start listening.** Launch GTA VI, then tap the microphone icon in ViceFrequency when the app is idle. Subtitles appear automatically when the app recognizes audio covered by your installed packs.

## How It Works

ViceFrequency works much like a music recognition app.

It listens to game audio through your device’s microphone, extracts audio fingerprints, and matches them against locally installed resources to identify the content and its playback position. It then displays the corresponding subtitles in sync with the audio.

Recognition takes place entirely on your device, with no internet connection required. Microphone audio is never saved as a recording or uploaded to a server.

ViceFrequency currently recognizes only game audio covered by the installed resources. Real-time translation of arbitrary speech is not supported.

## Recognition Tips & FAQ

If subtitles appear intermittently, move your device closer to the speakers and reduce background noise. Overlapping sounds in the game can also make some clips harder to recognize.

- **Do I need to connect my device to my console?**<br>No. Your device uses its built-in microphone to hear your speakers. No cable or capture card is needed.
- **Can I play with headphones?**<br>Only if the game audio also plays through speakers that your device can hear.
- **Why are some subtitles missing?**<br>Check that you’ve installed the right resource pack. Clips missing from the pack won’t display subtitles.
- **Does it cover all NPC dialogue?**<br>NPC dialogue is planned but not supported yet. Coverage will depend on the recognition resources and subtitles available at launch.
- **Do I need to stay online?**<br>No. Downloads and update checks require a connection. Recognition works offline once the packs are installed.
- **Is my microphone audio recorded or uploaded?**<br>No. Microphone audio stays on your device and is never saved as a recording. See our [privacy policy](https://github.com/CedricChanning/ViceFrequency/blob/main/PRIVACY.md#english).
- **Is ViceFrequency free?**<br>Yes. There are no ads or in-app purchases, and you don’t need an account to use the app.
- **Why are there no Android or Windows versions?**<br>ViceFrequency focuses on Apple devices. See [Acknowledgements & Related Projects](#acknowledgements--related-projects) for independent alternatives.

## Feedback & Contact

- [GitHub Issues](https://github.com/CedricChanning/ViceFrequency/issues) — Report issues publicly, suggest features, or follow updates.
- **TestFlight** — Send feedback about the beta build you’re testing.
- [smartsnail2002@gmail.com](mailto:smartsnail2002@gmail.com) — Contact us privately or ask about privacy.

For recognition issues, include your device model, app version, installed packs, and what was happening in the game. Keep personal information and private recordings out of public issues.

## Acknowledgements & Related Projects

- **Windows** · [liusihang/Veyra-LocalizationPlus](https://github.com/liusihang/Veyra-LocalizationPlus)<br>Thanks to liusihang and the Veyra contributors for their work on GTA VI audio recognition and fingerprint libraries.
- **Android** · [cuicui-V5/gtavi-radio-zh-android](https://github.com/cuicui-V5/gtavi-radio-zh-android)<br>Thanks to cuicui-V5 for bringing offline recognition to mobile devices. ViceFrequency’s recognition core was ported and adapted from this project.
- **Translations** · [liusihang/GTAVI-LocalizationPlus-Translations](https://github.com/liusihang/GTAVI-LocalizationPlus-Translations)<br>Thank you to everyone who transcribes, translates, reviews, and maintains the subtitles.

Our thanks also go to the developers and contributors of [audfprint](https://github.com/dpwe/audfprint), [ORBT](https://github.com/Daniil15DDD/ORBT), and [Zstandard](https://github.com/facebook/zstd).

## Copyright & Disclaimer

ViceFrequency is a free, independently developed, unofficial companion app. It is not affiliated with, endorsed by, or sponsored by Rockstar Games or Take-Two Interactive.

Grand Theft Auto VI and all related trademarks, game content, radio station logos, music, and lyrics belong to their respective rights holders.

Under the upstream [translation license](https://github.com/liusihang/GTAVI-LocalizationPlus-Translations/blob/v1.2.0/LICENSE-TRANSLATIONS.md), [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) applies only to original translations and glossary entries to the extent that contributors hold the relevant rights.

ViceFrequency’s application source code is currently private. This repository provides product information, usage guides, issue tracking, and release distribution.

Third-party notices are available in the app under Settings → About → Third-Party Licenses (设置 → 关于 → 第三方许可).

[Privacy Policy](https://github.com/CedricChanning/ViceFrequency/blob/main/PRIVACY.md#english)
