---
description: 오퍼월을 열기 전에 앱 화면에 "최대 적립 가능 포인트" 를 보여 주기 위한 getTotalPoint(합계를 한 번에) · getAdvertiseTotalPoint · getProductTotalPoint 사용 방법과, 결과 값별(nil · 실패 응답 · 동의 전 · 한쪽만 실패 · 정상) 처리 방법을 설명합니다.
---

# 9. 적립 가능 포인트 조회

이 페이지에서 하는 일: 오퍼월에 들어가기 전에 앱 화면에 **"지금 최대 N 포인트 적립 가능"** 같은 문구를 보여 주기 위해, 현재 참여할 수 있는 광고의 적립 포인트 합계와 광고 수를 조회합니다.

---

## 언제 필요한가

**선택 사항**입니다. 앱의 오퍼월 입구(버튼·배너 등)에 적립 가능 포인트를 보여 주고 싶은 개발사에 필요합니다. iOS SDK 1.0.1 이상에서 일반 광고·구매형 광고를 각각 조회하는 `getAdvertiseTotalPoint` · `getProductTotalPoint` 를 사용할 수 있고, 둘의 합계를 한 번에 받는 `getTotalPoint` 는 **1.0.6 이상**에서 사용할 수 있습니다.

- 앱 ID 설정과 `setUserName` 호출을 마친 뒤에 조회하세요. ([3. 초기화](initialize.md) 참고)
- 문구가 보이는 화면이 나타날 때마다(`viewWillAppear` 등) 조회하면 최신 값을 보여 줄 수 있습니다. 호출할 때마다 서버에 조회하며, 참여할 수 있는 광고가 줄어들면 값도 바뀝니다.
- **개인정보 수집 동의를 받기 전에는 TNK 서버를 호출하지 않고 실패 결과를 돌려줍니다** (SDK 1.0.9 이상). 동의는 앱에서 `setAgreePrivacy(true)` 로 알렸거나 사용자가 오퍼월의 동의 팝업에서 동의한 상태를 말합니다. 자세한 내용은 아래 '동의 전에는 조회하지 않습니다'를 참고하세요.

---

## 호출하는 방법

### 합계를 한 번에 받기 (`getTotalPoint`, 1.0.6 이상)

일반 광고(비구매형, PPI)와 구매형 광고(CPS)의 적립 가능 포인트·광고 수를 **합산해서 한 번에** 돌려줍니다. 오퍼월 입구에 "최대 N 포인트" 하나만 보여 주는 앱은 이 함수를 쓰세요.

```swift
TnkPpiHybSdk.shared.getTotalPoint { [weak self] info in
    guard let info = info, info.isSuccess, info.adCount > 0 else {
        self?.button.isHidden = true   // 조회에 실패했거나 참여할 광고가 없으면 문구를 숨깁니다
        return
    }
    self?.button.setTitle("최대 \(info.pointAmount)P 적립 가능 (\(info.adCount)개)", for: .normal)
    self?.button.isHidden = false
}
```

- 콜백은 **항상 메인 스레드**에서 한 번 호출됩니다. 곧바로 UI 를 갱신해도 됩니다.
- 일반 광고와 구매형 광고를 각각 조회하므로, 함수 하나만 호출할 때보다 조금 더 걸릴 수 있습니다. 서버가 늦을 때의 처리는 아래 '서버 응답이 늦을 때'를 참고하세요.
- **한쪽 조회만 실패하면** 성공한 쪽의 값만 담아 정상(`isSuccess` 가 `true`)으로 돌려줍니다. 이때는 합계가 평소보다 작게 보일 수 있고, 어느 쪽이 실패했는지는 알 수 없습니다. 일반·구매형을 정확히 나눠 보여 주거나 실패를 구분해야 하면 아래 두 함수를 각각 호출하세요.
- 두 조회가 모두 실패하면 `info` 가 `nil` 이거나 `isSuccess` 가 `false` 입니다. 앱 처리는 아래 두 함수와 같습니다(문구를 숨깁니다).
- 앱에 보여 줄 포인트 단위(예: `P`)는 앱에서 붙입니다.

