<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/readme/ViceFrequency-Coast.png">
  <source media="(prefers-color-scheme: light)" srcset="assets/readme/light/ViceFrequency-Coast.png">
  <img src="assets/readme/light/ViceFrequency-Coast.png" alt="ViceFrequency">
</picture>

<h1 align="center">
iPhone과 iPad를 GTA VI 한국어 자막 전용 화면으로<br>
让 iPhone 和 iPad 成为 GTA VI 的中文字幕副屏<br>
讓 iPhone 和 iPad 成為 GTA VI 的繁中字幕副螢幕<br>
Turn your iPhone or iPad into a subtitle display for GTA VI
</h1>

**한국어** · [简体中文](README.md) · [繁體中文](README.zh-Hant.md) · [English](README.en.md)

> iPhone 및 iPad용 베타 테스트가 진행 중입니다. [TestFlight로 참여하기 ↗](https://testflight.apple.com/join/3f5DC64k)<br>
> iPhone 和 iPad 版已开放测试。[通过 TestFlight 加入测试 ↗](https://testflight.apple.com/join/3f5DC64k)<br>
> iPhone 和 iPad 版已開放測試。[透過 TestFlight 加入測試 ↗](https://testflight.apple.com/join/3f5DC64k)<br>
> The beta for iPhone and iPad is open. [Join on TestFlight ↗](https://testflight.apple.com/join/3f5DC64k)

[앱 설치](#앱-설치) · [주요 기능](#주요-기능) · [시작하기](#시작하기) · [작동 원리](#작동-원리) · [자주 묻는 질문](#소리-인식-팁과-자주-묻는-질문) · [피드백 및 문의](#피드백-및-문의)

## ViceFrequency 소개

GTA VI에는 귀를 기울여야 비로소 알게 되는 이야기가 있습니다.

라디오 진행자들이 주고받는 농담, 팟캐스트에서 들려주는 이야기, 문득 귀에 들어오는 노랫말 한 소절, 길을 걷다 엿듣게 되는 행인들의 대화, 경찰 무전으로 시시각각 전해지는 추격 상황까지. 이 모든 게 GTA VI의 세계를 채웁니다.

ViceFrequency는 iPhone이나 iPad를 GTA VI 자막 전용 화면으로 쓸 수 있게 해 주는 네이티브 앱입니다. 기기를 옆에 두고 평소처럼 TV나 스피커로 게임 소리를 틀어 보세요. ViceFrequency가 마이크로 게임 소리를 인식해 재생되는 내용에 맞춰 자막을 보여 줍니다.

현재 한국어, 중국어(간체), 중국어(번체)를 지원합니다.

iPhone을 세로로 들면 앞뒤 내용까지 함께 읽을 수 있고, 가로로 돌리면 지금 나오는 한 문장에 집중할 수 있습니다. iPad에서는 게임 원문과 한국어 번역을 한 화면에서 함께 읽을 수도 있습니다.

게임 콘솔에 기기를 연결하거나 캡처 카드를 사용할 필요가 없습니다. 필요한 리소스를 설치하면 인터넷 연결 없이 기기에서 바로 게임 소리를 인식합니다.

> **자막 업데이트 및 추가 언어 지원**
>
> ViceFrequency의 번역 자막은 커뮤니티 프로젝트 [liusihang / GTAVI-LocalizationPlus-Translations](https://github.com/liusihang/GTAVI-LocalizationPlus-Translations)에서 제공합니다.
>
> 자막은 앱에서 사용하는 언어로 표시됩니다. 앱 언어를 바꾼 뒤에는 필요한 자막 팩이 없을 때만 추가로 다운로드하면 됩니다. 이미 설치한 다른 언어의 리소스와 읽기 설정은 그대로 유지됩니다. 아직 번역되지 않은 부분은 게임 원문으로 표시됩니다.
>
> 가사는 현재 원문만 제공됩니다.
>
> 기본 설정에서는 앱을 사용하는 동안 Wi-Fi에 연결되어 있으면 현재 언어의 자막 팩이 자동으로 업데이트됩니다. 설정에서 ‘Wi-Fi로 자동 업데이트’를 끌 수 있습니다.
>
> 커뮤니티 번역이 늘어나는 대로 지원 언어도 차츰 늘려 갈 예정입니다.

## 주요 기능

- **라디오 방송**　게임 속 모든 라디오 방송국을 지원합니다. 진행자의 멘트와 뉴스, 광고에 맞춰 자막이 나오고 방송국에 따라 로고와 테마 색상이 자동으로 바뀝니다.
- **노래와 가사**　재생 중인 노래를 인식해 곡명과 아티스트를 알려 주고, 원문 가사가 있으면 노래에 맞춰 보여 줍니다.
- **경찰 무전**　사건 발생 소식부터 용의자의 인상착의, 추격 상황까지 실시간으로 확인할 수 있습니다.
- **팟캐스트**　게임 속 모든 팟캐스트 채널에서 방송에 맞춰 자막을 볼 수 있습니다.
- **NPC 대화**　대화에 맞춰 자막이 표시되고 말하는 사람마다 색상이 달라집니다. 자막 스타일과 표시 우선순위를 직접 설정할 수 있습니다.
- **iPad에서 자막 읽기**　게임 원문과 번역을 함께 볼 수 있습니다. 몰입 모드와 집중 모드 중 하나를 고르고 화면 배치도 바꿀 수 있습니다.
- **iPhone에서 자막 읽기**　세로 화면에서는 앞뒤 내용도 함께 볼 수 있고, 가로 화면에서는 현재 문장에 집중할 수 있습니다. 화면을 돌려도 소리 인식은 계속됩니다.
- **화면 모드**　라이트 모드와 다크 모드를 지원하며 시스템 설정에 따라 자동으로 전환할 수 있습니다.
- **오프라인 인식**　필요한 리소스를 설치하면 인터넷 연결 없이 기기에서 게임 소리를 인식합니다.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/readme/ko/01.webp">
  <source media="(prefers-color-scheme: light)" srcset="assets/readme/light/ko/01.webp">
  <img src="assets/readme/light/ko/01.webp" alt="iPhone과 iPad에 표시된 Flash FM 자막">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/readme/ko/02.webp">
  <source media="(prefers-color-scheme: light)" srcset="assets/readme/light/ko/02.webp">
  <img src="assets/readme/light/ko/02.webp" alt="라디오 방송국별 로고와 테마 색상">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/readme/ko/03.webp">
  <source media="(prefers-color-scheme: light)" srcset="assets/readme/light/ko/03.webp">
  <img src="assets/readme/light/ko/03.webp" alt="라디오 방송과 곡 정보, 원문 가사">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/readme/ko/04.webp">
  <source media="(prefers-color-scheme: light)" srcset="assets/readme/light/ko/04.webp">
  <img src="assets/readme/light/ko/04.webp" alt="경찰 무전으로 전해지는 추격 상황">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/readme/ko/05.webp">
  <source media="(prefers-color-scheme: light)" srcset="assets/readme/light/ko/05.webp">
  <img src="assets/readme/light/ko/05.webp" alt="iPad와 iPhone에서 보는 팟캐스트 자막">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/readme/ko/06.webp">
  <source media="(prefers-color-scheme: light)" srcset="assets/readme/light/ko/06.webp">
  <img src="assets/readme/light/ko/06.webp" alt="화자에 따라 색상이 다른 NPC 대화 자막">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/readme/ko/07.webp">
  <source media="(prefers-color-scheme: light)" srcset="assets/readme/light/ko/07.webp">
  <img src="assets/readme/light/ko/07.webp" alt="iPad의 몰입 모드와 집중 모드, 화면 배치">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/readme/ko/08.webp">
  <source media="(prefers-color-scheme: light)" srcset="assets/readme/light/ko/08.webp">
  <img src="assets/readme/light/ko/08.webp" alt="iPhone 세로 화면과 가로 화면의 자막">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/readme/ko/09.webp">
  <source media="(prefers-color-scheme: light)" srcset="assets/readme/light/ko/09.webp">
  <img src="assets/readme/light/ko/09.webp" alt="라이트 모드와 다크 모드">
</picture>

## 앱 설치

현재 TestFlight에서 ViceFrequency 베타 버전을 무료로 사용해 볼 수 있습니다. 광고나 앱 내 구입이 없으며 별도로 가입할 필요도 없습니다.

- **iOS** · iOS 26.0 이상 · [TestFlight로 참여하기 ↗](https://testflight.apple.com/join/3f5DC64k) · 현재 버전에는 iPhone Duo를 위한 별도 최적화가 적용되지 않았습니다.
- **iPadOS** · iPadOS 26.0 이상 · [TestFlight로 참여하기 ↗](https://testflight.apple.com/join/3f5DC64k)
- **macOS** · 지원 예정입니다. TestFlight를 통해 먼저 배포하고, 이후 GitHub Releases에서도 별도 설치 파일을 제공할 계획입니다.

**처음 설치하는 경우**

1. App Store에서 [TestFlight](https://apps.apple.com/kr/app/testflight/id899247664)를 다운로드해 설치하세요.
2. iPhone이나 iPad에서 [ViceFrequency 베타 테스트 초대 링크](https://testflight.apple.com/join/3f5DC64k)를 여세요.
3. 화면 안내에 따라 초대를 수락하고 ViceFrequency를 설치하세요.

## 시작하기

1. **초기 설정하기**<br>
   ViceFrequency를 열고 앱의 안내에 따라 초기 설정을 진행하세요. 마이크 접근을 요청하는 메시지가 나타나면 허용하세요.

2. **인식용 리소스 다운로드하기**<br>
   자막으로 보고 싶은 내용에 맞춰 리소스 팩을 하나 이상 선택해 다운로드하세요.

   - **기본 리소스 팩**　라디오 방송, 팟캐스트, 노래와 가사
   - **경찰 무전 리소스 팩**　경찰 무전
   - **NPC 대화 리소스 팩**　게임 속 NPC 대화

   현재 앱 언어에 맞는 자막 팩이 자동으로 선택됩니다. 설치를 마치면 오프라인에서도 사용할 수 있습니다.

3. **소리 인식 시작하기**<br>
   iPhone이나 iPad를 TV나 스피커 가까이에 두고 GTA VI의 게임 소리가 밖으로 들리게 해 주세요. ViceFrequency 메인 화면에서 마이크 아이콘을 탭하세요. 설치한 리소스에 포함된 소리를 인식하면 그에 맞춰 자막이 표시됩니다.

리소스별 구성과 업데이트 소식은 [liusihang](https://github.com/liusihang)의 [오디오 인식 데이터베이스](https://github.com/liusihang/Veyra-LocalizationPlus)와 [자막 번역 프로젝트](https://github.com/liusihang/GTAVI-LocalizationPlus-Translations)에서 확인할 수 있습니다.

## 작동 원리

ViceFrequency는 노래를 듣고 제목을 찾아 주는 앱과 비슷한 방식으로 작동합니다.

마이크로 들어온 게임 소리에서 오디오 지문을 추출한 다음, 기기에 저장된 데이터베이스와 대조합니다. 어떤 콘텐츠가 어느 지점까지 재생됐는지 파악한 뒤, 미리 제작한 자막을 재생 시점에 맞춰 보여 줍니다.

소리 인식은 인터넷 연결 없이 기기에서만 이루어집니다. 마이크로 들어온 소리는 녹음 파일로 저장하거나 서버로 전송하지 않습니다.

현재 ViceFrequency는 데이터베이스에 수록된 게임 소리만 인식할 수 있습니다. 주변에서 들리는 말을 실시간으로 번역하는 기능은 지원하지 않습니다.

앱의 네이티브 인터페이스는 SwiftUI로, 오디오 인식 엔진은 C++로 개발했습니다.

## 소리 인식 팁과 자주 묻는 질문

자막이 나오다 말다 한다면 iPhone이나 iPad를 TV나 스피커에 좀 더 가까이 두고 주변 소음을 줄여 보세요. 게임 속 대화와 음악, 총성, 엔진 소리가 겹치면 일부 구간은 인식하기 어려울 수 있습니다.

- **게임 콘솔에 연결해야 하나요?**<br>
  아니요. ViceFrequency는 마이크로 TV나 스피커에서 나오는 게임 소리를 듣습니다. 콘솔에 연결하거나 캡처 카드를 사용할 필요가 없습니다.

- **헤드폰이나 이어폰을 끼고 플레이해도 되나요?**<br>
  네. TV나 스피커에서도 게임 소리가 함께 나와야 합니다. 헤드폰이나 이어폰으로만 들으면 기기의 마이크에 게임 소리가 들어오지 않습니다.

- **일부 구간에서 자막이 나오지 않는 이유가 뭔가요?**<br>
  ‘설정’ → ‘리소스 관리’에서 해당 리소스 팩이 설치되어 있는지 확인하세요. 리소스 팩에 없는 구간이거나 앱이 소리를 인식하지 못한 경우에는 자막이 나오지 않습니다.

- **모든 NPC 대화에 자막이 나오나요?**<br>
  아직 모든 NPC 대화가 수록된 것은 아닙니다. ‘NPC 대화 리소스 팩’을 설치하면 팩에 포함된 대화를 인식했을 때 자막이 표시됩니다.

- **라디오나 음악이 나올 때 NPC 대화 자막이 안 보여요.**<br>
  ‘설정’ → ‘NPC 대화’를 확인하세요. ‘라디오·음악 우선’을 선택하면 방송이나 노래가 나오는 동안에는 대화 자막이 끼어들지 않습니다. ‘대화 우선’으로 바꾸면 방송이나 노래가 나오는 중에도 인식된 NPC 대화가 표시됩니다. 어느 쪽을 선택해도 경찰 무전이 가장 먼저 표시됩니다.

- **왜 일부 자막은 원문만 나오나요?**<br>
  현재 언어의 자막 팩을 아직 다운로드하지 않았거나 일부 내용이 번역되지 않은 경우, 게임 원문이 있으면 원문을 대신 보여 줍니다. iPad에서 계속 원문만 보인다면 ‘자막 언어’가 ‘원문만’으로 설정되어 있는지 확인하세요.

- **자막 언어는 어떻게 바꾸나요?**<br>
  번역 언어는 앱 언어에 따라 결정됩니다. 기기 설정에서 ViceFrequency의 언어를 바꾼 다음 앱을 다시 열고 안내에 따라 필요한 자막 팩을 다운로드하세요.

- **iPhone에서는 왜 원문과 번역을 함께 볼 수 없나요?**<br>
  화면이 작은 iPhone에서도 자막을 여유 있게 읽을 수 있도록 현재는 한 번에 한 언어만 표시합니다. 두 언어를 함께 보려면 iPad의 ‘자막 언어’에서 ‘한국어를 위에’ 또는 ‘원문을 위에’를 선택하세요.

- **계속 인터넷에 연결해 둬야 하나요?**<br>
  아니요. 리소스를 다운로드하거나 업데이트를 확인할 때만 인터넷 연결이 필요합니다. 설치를 마치면 오프라인에서도 게임 소리를 인식합니다.

- **리소스 다운로드에 실패하면 어떻게 하나요?**<br>
  네트워크 연결과 기기의 남은 저장 공간을 확인한 뒤 ‘다시 시도’를 탭하세요. ‘검증된 버전 다운로드’가 보이면 이 옵션을 선택해 설치를 계속할 수 있습니다. 초기 설정을 마쳤다면 ‘설정’ → ‘리소스 관리’에서도 필요한 리소스 팩을 추가로 설치할 수 있습니다.

- **제 목소리가 녹음되거나 서버로 전송되나요?**<br>
  아니요. 마이크로 들어온 소리는 기기에서만 처리하며 녹음 파일로 저장하거나 서버로 전송하지 않습니다. 자세한 내용은 [개인정보 처리방침](https://github.com/CedricChanning/ViceFrequency/blob/main/PRIVACY.md#한국어)을 참고하세요.

- **유료 앱인가요?**<br>
  ViceFrequency는 무료입니다. 광고나 앱 내 구입이 없으며 별도로 가입할 필요도 없습니다.

- **Android나 Windows 버전은 없나요?**<br>
  ViceFrequency는 Apple 플랫폼용으로 개발하고 있습니다. 다른 플랫폼을 사용하신다면 [도움을 주신 분들과 관련 프로젝트](#도움을-주신-분들과-관련-프로젝트)에 소개된 별도 프로젝트를 살펴보세요.

## 피드백 및 문의

ViceFrequency를 사용하면서 불편했던 점이나 추가되었으면 하는 기능이 있다면 알려 주세요. 앱을 개선하는 데 큰 도움이 됩니다.

- **TestFlight(권장)**　충돌 로그 전송, 스크린샷으로 문제 신고, 베타 버전 사용 소감 전달
- [GitHub Issues](https://github.com/CedricChanning/ViceFrequency/issues)　문제 공개 제보, 기능 제안, 처리 상황 확인
- [smartsnail2002@gmail.com](mailto:smartsnail2002@gmail.com)　비공개 제보, 개인정보 관련 문의 및 기타 연락

**TestFlight로 피드백 보내기**

- **앱이 예기치 않게 종료된 경우**　알림이 나타나면 ‘공유’를 탭하고 종료 직전에 무엇을 하고 있었는지 간단히 적어 주세요. 충돌 로그는 원인을 파악하고 문제를 해결하는 데 꼭 필요합니다.
- **스크린샷으로 피드백 보내기**　다른 문제가 생기면 스크린샷을 찍고 미리보기에서 ‘베타 피드백 공유’를 선택하세요. 당시 상황과 진행한 단계, 예상한 결과와 실제로 일어난 일, 같은 방법으로 시도할 때마다 문제가 발생하는지를 최대한 자세히 알려 주세요.

> **괜찮으시다면 피드백을 보낼 때 연락받을 이메일 주소를 남겨 주세요.**
>
> 이메일 주소를 남겨 주시면 개발자가 문제를 재현하는 데 필요한 정보를 여쭤보거나 수정 후 확인을 부탁드릴 수 있습니다. 이메일 주소를 입력하지 않아도 피드백을 보낼 수 있습니다.

자막 인식에 문제가 있다면 기기 모델, 앱 버전, 설치한 리소스 팩과 당시 게임 상황도 함께 알려 주세요.

누구나 볼 수 있는 GitHub 이슈에는 개인 연락처나 사적인 정보, 개인 녹음 파일을 올리지 마세요.

테스트에 참여해 주신 모든 분께 감사드립니다. 보내 주신 의견에 일일이 바로 답해 드리기는 어렵지만, 하나하나 꼼꼼히 읽고 문제를 해결하기 위해 최선을 다하겠습니다.

## 도움을 주신 분들과 관련 프로젝트

다음 프로젝트와 기여자분들 덕분에 ViceFrequency를 만들 수 있었습니다.

- **Windows** · [liusihang / Veyra-LocalizationPlus](https://github.com/liusihang/Veyra-LocalizationPlus)<br>
  GTA VI 오디오 인식 기술을 개발하고 오디오 지문 데이터베이스와 자막 리소스를 구축해 주신 liusihang 님과 Veyra 프로젝트 기여자분들께 감사드립니다.

- **Android** · [cuicui-V5 / gtavi-radio-zh-android](https://github.com/cuicui-V5/gtavi-radio-zh-android)<br>
  모바일 기기에서도 오프라인으로 게임 소리를 인식할 수 있게 해 주신 cuicui-V5 님께 감사드립니다. ViceFrequency의 오디오 인식 엔진은 이 프로젝트의 코드를 이식해 Apple 플랫폼에 맞게 수정한 것입니다.

- **자막 번역** · [liusihang / GTAVI-LocalizationPlus-Translations](https://github.com/liusihang/GTAVI-LocalizationPlus-Translations)<br>
  자막 받아쓰기와 번역, 교정, 유지 관리에 참여해 주신 모든 커뮤니티 기여자분들께 감사드립니다. 덕분에 서로 다른 언어를 쓰는 플레이어들도 바이스 시티의 이야기를 이해할 수 있게 됐습니다.

**자막 작업에 기여해 주신 다음 분들께 특별히 감사드립니다.**

- [liusihang](https://github.com/liusihang)　중국어 간체 및 번체 자막 제작, 자막 업데이트 도구, 번역 프로젝트 관리
- [跨藏哦(k1447266100-alt)](https://github.com/k1447266100-alt)　중국어 간체 및 번체 가사 번역, 원문 교정, 가사 구절 구분 및 표시 시간 수정
- [SongGrylls(sogngrylls)](https://github.com/sogngrylls)　라디오 방송, 팟캐스트, NPC 대화 및 경찰 무전 자막 한국어 번역

[audfprint](https://github.com/dpwe/audfprint), [ORBT](https://github.com/Daniil15DDD/ORBT), [WelcomeKit](https://github.com/atoll-studio/WelcomeKit), [Zstandard](https://github.com/meta/zstd)의 개발자와 기여자분들께도 감사드립니다.

## 저작권 및 고지 사항

ViceFrequency는 독립적으로 개발해 무료로 제공하는 비공식 보조 앱입니다. Rockstar Games 및 Take-Two Interactive와 아무런 제휴 관계가 없으며, 두 회사의 공식 승인이나 후원을 받지 않았습니다.

Grand Theft Auto VI와 관련 상표, 게임 화면, 대사, 라디오 방송국 로고, 음악, 가사 등에 대한 권리는 각 권리자에게 있습니다.

[원본 번역 프로젝트의 라이선스 고지](https://github.com/liusihang/GTAVI-LocalizationPlus-Translations/blob/v1.5.0/LICENSE-TRANSLATIONS.md)에 따라 커뮤니티 기여자가 권리를 보유한 창작 번역문과 용어 자료에는 [CC BY-SA 4.0(저작자표시-동일조건변경허락)](https://creativecommons.org/licenses/by-sa/4.0/deed.ko) 라이선스가 적용됩니다. 게임의 원본 대사와 가사, 그 밖의 제3자 콘텐츠는 이 라이선스의 적용 대상에서 제외됩니다.

ViceFrequency 앱의 소스 코드는 현재 공개되어 있지 않습니다. 이 저장소는 앱 소개, 사용 안내, 문제 접수 및 버전 배포를 위해 운영합니다.

외부 구성 요소의 저작권과 라이선스 정보는 앱의 ‘설정’ → ‘정보’ → ‘타사 라이선스’에서 확인할 수 있습니다.

[개인정보 처리방침](https://github.com/CedricChanning/ViceFrequency/blob/main/PRIVACY.md#한국어)
