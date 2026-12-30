# 동물 포격대 개인정보처리방침

[繁體中文](https://hoshinoapps.github.io/zoozooka-legal/zh-tw/)

시행일: 2027년 1월 6일 (2026년 12월 30일 공지)  
개발자: Hoshino App Studio

**변경 안내** (2026년 12월 30일 공지, 2027년 1월 6일 시행)

- 1항: 처음 실행할 때 나이를 확인하는 방식을 적었습니다. 닉네임과 게스트 계정, 이용 통계(Google Analytics for Firebase), 이용자 번호(MID), 문의 메일로 받는 정보를 새로 적었습니다.
- 6항: 닉네임 저장소와 이용 통계의 처리위탁, 국외 이전을 더했습니다.
- 7항·9항: 정보별 보유 기간과 게임 탈퇴, 삭제 요청 방법을 적었습니다.
- 8항: 대상에서 제외하는 아동의 나이를 대한민국에서는 만 14세 미만으로 바꿨습니다(이전: 만 13세 미만).
- 시행일 전까지는 [2026년 12월 27일 시행 방침](https://github.com/hoshinoapps/zoozooka-legal/blob/359ca076cc38d7aa6664ed398dc199121009f193/index.md)이 적용됩니다.

Hoshino App Studio(이하 "개발자")는 모바일 게임 「동물 포격대」(영문명 Zoozooka : Cannon Battle, 이하 "게임")를 이용하는 분의 개인정보를 소중히 다루며, 「개인정보 보호법」 등 관련 법령을 지킵니다. 이 방침은 게임이 어떤 정보를 어떻게 다루는지 알려 드립니다.

## 1. 개발자가 수집하는 정보

게임에는 이용자가 직접 하는 회원가입이나 로그인이 없습니다. 개발자는 이름, 이메일, 전화번호를 받지 않습니다. 게임이 다루는 정보는 아래와 같습니다.

**기기에만 저장되는 정보.** 게임 진행 상황(스테이지 기록, 코인, 에너지, 퀘스트, 소리·알림 설정, 약관에 동의한 기록, 구매한 상품의 지급 기록 등)은 이용자의 기기 안에만 저장됩니다. 게임 탈퇴를 하거나 앱을 삭제하면 이 정보도 함께 지워집니다.

**나이 확인.** 게임을 처음 실행할 때 나이를 확인합니다. "만 14세 이상입니다"(대한민국 밖에서는 만 13세 이상) 항목에 표시하는 방식이며, 생년월일 같은 정보는 받지 않습니다. 동의한 사실과 시각은 기기 안에만 저장됩니다.

**닉네임과 게스트 계정.** 닉네임은 다른 이용자와 겹치지 않아야 하므로, 닉네임을 정할 때 게임이 닉네임 저장소(Google Firebase)에 다음 정보를 등록합니다.

- 닉네임
- 게스트 계정 식별자: 기기 식별값(Android ID)을 되돌릴 수 없게 변환해 만든 값입니다. 기기 식별값 자체는 전송하지 않습니다.
- 접속할 때의 IP 주소와 기기·앱 정보: Firebase Authentication이 보안을 위해 자동으로 기록합니다.

이 정보는 닉네임이 겹치지 않게 하고, 같은 기기에 게임을 다시 설치했을 때 쓰던 닉네임을 되찾는 데만 씁니다. 게스트 계정은 자동으로 만들어지며, 이용자가 입력하는 것은 닉네임뿐입니다.

**이용 통계(Google Analytics for Firebase).** 게임을 고치고 난이도를 맞추기 위해, 이용자가 약관과 이 방침에 동의한 뒤부터 다음 정보를 수집합니다.

- 게임 이용 기록: 스테이지 시작·종료와 결과, 튜토리얼 진행, 탐험과 일일 퀘스트 이용, 미니펫 구출, 보상형 광고 시청, 구매한 상품의 종류
- 앱 이용 기록: 앱 실행, 업데이트, 삭제 등 Google Analytics가 자동으로 수집하는 항목
- 앱 인스턴스 ID(설치할 때 무작위로 만들어지는 식별자)와 Android 광고 ID
- 기기 정보(기기 모델, 운영체제 버전, 언어, 국가 등)와 IP 주소로 추정한 대략적인 위치. IP 주소 자체는 저장되지 않습니다.

이용 통계는 닉네임, 이용자 번호(MID), 게스트 계정과 연결하지 않습니다. 수집을 원하지 않으면 게임의 설정 → 정보 → 게임 탈퇴(수집이 꺼지고 기기의 분석 식별자가 초기화됩니다)나 앱 삭제로 멈출 수 있으며, 기기 설정에서 광고 ID를 삭제하면 광고 ID는 수집되지 않습니다.

**이용자 번호(MID).** 게임 데이터에는 기기에서 무작위로 만든 이용자 번호(MID)가 들어 있습니다. MID는 기기 정보나 게스트 계정과 연결되지 않으며 서버로 전송되지 않습니다.

**문의 메일.** 이용자가 문의 메일을 보내면 개발자는 보낸 사람의 이메일 주소와 메일에 적힌 내용(MID, 게임 버전, 주문 번호 등)을 받습니다. 이 정보는 문의에 답하고 처리하는 데만 쓰며, 소비자의 불만 또는 분쟁 처리에 관한 기록으로 3년간 보관한 뒤 삭제합니다(「전자상거래 등에서의 소비자보호에 관한 법률」).

## 2. 광고(Google AdMob)

게임은 무료로 제공되며, 운영을 위해 Google LLC의 광고 서비스인 Google AdMob을 사용합니다. 광고를 보여 주는 과정에서 AdMob이 다음 정보를 자동으로 수집할 수 있습니다.

- 광고 ID(Android 광고 ID)
- IP 주소와 이를 바탕으로 추정한 대략적인 위치
- 기기 정보(기기 모델, 운영체제 버전, 언어 설정 등)
- 광고 노출·클릭 등 광고 이용 기록
- 앱 비정상 종료 등 진단 정보

이 정보는 광고 표시, 광고 성과 측정, 부정 클릭 방지, 이용자 관심사에 맞춘 광고 제공에 쓰입니다. 정보 처리에 관한 자세한 내용은 Google의 정책을 참고해 주세요.

- Google 개인정보처리방침: https://policies.google.com/privacy
- Google이 파트너 앱의 정보를 사용하는 방법: https://policies.google.com/technologies/partner-sites

유럽경제지역(EEA), 영국, 스위스 등 동의가 필요한 지역에서는 게임을 처음 실행할 때 광고 동의 화면이 나오며, 이용자가 선택한 대로 광고가 제공됩니다.

## 3. 맞춤형 광고 거부 방법

- Android 기기의 **설정 → 개인정보 보호(또는 Google) → 광고**에서 광고 ID를 재설정하거나 삭제할 수 있습니다.
- 광고 ID를 삭제하면 관심사 기반 맞춤형 광고가 표시되지 않습니다. 이 경우에도 일반 광고는 나올 수 있습니다.
- 게임의 광고는 이용자가 "광고 보기" 버튼을 직접 눌렀을 때만 나오는 보상형 광고입니다. 저절로 뜨는 전면 광고는 없습니다. "광고 패스"를 구매하면 광고를 보지 않고 보상을 바로 받습니다.

## 4. 인앱 결제

게임에는 유료 상품(일회성 상품)이 있으며, Google Play 결제 시스템으로 판매됩니다.

**결제 수단 정보.** 카드 번호 같은 결제 수단 정보는 Google이 이용자에게서 직접 받아 처리합니다. 개발자는 이를 받거나 저장하지 않습니다. 구매 내역 확인과 환불은 Google Play의 정책을 따릅니다.

**게임이 받는 정보.** 게임은 Google Play에서 구매 결과(상품 ID, 주문 번호 등)를 받습니다. 이 정보는 구매한 상품을 게임 안 우편함으로 지급하고, 같은 주문이 두 번 지급되지 않게 하는 데만 쓰입니다. 이용자의 기기 안에 저장되며 개발자의 서버로 전송되지 않습니다.

**Unity로 전송되는 정보.** 게임은 결제 기능에 Unity Technologies의 Unity In-App Purchasing을 사용합니다. 이용자가 구매를 진행하면 이 도구가 다음 정보를 Unity로 전송합니다.

- 구매·거래 정보(상품, 가격, 통화, 주문 번호 등 Google Play가 돌려준 구매 데이터)
- 앱 설치 식별자와 세션 식별자
- 기기 정보(기기 모델, 운영체제 버전, 언어 설정 등)
- IP 주소를 바탕으로 추정한 대략적인 위치(국가)

Unity는 이 정보를 결제 서비스 운영(중복 거래 확인 등)과 매출 집계에 사용합니다. 게임은 광고 ID를 Unity로 보내지 않습니다. 자세한 내용은 Unity의 개인정보처리방침을 참고해 주세요.

- Unity 개인정보처리방침: https://unity.com/legal/game-player-and-app-user-privacy-policy

유료 상품의 구매를 진행하지 않으면 위의 결제 관련 정보는 전송되지 않습니다.

## 5. 게임 알림

게임 알림은 선택 사항입니다. 처음 실행할 때의 동의 화면이나 게임 설정에서 켜고 끌 수 있으며, Android 13 이상에서는 기기의 알림 권한도 허용해야 표시됩니다.

알림을 켜면 에너지가 가득 찼을 때 기기 알림으로 알려 드립니다. 이 알림은 이용자의 기기 안에서 예약되어 표시됩니다. 알림을 위해 푸시 서버를 쓰지 않으며, 푸시 토큰이나 개인정보를 수집하거나 외부로 보내지 않습니다. 알림 설정과 동의한 시각은 기기 안에만 저장됩니다.

밤 9시부터 다음 날 아침 8시까지는 알림을 보내지 않습니다.

## 6. 처리위탁과 국외 이전

개발자는 닉네임 저장소와 게스트 계정, 이용 통계의 운영을 Google LLC의 Firebase 서비스에 맡기고 있습니다(처리위탁). 이 과정에서 1항의 정보가 아래와 같이 국외로 이전됩니다.

| 구분 | 닉네임 저장소·게스트 계정 | 이용 통계 |
|---|---|---|
| 이전받는 자 | Google LLC (Firebase Authentication, Firebase Realtime Database · 연락처: https://support.google.com/policies) | Google LLC (Google Analytics for Firebase · 연락처: https://support.google.com/policies) |
| 이전되는 국가 | 미국(게스트 계정), 싱가포르(닉네임 저장소) | 미국 등 Google이 서버를 운영하는 국가 |
| 이전 항목 | 1항에 적힌 닉네임, 게스트 계정 식별자, IP 주소, 기기·앱 정보 | 1항에 적힌 게임·앱 이용 기록, 앱 인스턴스 ID, 광고 ID, 기기 정보, 대략적인 위치 |
| 이전 시기와 방법 | 닉네임을 정하거나 확인할 때 네트워크로 전송 | 동의한 뒤 게임을 이용하는 동안 네트워크로 전송 |
| 이용 목적 | 닉네임 중복 확인, 재설치 시 닉네임 복원 | 게임 개선을 위한 이용 통계 분석 |
| 보유 및 이용 기간 | 게임 탈퇴 또는 삭제 요청 때까지(7항) | 최대 14개월(7항) |

닉네임 등록은 게임을 이용하는 데 필요합니다. 이용 통계 수집은 1항에 적힌 방법으로 멈출 수 있습니다.

광고 제공과 결제 처리를 위해 2항과 4항의 정보도 아래와 같이 국외로 이전됩니다.

| 구분 | 광고 | 결제 |
|---|---|---|
| 이전받는 자 | Google LLC (연락처: https://support.google.com/policies) | Unity Technologies (연락처: https://unity.com/legal/game-player-and-app-user-privacy-policy) |
| 이전되는 국가 | 미국 등 Google이 서버를 운영하는 국가 | 미국 등 Unity가 서버를 운영하는 국가 |
| 이전 항목 | 2항에 적힌 광고 ID, IP 주소, 기기 정보, 광고 이용 기록, 진단 정보 | 4항에 적힌 구매·거래 정보, 설치·세션 식별자, 기기 정보, 대략적인 위치(국가) |
| 이전 시기와 방법 | 게임에서 광고를 불러오거나 볼 때 네트워크로 전송 | 게임에서 구매를 진행할 때 네트워크로 전송 |
| 이용 목적 | 광고 표시, 광고 성과 측정, 부정 이용 방지, 맞춤형 광고 | 결제 서비스 운영, 중복 거래 확인, 매출 집계 |
| 보유 및 이용 기간 | Google 개인정보처리방침에서 정한 기간 | Unity 개인정보처리방침에서 정한 기간 |

국외 이전을 원하지 않으면 3항의 방법으로 광고 ID를 삭제하거나 앱을 삭제할 수 있습니다. 다만 광고는 게임 운영에 필요하므로 광고 정보 전송을 완전히 막은 채로 게임을 이용하기는 어렵습니다. 결제 관련 정보는 유료 상품의 구매를 진행하지 않으면 전송되지 않습니다.

## 7. 보유 기간과 파기

- 기기에 저장된 게임 기록: 게임 탈퇴를 하거나 앱을 삭제하면 바로 지워집니다.
- 닉네임과 게스트 계정: 게임의 설정 → 정보 → 게임 탈퇴를 하면 바로 삭제되고, 그 닉네임은 다른 이용자가 쓸 수 있게 됩니다. 앱만 삭제하면 같은 기기에 다시 설치할 때 닉네임을 되찾을 수 있도록 남아 있으며, 9항의 방법으로 삭제를 요청할 수 있습니다. 삭제한 정보는 Google의 백업에서도 180일 안에 지워집니다. Firebase Authentication이 기록한 IP 주소는 몇 주 동안 보관됩니다.
- 이용 통계: Google Analytics에 최대 14개월 보관된 뒤 삭제됩니다.
- 문의 메일: 3년간 보관한 뒤 삭제합니다.
- 광고와 결제 과정에서 Google과 Unity가 수집한 정보는 각 회사의 정책에 따라 보관·파기됩니다.

## 8. 아동의 개인정보

게임은 만 14세 미만(대한민국 밖에서는 만 13세 미만) 아동을 대상으로 하지 않으며, 처음 실행할 때 나이를 확인합니다. 개발자는 이 나이 미만 아동의 개인정보를 알면서 수집하지 않습니다. 보호자께서 자녀의 정보가 수집되었다고 생각하시면 아래 연락처로 알려 주세요. 확인되는 대로 필요한 조치를 합니다.

<a id="delete"></a>

## 9. 이용자의 권리와 삭제 요청

이용자는 언제든지 자신의 개인정보에 대해 열람, 정정, 삭제, 처리 정지를 요구할 수 있습니다.

- 닉네임과 게스트 계정: 게임의 설정 → 정보 → 게임 탈퇴로 직접 삭제할 수 있습니다. 게임을 이미 삭제했다면 아래 연락처로 닉네임을 적어 보내 주세요. 확인한 뒤 삭제합니다. 자세한 방법: https://hoshinoapps.github.io/zoozooka-legal/delete
- 이용 통계: 1항에 적힌 방법으로 수집을 멈출 수 있습니다.
- 광고 관련 정보: 3항의 방법이나 Google 계정 설정(https://myadcenter.google.com)에서 관리할 수 있습니다.
- 구매 내역: Google Play 앱의 '결제 및 정기 결제' 메뉴에서 확인할 수 있습니다.
- Unity가 처리하는 정보: Unity 개인정보처리방침에 안내된 방법으로 요청할 수 있습니다.

문의가 있으면 아래 연락처로 알려 주세요.

## 10. 개인정보 보호책임자

- 개발자: Hoshino App Studio
- 이메일: hoshino.appstudio@gmail.com
- 이용약관: https://hoshinoapps.github.io/zoozooka-legal/terms

## 11. 방침의 변경

이 방침이 바뀌면 이 페이지에 새 내용과 시행일을 게시합니다.

---

# Zoozooka : Cannon Battle Privacy Policy

Effective date: January 6, 2027 (announced December 30, 2026)  
Developer: Hoshino App Studio

**What changes** (announced December 30, 2026, in effect from January 6, 2027)

- Section 1: describes how the Game confirms your age at first launch, and newly covers the nickname and guest account, usage statistics (Google Analytics for Firebase), the user number (MID) and what we receive when you e-mail us.
- Section 6: adds the processing and international transfer of the nickname registry and usage statistics.
- Sections 7 and 9: retention for each kind of information, Delete Data in the Game, and how to ask for deletion.
- Section 8: in the Republic of Korea the Game is not directed to children under 14 (before: under 13).
- Until the effective date, the [policy in effect since December 27, 2026](https://github.com/hoshinoapps/zoozooka-legal/blob/359ca076cc38d7aa6664ed398dc199121009f193/index.md) applies.

Hoshino App Studio ("we") makes the mobile game Zoozooka : Cannon Battle (Korean title: 동물 포격대, the "Game"). This policy explains what information the Game handles and how.

## 1. Information we collect

The Game has no sign-up or login for you to go through. We do not ask for your name, email address or phone number. The Game handles the following information.

**Kept on your device only.** Your game progress (stages, coins, energy, quests, sound and notification settings, a record of your agreement to the terms, and a record of the purchases delivered to you) is stored only on your device. Choosing Delete Data in the Game, or uninstalling the Game, deletes it.

**Age confirmation.** The first launch asks you to confirm your age by ticking a line ("I am 14 or older" in the Republic of Korea, "13 or older" elsewhere). We do not ask for your date of birth. The fact and time of your agreement are stored on your device only.

**Nickname and guest account.** No two players can have the same nickname, so when you set yours the Game registers the following in our nickname registry (Google Firebase):

- your nickname
- a guest account identifier: a value made from your device's identifier (Android ID) by a one-way conversion. The device identifier itself is not sent.
- your IP address and device and app information at the time of the request, which Firebase Authentication logs automatically for security

We use this only to keep nicknames unique and to give you back your nickname when you reinstall the Game on the same device. The guest account is created automatically; the nickname is the only thing you type.

**Usage statistics (Google Analytics for Firebase).** To fix and balance the Game, we collect the following once you have agreed to the terms and this policy:

- gameplay events: stage starts, ends and results, tutorial progress, use of Explore and daily quests, pet rescues, rewarded ads watched, and which product was bought
- app events that Google Analytics collects automatically, such as app opens, updates and removal
- an app-instance ID (a random identifier made at installation) and the Android Advertising ID
- device information (model, OS version, language, country and so on) and an approximate location derived from your IP address. The IP address itself is not stored.

Usage statistics are not linked to your nickname, user number (MID) or guest account. To stop the collection, choose Settings → Info → Delete Data in the Game (collection is switched off and the device's analytics identifier is reset) or uninstall the Game. If you delete your advertising ID in your device settings, it is not collected.

**User number (MID).** Your game data includes a user number (MID) made at random on your device. It is not linked to device information or to the guest account and is not sent to a server.

**E-mail to us.** If you e-mail us, we receive your e-mail address and what you write (MID, game version, order number and so on). We use it only to answer and handle your request, keep it for three years as a record of a consumer complaint or dispute as Korean e-commerce law requires, and then delete it.

## 2. Advertising (Google AdMob)

The Game is free and shows ads through Google AdMob, a service of Google LLC. To show ads, AdMob may automatically collect:

- your device's advertising ID (Android Advertising ID)
- your IP address and an approximate location derived from it
- device information such as model, OS version and language
- ad interactions such as impressions and clicks
- diagnostic information such as crash data

Google uses this information to show and measure ads, prevent fraud, and personalize ads. For details, see:

- Google Privacy Policy: https://policies.google.com/privacy
- How Google uses information from sites or apps that use its services: https://policies.google.com/technologies/partner-sites

In regions where consent is required (such as the EEA, the UK and Switzerland), a consent form appears the first time you open the Game, and ads follow your choice.

## 3. Your ad choices

- On Android, go to **Settings → Privacy (or Google) → Ads** to reset or delete your advertising ID.
- If you delete your advertising ID, you will no longer see personalized ads. You may still see non-personalized ads.
- The only ads in the Game are rewarded ads that play when you press a "Watch ad" button yourself. There are no interstitial ads that open on their own. If you buy the "Ad Pass", you collect those rewards right away without watching ads.

## 4. In-app purchases

The Game offers paid items (one-time products), sold through Google Play's billing system.

**Payment details.** Google collects your payment details, such as card numbers, directly from you and handles them. We never receive or store them. Purchase history and refunds follow Google Play's policies.

**What the Game receives.** Google Play returns the result of a purchase (such as the product ID and order number). The Game uses it only to deliver your items to the in-game Mailbox and to make sure the same order is not delivered twice. It is stored on your device and is not sent to any server of ours.

**Information sent to Unity.** Purchases are handled with Unity In-App Purchasing, a tool from Unity Technologies. When you go through a purchase, it sends Unity:

- purchase and transaction information (product, price, currency, order number and other purchase data returned by Google Play)
- an app installation identifier and session identifiers
- device information such as model, OS version and language
- an approximate location (country) derived from your IP address

Unity uses this information to run its purchasing service (for example, to detect duplicate transactions) and for revenue reporting. The Game does not send your advertising ID to Unity. For details, see:

- Unity Privacy Policy: https://unity.com/legal/game-player-and-app-user-privacy-policy

None of this purchase-related information is sent unless you start a purchase.

## 5. Game notifications

Game notifications are optional. You can turn them on or off on the first-launch consent screen or in the Game's settings. On Android 13 and later they are shown only if you also allow the device's notification permission.

When they are on, the Game tells you when your energy is full. These notifications are scheduled and shown on your own device. The Game uses no push server for them and does not collect or send a push token or any personal information. Your notification choice and the time you agreed are stored only on your device.

No notification is sent between 9 PM and 8 AM.

## 6. Processors and international transfer

We use Google LLC's Firebase services to run the nickname registry and guest accounts (Firebase Authentication and Firebase Realtime Database) and usage statistics (Google Analytics for Firebase). Google processes the information in section 1 for us: guest account data in the United States, the nickname registry in Singapore, and usage statistics in the United States and other countries where Google operates. Registering a nickname is necessary to use the Game. You can stop usage statistics as described in section 1.

The information in section 2 is sent to Google LLC, and the information in section 4 is sent to Unity Technologies. Each may process it in the United States and other countries where it operates, and keeps it for the periods set out in its own privacy policy.

## 7. Retention and deletion

- Game data on your device is deleted when you choose Delete Data in the Game or uninstall the Game.
- Nickname and guest account: deleted at once when you choose Settings → Info → Delete Data in the Game; the nickname then becomes available to other players. If you only uninstall the Game, they are kept so that you get your nickname back when you reinstall on the same device, and you can ask us to delete them as described in section 9. Deleted information is removed from Google's backups within 180 days. IP addresses logged by Firebase Authentication are kept for a few weeks.
- Usage statistics are kept in Google Analytics for up to 14 months and then deleted.
- E-mail you send us is kept for three years and then deleted.
- Information collected by Google and Unity for ads and payments is kept and deleted under their own policies.

## 8. Children

The Game is not directed to children under 13 (under 14 in the Republic of Korea), and asks you to confirm your age the first time you open it. We do not knowingly collect personal information from children under that age. If you believe a child's information has been collected, please contact us and we will act on it promptly.

<a id="delete-en"></a>

## 9. Your rights and deletion requests

You may ask to access, correct, delete or stop the processing of your personal information.

- Nickname and guest account: delete them yourself with Settings → Info → Delete Data in the Game. If you have already uninstalled the Game, e-mail us your nickname at the address below and we will delete them after checking. Steps: https://hoshinoapps.github.io/zoozooka-legal/delete
- Usage statistics: stop the collection as described in section 1.
- Ad-related information: manage it as described in section 3 or at https://myadcenter.google.com.
- Purchase history: see the Google Play app under Payments & subscriptions.
- Information handled by Unity: use the methods described in Unity's privacy policy.

Contact us with any questions.

## 10. Contact

- Developer: Hoshino App Studio
- Email: hoshino.appstudio@gmail.com
- Terms of Service: https://hoshinoapps.github.io/zoozooka-legal/terms

## 11. Changes

If this policy changes, we will post the new version and its effective date on this page.