> SDK 1.0.5 이하에서는 `getTotalPoint` 가 없습니다. 아래 두 함수를 각각 호출해 `pointAmount` · `adCount` 를 더하세요 ([네이티브(V3) SDK 에서 이관](migration.md)의 '포인트 조회' 항목에 예제가 있습니다).

### 일반·구매형을 나눠 보기 (`getAdvertiseTotalPoint` · `getProductTotalPoint`)

일반 광고와 구매형 광고를 따로 보여 주거나, 한쪽 조회 실패를 구분해야 할 때 씁니다. 광고 종류에 따라 함수가 둘로 나뉩니다.

| 함수 | 조회하는 광고 |
|---|---|
| `getAdvertiseTotalPoint` | 일반 광고(비구매형, PPI) — 설치·실행·액션형 등 구매형이 아닌 광고 |
| `getProductTotalPoint` | 구매형 광고(CPS) — 쇼핑 적립 광고 |

```swift
let sdk = TnkPpiHybSdk.shared

// 일반 광고(비구매형)
sdk.getAdvertiseTotalPoint { [weak self] info in
    guard let info = info, info.isSuccess, info.adCount > 0 else {
        self?.button.isHidden = true   // 조회에 실패했거나 참여할 광고가 없으면 문구를 숨깁니다
        return
    }
    self?.button.setTitle("최대 \(info.pointAmount)P 적립 가능 (\(info.adCount)개)", for: .normal)
    self?.button.isHidden = false
}

// 구매형 광고
sdk.getProductTotalPoint { info in
    // 위와 같은 방식으로 info 를 확인합니다
}
```

- 콜백은 **항상 메인 스레드**에서 호출됩니다. 곧바로 UI 를 갱신해도 됩니다.
- 조회에 실패해도 콜백이 호출됩니다. 이때 `info` 가 `nil` 이거나 `isSuccess` 가 `false` 입니다.
- 앱에 보여 줄 포인트 단위(예: `P`)는 앱에서 붙입니다.

---

## 결과 값별 동작

콜백으로 받은 값에 따라 처리하세요. 세 함수 모두 같은 `TotalPointInfo` 를 돌려줍니다.

| 콜백으로 받은 값 | 의미 | 앱이 할 일 |
|---|---|---|
| `nil` | 통신 오류, 인증 실패, 응답을 읽지 못한 경우입니다 (`getTotalPoint` 는 일반·구매형 조회가 모두 실패했을 때 올 수 있습니다) | 문구를 숨깁니다. 사유는 개발 빌드에서 켠 로그에서 확인합니다 |
| `isSuccess` 가 `false` 이고 `retCode` 가 `TotalPointInfo.retCodePrivacyNotAgreed`(`-3`) 인 결과 | 개인정보 수집 동의 전이라 서버를 호출하지 않았습니다 (SDK 1.0.9 이상). `pointAmount` · `adCount` 는 `0` 입니다 (`getTotalPoint` 는 주로 두 조회가 모두 동의 전으로 막혔을 때 옵니다) | 다른 실패와 같이 문구를 숨깁니다. 동의를 받은 뒤 다시 조회하면 정상 값이 옵니다 |
| `isSuccess` 가 `false` 인 그 밖의 결과 | 서버가 실패로 응답했습니다. 사유는 `retMessage`, 응답 코드는 `retCode` 에 있습니다 (`getTotalPoint` 는 두 조회가 모두 실패했을 때 올 수 있습니다) | 문구를 숨깁니다 |
| `isSuccess` 가 `true` 인 결과 | 정상입니다 (`getTotalPoint` 는 일반·구매형 중 한쪽만 실패해도 성공한 쪽 값으로 이 결과가 옵니다. 값이 평소보다 작을 수 있습니다) | `pointAmount` · `adCount` 를 보여 줍니다. 둘이 `0` 이면 적립 가능한 광고가 없는 것이므로 문구를 숨기는 것을 권장합니다 |

