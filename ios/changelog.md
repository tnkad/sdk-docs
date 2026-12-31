---
description: 하이브리드(V4) 오퍼월 SDK(iOS) 버전별 변경 사항입니다. 개발사가 직접 보게 되는 동작 변화와 추가된 API 를 정리했습니다.
---

# 릴리스 노트

패키지: `TnkPpiHyb` (SPM, CocoaPods 는 1.0.9 까지) · 설치 방법은 [1. 설치](install.md)를 참고하세요.

- 배포 저장소 · 버전별 바이너리: [tnkad/ios-ppi-hyb-sdk — Releases](https://github.com/tnkad/ios-ppi-hyb-sdk/releases)
- 연동 샘플 (SPM · CocoaPods 예제 각 1개): [tnkad/ios-ppi-hyb-sample](https://github.com/tnkad/ios-ppi-hyb-sample)

과거 버전의 권장 사항은 당시 기준입니다. 현재 사용법은 각 기능 페이지를 따라 주세요.

---

## 1.0.13 — 2026-12-30

- SDK 의 오류 안내 창이 기기 언어에 따라 한국어·영어·일본어로 표시됩니다(그 밖의 언어는 영어). 연동 코드 변경은 필요 없습니다.
- 오퍼월·플레이스먼트 화면 문구는 SDK 버전과 관계없이 기기 언어를 따릅니다. 앱 안에 언어 설정이 따로 있으면 `extraParams` 의 `lang`(`"ko"` · `"en"` · `"ja"`)으로 오퍼월 화면 언어를 정할 수 있으며, 이전 버전에서도 됩니다 — [4. 오퍼월 띄우기](offerwall.md)의 '화면 언어'
- `TnkPpiHybSdk.loadErrorTitle` · `loadErrorMessage` 가 한국어 고정 값에서 기기 언어에 맞는 값으로 바뀌었습니다. 값을 저장해 두지 말고 화면을 띄울 때 읽으세요 — [공개 API 목록](api.md)
- 적립 가능 포인트 조회의 동의 전 실패 메시지(`retMessage`)도 기기 언어로 전달됩니다.

## 1.0.12 — 2026-12-14

- 전체 화면으로 열리는 이벤트 페이지에서 일부 광고가 로딩 중 멈추던 문제를 수정했습니다.
- 1.0.11 에서 일부 이벤트 페이지가 전체 화면 대신 시트로 열리던 문제를 수정했습니다. 연동 코드 변경은 필요 없습니다.

## 1.0.11 — 2026-12-11

- 내부 안정성과 보안을 개선했습니다. 연동 코드 변경은 필요 없습니다.
- 플레이스먼트를 불러오지 못했을 때 `onFailed` 의 코드가 `-3` 으로 전달됩니다(이전 `-1`). 오퍼월을 불러오지 못했을 때의 안내 문구가 바뀌었습니다.

## 1.0.10 — 2026-12-01

- 전체 화면으로 연 오퍼월(`openOfferwall(from:)`)의 화면이 화면 네 변 끝까지 그려집니다. 가로 화면에서는 좌우와 하단 홈 인디케이터 영역까지 오퍼월 배경이 이어지며, 버튼과 글자는 기기 안전 영역 안쪽에 배치됩니다. 화면 안에 삽입한 `TnkOfferwallView` 는 달라진 것이 없습니다. 연동 코드 변경은 필요 없습니다 — [4. 오퍼월 띄우기](offerwall.md)
- 적립 가능 포인트 조회(`getTotalPoint` · `getAdvertiseTotalPoint` · `getProductTotalPoint`)가 TNK 서버 응답 한 번을 최대 약 20초까지 기다립니다(이전 약 10초). 서버 응답이 늦을 때 조회가 실패하거나, `getTotalPoint` 가 일반 광고 포인트가 빠진 합계를 정상으로 돌려주던 경우가 줄어듭니다. 대신 서버가 늦으면 콜백이 그만큼 늦게 올 수 있으니(`getTotalPoint` 는 더 걸릴 수 있음) 결과를 기다리느라 화면을 막지 말고, 포인트 문구 없이 먼저 그린 뒤 결과가 오면 보여 주세요. 연동 코드 변경은 필요 없습니다 — [9. 적립 가능 포인트 조회](total-point.md)의 '서버 응답이 늦을 때'
- 1.0.10 부터는 Swift Package Manager(SPM)로만 제공합니다. CocoaPods 는 1.0.9 가 마지막 버전입니다 — [1. 설치](install.md)

## 1.0.9 — 2026-11-26

- 적립 가능 포인트 조회(`getTotalPoint` · `getAdvertiseTotalPoint` · `getProductTotalPoint`)가 개인정보 수집 동의 전에는 TNK 서버를 호출하지 않고 `isSuccess` 가 `false`, `retCode` 가 `-3` 인 실패 결과를 돌려줍니다. 상수 `TotalPointInfo.retCodePrivacyNotAgreed` 로 구분할 수 있고, 앱은 기존 실패와 같이 포인트 문구를 숨기면 됩니다. 동의는 앱의 `setAgreePrivacy(true)` 또는 오퍼월의 동의 팝업으로 이뤄집니다 — [9. 적립 가능 포인트 조회](total-point.md)의 '동의 전에는 조회하지 않습니다'

## 1.0.8 — 2026-11-26

- 개인정보 보호 매니페스트(`PrivacyInfo.xcprivacy`)에 SDK 가 수집하는 정보, 추적 여부, 사용하는 API 를 선언했습니다. App Store 개인정보 답변을 작성할 때 Xcode 개인정보 보고서(Organizer → Generate Privacy Report)에서 확인할 수 있습니다. 연동 코드 변경은 필요 없습니다 — [1. 설치](install.md)의 'App Store 제출 때 — 개인정보 항목'

## 1.0.7 — 2026-11-11

- 담당자에게 받은 지면 ID 로 광고 묶음 하나를 앱 화면 일부에 보여 주는 플레이스먼트 뷰 `TnkPlacementView` · `TnkPlacementViewDelegate` 를 추가했습니다. 기존 네이티브(V3) SDK 의 `AdPlacementView` 를 이 뷰로 바꿀 수 있습니다 — [10. 플레이스먼트 뷰](placement.md). 기존 앱이 옮길 때 달라지는 점(추가·변경·빠진 것과 이유)은 그 페이지의 '기존 네이티브(V3) SDK 에서 옮겨 오기'에 있습니다
- 기존 `AdPlacementView` 에 있던 기능을 함께 제공합니다 — 클릭한 항목 이름(`onItemClicked` 의 `appName`), 항목을 눌러 연 화면이 닫혔다는 알림(`onItemClosed`), 접지 않고 다시 불러오기(`refresh()`, 기존 `refreshPlacementView()` 대응), 지면 정보(`pubInfo`), 보여 줄 항목 고르기(`filterIds`, 기존 `setFilteringIDs` 대응)
- 지면 높이에 상한을 두는 `maxHeight`(pt)를 추가했습니다. 지면은 내용에 맞춰 늘어나다가 이 높이에서 멈추고 넘치면 뷰 안에서 스크롤됩니다 — [10. 플레이스먼트 뷰](placement.md)의 '최대 높이'
- 지면 테마를 고정하는 `theme`, 광고를 그리지 않고 목록만 받는 `dataOnly` · `adList`(참여 방식 설명 `actionDesc` 포함) · `adListJson`, 코드로 항목 클릭을 실행하는 `clickItem(appId:completion:)` 를 추가했습니다 (기존 `getAdList()` · `onItemClick` 대응). 기존 `getAdListJson()` 을 쓰던 앱은 JSON 키 일부가, `onItemClick` 을 쓰던 앱은 결과 형식이 바뀝니다.

## 1.0.6 — 2026-10-28

- 적립 가능 포인트 합계를 한 번에 받는 `getTotalPoint` 를 추가했습니다. 기존 네이티브(V3) SDK `queryAdvertiseCount` 를 이 함수 하나로 바꿀 수 있습니다. 기존 두 함수(`getAdvertiseTotalPoint` · `getProductTotalPoint`)는 그대로 쓸 수 있습니다 — [9. 적립 가능 포인트 조회](total-point.md)

## 1.0.5 — 2026-10-19

- 개인정보 동의 철회 API `TnkPpiHybSdk.shared.revokePrivacyConsent()` 를 추가했습니다. 앱의 "동의 철회" 동작에서 호출하면 동의가 즉시 해제되고, 열려 있는 오퍼월은 첫 화면부터 다시 열려 동의 팝업을 보여 줍니다. 이후 오퍼월 진입도 동의 팝업부터 시작합니다. 사용자의 철회 동작에서만 호출하세요 — [7. 개인정보 설정](privacy.md)의 '동의 철회' 항목
- 기존 네이티브(V3) SDK(`TnkRwdSdk2`)에서 하이브리드(V4) SDK 1.0.5 이상으로 바로 옮기는 경우, 사용자에게 받은 동의가 같은 사용자라면 그대로 이어집니다. 하이브리드(V4) SDK 에 이미 동의 상태가 저장된 기기(예: 하이브리드(V4) SDK 1.0.2~1.0.4 에서 `setUserName` 을 호출한 기기)에서는 그 상태를 그대로 쓰며, 네이티브(V3) SDK 의 동의를 다시 가져오지 않습니다 — [네이티브(V3) SDK 에서 이관](migration.md)

**오퍼월 업데이트 (SDK 버전과 무관)**

- 추적 허용이 꺼진 상태에서 광고에 참여할 때 뜨는 안내 팝업에 설정 경로 안내 문구(`[설정 > 이 앱 > 추적 허용 > 켜기]`)를 추가했습니다. 앱 업데이트 없이 적용됩니다 — [문제 해결](troubleshooting.md)의 '추적 허용이 필요해요' 항목

## 1.0.4 — 2026-10-07

- 다크모드에서 전체 화면으로 연 오퍼월(`openOfferwall(from:)`)의 상단(상태 바)·하단(홈 인디케이터) 영역이 흰색으로 남아 상태 바 표시가 보이지 않던 문제를 수정했습니다. 상단은 오퍼월 헤더색, 하단은 오퍼월 배경색으로 표시되며 라이트모드는 이전과 같습니다. 연동 코드 변경은 필요 없습니다 — [4. 오퍼월 띄우기](offerwall.md)
- 오퍼월이 열리는 순간 다크모드에서 흰 화면이 잠깐 보이던 현상을 개선했습니다 — [4. 오퍼월 띄우기](offerwall.md)
- 화면 안에 삽입(`TnkOfferwallView`)한 경우에는 상단·하단 영역에 앱 화면의 배경색이 그대로 보이므로, 다크모드에 맞춰 해당 화면의 배경색을 지정해 주세요 — [4. 오퍼월 띄우기](offerwall.md)의 '앱 화면 안에 넣기(삽입)' 항목

## 1.0.3 — 2026-10-06

- 하이브리드(V4) SDK 1.0.1 이하에서 저장된 동의는 동의로 유지되며, 오퍼월의 "개인 정보 수집 동의 해제" 메뉴로 철회할 수 있습니다 — [7. 개인정보 설정](privacy.md)
- 앱을 재설치하거나 데이터를 복원한 뒤에도, 오퍼월의 동의 팝업 표시 여부가 앱의 동의 상태(`isAgreePrivacy()`)와 일치하도록 개선했습니다 — [7. 개인정보 설정](privacy.md)
- 이 버전에서는 `setAgreePrivacy` 를 앱 시작 시마다 `setUserName` 다음에 호출하도록 안내했습니다. **현재 기준:** 앱에서 동의를 직접 받은 사용자에게만 `true` 로 설정하세요. 동의를 철회한 사용자에게 다시 `true` 로 설정하면 철회가 취소됩니다(SDK 1.0.5 이상) — [7. 개인정보 설정](privacy.md)의 '동의 철회' 항목

## 1.0.2 — 2026-10-01

- 최소 지원 iOS 버전을 15.0 으로 상향 — [1. 설치](install.md)
- 오퍼월에서 사용자가 동의·거부한 결과가 SDK 에 저장되어 `isAgreePrivacy()` 에 반영됩니다 — [7. 개인정보 설정](privacy.md)
- `setUserName` 으로 사용자가 바뀌면(최초 지정 포함) 동의 상태가 초기화됩니다. `setUserName` → `setAgreePrivacy` 순서로 호출하세요 — [7. 개인정보 설정](privacy.md)

**오퍼월 업데이트 (SDK 버전과 무관)**

- `setAgreePrivacy(true)` 로 설정한 앱에서는 오퍼월의 동의 팝업과 "개인 정보 수집 동의 해제" 메뉴가 노출되지 않습니다. 이 경우 동의 철회는 앱에서 처리합니다. SDK 1.0.5 부터는 `revokePrivacyConsent()` 를 사용하세요 — [7. 개인정보 설정](privacy.md)의 '동의 철회' 항목
- 특정 광고 진입(adDetail/adJoin/adAction)도 개인정보 동의 확인 후 진행됩니다 — [8. 특정 광고 진입](ad-entry.md)

## 1.0.1 — 2026-09-10

- 적립 가능 포인트 조회 API `getAdvertiseTotalPoint` / `getProductTotalPoint` 를 추가했습니다. 오퍼월을 열지 않고 적립 가능한 포인트 합계를 받아 앱 화면(배너·버튼 등)에 표시할 수 있습니다 — [9. 적립 가능 포인트 조회](total-point.md)

## 1.0.0 — 2026-09-09

- 특정 광고 바로 진입 API `adDetail` / `adJoin` / `adAction` 을 추가했습니다 — [8. 특정 광고 진입](ad-entry.md)
- 기존 네이티브(V3) SDK(`TnkRwdSdk2`)에서 이름이 바뀐 API(`TnkSession`, `initInstance(appId:)` 등)를 그대로 쓰면, 바뀐 이름을 알려 주는 컴파일 오류가 표시됩니다. 이름만 바뀐 API 는 Xcode 의 Fix 버튼으로 바로 바꿀 수 있습니다 — [네이티브(V3) SDK 에서 이관](migration.md)

## 0.1.0 — 2026-08-19

공개 가이드 최초 제공 기준 버전입니다.

- 전체 화면 오퍼월(`openOfferwall(from:)`) 및 화면 안에 삽입(`TnkOfferwallView`)
- 보상 지급 완료 알림(`setRewardListener`) · 범용 이벤트 수신(`setEventListener`)
- ATT 동의 요청(`requestTrackingAuthorization`)
- `tnkscheme://` 딥링크(`handleScheme`)
- 개인정보 동의 · COPPA · GDPR 설정