서버가 실패로 응답한 경우와 동의 전인 경우에는 `nil` 이 아니라 `isSuccess` 가 `false` 인 결과가 옵니다. 그래서 위 예제처럼 **`nil` 과 `isSuccess` 를 모두 확인**해야 합니다.
`enableLogging(_:)` 사용법은 [3. 초기화](initialize.md)를 참고하세요.

## `TotalPointInfo`

| 필드 | 타입 | 설명 |
|------|------|------|
| `pointAmount` | `Int64` | 적립 가능 포인트 총합. 없으면 `0` |
| `adCount` | `Int` | 적립 가능 광고 수. 없으면 `0` |
| `isSuccess` | `Bool` | 서버가 성공으로 응답했는지. `retCode` 가 `0` 이면 `true` |
| `retCode` | `Int` | 응답 코드. `0` 이면 성공, 응답 코드가 없으면 `-1`, 개인정보 동의 전이라 서버를 호출하지 않았으면 `-3` (`TotalPointInfo.retCodePrivacyNotAgreed`, SDK 1.0.9 이상) |
| `retMessage` | `String?` | 실패 메시지. 없으면 `nil`. 동의 전에는 "개인정보 수집 동의 전에는 적립 가능 포인트를 조회하지 않습니다." (iOS SDK 1.0.13 이상은 기기 언어에 따라 한국어·영어·일본어) |

> 이 값은 **광고 참여로 받을 수 있는 포인트의 총합**입니다.
> 사용자가 이미 적립한 **잔액**과는 다른 개념입니다. 잔액은 개발사 포인트 시스템이
> [서버 보상 콜백](../common/server-callback.md)으로 적립한 값을 직접 관리합니다.

---

## 서버 응답이 늦을 때

서버 응답 한 번을 최대 약 20초까지 기다립니다 (SDK 1.0.10 이상, 1.0.9 이하는 약 10초). 서버가 늦으면 그만큼 콜백이 늦게 올 수 있고, `getTotalPoint` 는 일반 광고와 구매형 광고를 차례로 조회하므로 더 걸릴 수 있습니다. 드물게 조회 한 번이 20초를 넘을 수도 있습니다. 그래도 응답이 없으면 통신 오류와 같이 `nil` 이 옵니다 — 문구를 숨깁니다. 결과를 기다리느라 화면을 막지 마세요. 포인트 문구 없이 화면을 먼저 그린 뒤, 콜백이 오면 문구를 보여 주세요. 연동 코드를 바꿀 필요는 없습니다.

---

## 동의 전에는 조회하지 않습니다

SDK 1.0.9 이상에서는 개인정보 수집 동의 전에 세 함수를 호출하면 TNK 서버에 요청하지 않고, 아래 값의 실패 결과를 메인 스레드에서 한 번 돌려줍니다.

| 필드 | 값 |
|---|---|
| `isSuccess` | `false` |
| `retCode` | `-3` — 상수 `TotalPointInfo.retCodePrivacyNotAgreed` |
| `retMessage` | 개인정보 수집 동의 전에는 적립 가능 포인트를 조회하지 않습니다. (iOS SDK 1.0.13 이상은 기기 언어에 따라 한국어·영어·일본어) |
| `pointAmount` · `adCount` | `0` |

- **동의로 보는 경우:** 앱이 `setAgreePrivacy(true)` 를 호출했거나, 사용자가 오퍼월 안의 개인정보 수집 동의 팝업에서 동의한 경우입니다. 현재 상태는 `isAgreePrivacy()` 로 읽습니다 ([7. 개인정보 설정](privacy.md)).
- **동의 전으로 보는 경우:** `isAgreePrivacy()` 가 `false` 인 동안은 모두 동의 전으로 봅니다. 예: `revokePrivacyConsent` 호출 뒤, `setAgreePrivacy(false)` 호출 뒤, 사용자가 오퍼월 도움말에서 동의를 해제한 뒤, 다른 회원 ID 로 `setUserName` 호출 뒤.
- 앱 처리는 다른 실패와 같습니다. 위 예제의 `guard` 조건을 그대로 두면 문구가 숨겨집니다. 동의 전 때문인지 알아야 하면 `retCode` 를 상수와 비교하세요.

```swift
if let info = info, info.retCode == TotalPointInfo.retCodePrivacyNotAgreed {
    // 동의 전입니다. 동의를 받은 뒤 다시 조회하세요
}
```

- 동의 여부는 호출할 때 확인합니다. 호출할 때 동의 전이었다면 곧바로 동의가 이뤄져도 그 호출의 결과는 `-3` 입니다. 동의 후에 다시 호출하세요.
- 조회하는 도중에 동의가 철회되면, 서버에 요청하기 직전에 다시 확인해 그 요청은 보내지 않습니다.
- `getTotalPoint` 는 일반·구매형 조회가 모두 동의 전으로 막히면 `-3` 결과를 돌려줍니다. 일반 광고 조회가 성공한 뒤 동의가 철회돼 구매형 조회만 막힌 경우에는 '한쪽만 실패' 규칙대로 성공한 쪽의 값이 옵니다.

---

## 기존 네이티브(V3) SDK 와 다른 점

| 기존 네이티브(V3) SDK (`TnkRwdSdk2`) | 하이브리드(V4) SDK |
|---|---|
| `queryAdvertiseCount` — 일반 광고와 구매형 광고의 광고 수·포인트 합계를 **한 번에** 돌려줌 | `getTotalPoint`(1.0.6 이상) 하나로 바꿀 수 있습니다. 일반·구매형 합계를 `pointAmount`, 광고 수를 `adCount` 로 한 번에 돌려줍니다. 1.0.5 이하에서는 `getAdvertiseTotalPoint`(일반 광고)와 `getProductTotalPoint`(구매형 광고)를 **각각 호출**해 두 결과의 `pointAmount`(광고 수는 `adCount`)를 더하세요 |
| 개인정보 동의 전 조회 — V4 에서 달라지는 점 | V4 SDK(iOS 1.0.9 이상)는 개인정보 동의 전에는 조회하지 않고 `retCode` `-3`(`TotalPointInfo.retCodePrivacyNotAgreed`)을 돌려줍니다. 기존 코드를 옮긴 앱은 동의 전에는 포인트 문구가 보이지 않을 수 있습니다. |
| `queryPoint` — 사용자 보유 포인트(잔액) 조회 | 현재 하이브리드(V4) SDK 에서는 제공하지 않습니다. 잔액은 서버 보상 콜백으로 받은 값을 개발사에서 관리해 주세요. TNK 서버에서 포인트를 관리하던 앱은 담당자에게 문의해 주세요 |

기존 `queryAdvertiseCount` 코드를 옮기는 방법은 [네이티브(V3) SDK 에서 이관](migration.md)을 참고하세요.

---

## 계정을 바꿀 때

로그아웃 후 다른 계정으로 로그인해 `setUserName` 으로 사용자를 바꿨다면, 조회하기 전에 `clearApiSession()` 을 한 번 호출하세요.

```swift
sdk.setUserName("새-사용자-식별값")
sdk.clearApiSession()   // 이전 사용자 정보로 조회가 이어지지 않도록
```

호출하지 않으면 이전 사용자 정보로 조회가 이어질 수 있습니다. 계정을 바꾸지 않는 앱은 호출하지 않아도 됩니다.

---

지원 기능은 순차적으로 확대하고 있습니다.

다음: [10. 플레이스먼트 뷰](placement.md)
