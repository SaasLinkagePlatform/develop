## 모바일공무원인증 연계 API

### 개요

- 브라우저에 민간SaaS 로그인이 되어 있으면, 다른 민간 SaaS에서는 로그인이 불필요합니다. (단, 동일 브라우저 내 탭에서만 가능)
- 로그인 방식은 세 가지입니다. 이용기관 정책(지원 디바이스, 지원 브라우저 등)에 맞는 방식을 선택합니다.

| 방식 | 사용 환경 | 연계 방법 | 안내 |
|---|---|---|---|
| 기본 로그인 (QR / PUSH) | PC·모바일 브라우저 | `/oauth2/authorize` 호출 → 로그인 화면 | [(1) 로그인](#1-로그인) |
| Web to App | 모바일 브라우저 | 기본 로그인과 동일. 로그인 화면의 **APP 탭**에서 모바일 공무원증 앱 실행 | [(4) Web to App](#4-web-to-app) |
| App to App | 자사 모바일 앱 (WebView 미사용) | 앱에서 API 를 직접 호출하고 모바일 공무원증 앱 실행 | [(5) App to App](#5-app-to-app) |

- 개발용 서버: `https://saas.go.kr/stg/auth`
    - 테스트 공무원증이 있거나 개발 시 사용
    - 테스트용 모바일 공무원증 앱이 설치되어 있어야 합니다.
- 운영용 서버: `https://saas.go.kr/auth`
    - 테스트 공무원증 사용 불가

### API 목록

| 요청 URL                   | 메서드  | 응답 형식    | 설명                                             |
|--------------------------|------|----------|------------------------------------------------|
| `/oauth2/authorize`      | GET  | Redirect | 연계 API에게 권한 인증을 요청하는 API (로그인 화면으로 이동)         |
| `/oauth2/token`          | POST | JSON     | 연계 API에 Access Token / Refresh Token을 요청하는 API |
| `/oauth2/userinfo`       | GET  | JSON     | 로그인한 사용자 정보를 요청하는 API                          |
| `/oauth2/connect/logout` | GET  | Redirect | 로그인한 사용자의 세션을 만료시키는 API                        |
| `/mobile/authorize`      | POST | JSON     | App to App 권한 인증을 요청하는 API                     |
| `/mobile/txCheck`        | POST | JSON     | App to App 검증 완료 여부를 확인하는 API                  |
| `/login`                 | POST | JSON     | App to App 검증 후 authorization code 를 발급받는 API   |

***[에러코드](#에러-코드)는 문서 최하단에 있습니다.***

---

### API 명세

### (1) 로그인

기본 로그인과 Web to App 은 같은 방법으로 호출합니다.

#### 가. 인가 코드 요청

- 요청 방식: `GET`
- 요청 URI: `/oauth2/authorize`

##### 요청 파라미터

| 항목                    | 타입     | 설명               | 비고(예시)                                |
|-----------------------|--------|------------------|---------------------------------------|
| response_type         | string | code             | 고정값                                   |
| scope                 | string | openid           | 고정값                                   |
| client_id             | string | 지정한 client_id    | 연계서비스 ID (ex: `LKSV2099010119000196`) |
| redirect_uri          | string | 지정한 redirect_uri | ex) `http://testsaas.com/oauth/callback` |
| state                 | string | 랜덤 문자열           | 선택(권장) 응답의 `state`가 보낸 값과 같은지 확인 |
| nonce                 | string | 랜덤 문자열           | 선택(권장) `id_token`의 `nonce`가 보낸 값과 같은지 확인 |
| code_challenge        | string | `code_verifier`로 만든 값 | 선택. 아래 "PKCE 사용 방법" 참고 |
| code_challenge_method | string | S256             | 선택. `code_challenge` 사용 시 고정값        |

- `redirect_uri`는 통합관리포털에서 이용 신청 시 입력하며, 이후 운영 메뉴(`운영관리 > 연계서비스`)에서 수정 및 추가할 수 있습니다.
- Web to App 을 위해 별도 파라미터를 추가할 필요는 없습니다.
- `code_challenge`(PKCE)는 이 로그인 방식에서 선택입니다. 다만 짝을 맞춰야 합니다.
    - 인가 코드 요청에 `code_challenge`를 보냈으면, 토큰 요청에 `code_verifier`를 반드시 보내야 합니다.
    - 인가 코드 요청에 `code_challenge`를 보내지 않았으면, 토큰 요청에도 `code_verifier`를 보내지 않습니다.
- [App to App](#5-app-to-app) 은 PKCE가 필수입니다. `/mobile/authorize` 요청에 `code_challenge`가 없으면 오류가 발생합니다.

##### PKCE 사용 방법

PKCE는 인가 코드(`code`)가 중간에 유출되더라도 다른 사람이 그 코드로 토큰을 발급받지 못하게 하는 보안 기능입니다. 기본 로그인에서는 선택이지만 사용을 권장합니다. App to App 에서는 필수입니다.

1. 로그인을 시작할 때마다 **`code_verifier`** 를 새로 만듭니다. 43~128자의 랜덤 문자열이며, 영문 대소문자·숫자와 `-` `.` `_` `~`만 쓸 수 있습니다. 이 값은 외부에 보내지 말고 자사 서버(세션 등)에 보관합니다.
2. `code_verifier`를 SHA-256으로 해시하고, 그 결과를 Base64URL로 인코딩해 **`code_challenge`** 를 만듭니다. Base64URL은 Base64에서 `+`를 `-`로, `/`를 `_`로 바꾸고 끝의 `=`를 뺀 형식입니다.
3. 인가 코드 요청에 `code_challenge`와 `code_challenge_method=S256`을 넣습니다.
4. [Token 요청](#나-token-요청) 때 1번에서 보관한 `code_verifier`를 넣습니다. 서버가 두 값이 짝이 맞는지 확인합니다.

| 항목             | 예시 값                                          |
|----------------|-----------------------------------------------|
| code_verifier  | `dBjftJeZ4CVP-mJ92K9zHJbMp-Wg1OYqFR3Tq_Y_ZvI` |
| code_challenge | `BAMqHrLVS0nyvdohJko3B888hxeYdq2Btj4IEhttsKg` |

- Java 예시

```java
import java.nio.charset.StandardCharsets;
import java.security.MessageDigest;
import java.security.SecureRandom;
import java.util.Base64;

byte[] random = new byte[32];
new SecureRandom().nextBytes(random);
String codeVerifier = Base64.getUrlEncoder().withoutPadding().encodeToString(random);

byte[] hash = MessageDigest.getInstance("SHA-256")
        .digest(codeVerifier.getBytes(StandardCharsets.US_ASCII));
String codeChallenge = Base64.getUrlEncoder().withoutPadding().encodeToString(hash);
```

- JavaScript 예시 (브라우저, Node.js 18 이상)

```javascript
const base64Url = (bytes) =>
  btoa(String.fromCharCode(...new Uint8Array(bytes)))
    .replace(/\+/g, '-').replace(/\//g, '_').replace(/=+$/, '');

const codeVerifier = base64Url(crypto.getRandomValues(new Uint8Array(32)));
const hash = await crypto.subtle.digest('SHA-256', new TextEncoder().encode(codeVerifier));
const codeChallenge = base64Url(hash);
```

##### 요청 URI 예시

```text
https://saas.go.kr/auth/oauth2/authorize?
    response_type=code&
    scope=openid&
    client_id=연계서비스ID&
    redirect_uri=지정한 redirect_uri&
    state=랜덤 문자열&
    nonce=랜덤 문자열
```

##### 응답 Redirection URI 예시

```text
https://지정한 redirect_uri?code=코드값&state=요청 시 전달한 값
```

- 프로세스

    1) 로그인이 되어 있지 않았으면 로그인 페이지로 이동합니다.
    2) 로그인 페이지에서 QR·PUSH 인증(모바일에서는 APP 인증도 가능)으로 로그인에 성공하면 redirect_uri 페이지로 이동합니다.
    3) 로그인이 되어 있는 경우 즉시 redirect_uri 페이지로 이동합니다.

##### 사후 처리

- Redirection URI에서 취득한 Authorization Code를 사용하여 Token을 발급합니다.

#### 나. Token 요청

- 요청 방식: `POST`
- 요청 URI: `/oauth2/token`

##### 요청 헤더

| 항목           | 설명                                  | 비고(예시) |
|--------------|-------------------------------------|--------|
| Content-Type | `application/x-www-form-urlencoded` | 고정값    |

##### 요청 본문

| 항목            | 타입     | 설명                   | 비고(예시)                                   |
|---------------|--------|----------------------|------------------------------------------|
| grant_type    | string | `authorization_code` | 고정값                                      |
| client_id     | string | 지정한 client_id        | 연계서비스 ID (ex: `LKSV2099010119000196`)    |
| client_secret | string | 지정한 client_secret    | API 키                                    |
| redirect_uri  | string | 지정한 redirect_uri     | 인가 코드 요청 때와 같은 값                         |
| code          | string | 발급 받은 code           | -                                        |
| code_verifier | string | PKCE 원본 값            | 인가 코드 요청 시 `code_challenge`를 보낸 경우 필수 |

##### 응답 항목

| 항목            | 타입      | 설명                   | 비고(예시) |
|---------------|---------|----------------------|--------|
| access_token  | string  | API 요청 인증에 사용        | -      |
| refresh_token | string  | Access Token 갱신에 사용  | -      |
| id_token      | string  | 로그아웃 시 사용            | -      |
| scope         | string  | `openid`             | 고정값    |
| token_type    | string  | `Bearer`             | 고정값    |
| expires_in    | Integer | Access Token 유효기간(초) | `3600` |

##### 사후 처리

1) 응답받은 `access_token`, `refresh_token`, `id_token` 값을 Cookie, Local Storage 등에 저장합니다.
2) `access_token`을 사용하여 로그인한 사용자 정보를 조회합니다.

#### 다. 사용자 정보 조회

- 요청 방식: `GET`
- 요청 URI: `/oauth2/userinfo`

##### 요청 헤더

| 항목            | 설명                       | 비고(예시) |
|---------------|--------------------------|--------|
| Authorization | `Bearer ${ACCESS_TOKEN}` | -      |

##### 응답 항목

| 항목       | 타입     | 설명           | 비고(예시) |
|----------|--------|--------------|--------|
| cn       | string | 사용자 식별값      | -      |
| name     | string | 사용자 이름       | -      |
| instCode | string | 사용자가 속한 부서코드 | -      |

---

### (2) Token 갱신

인증을 위한 Access Token의 유효기간은 1시간으로, Access Token이 만료되면 갱신요청을 하여 Token을 갱신할 수 있습니다.

- 요청 방식: `POST`
- 요청 URI: `/oauth2/token`

##### 요청 헤더

| 항목           | 설명                                  | 비고(예시) |
|--------------|-------------------------------------|--------|
| Content-Type | `application/x-www-form-urlencoded` | -      |

##### 요청 본문

| 항목            | 타입     | 설명                | 비고(예시)                                 |
|---------------|--------|-------------------|----------------------------------------|
| grant_type    | string | `refresh_token`   | 고정값                                    |
| client_id     | string | 지정한 client_id     | 연계서비스 ID <br> ex) LKSV2099010119000196 |
| client_secret | string | 지정한 client_secret | API 키                                  |
| refresh_token | string | 저장한 refresh_token | -                                      |

##### 응답 항목

| 항목            | 타입      | 설명                          | 비고(예시) |
|---------------|---------|-----------------------------|--------|
| access_token  | string  | API 요청 인증에 사용               | -      |
| refresh_token | string  | Access Token 갱신에 사용         | -      |
| id_token      | string  | 로그아웃 시 사용                   | -      |
| scope         | string  | `openid`로 고정                | 고정값    |
| token_type    | string  | `Bearer`로 고정                | 고정값    |
| expires_in    | Integer | 3600 (Access Token 유효기간(s)) | -      |

##### 사후 처리

- 갱신받은 `access_token`, `refresh_token`, `id_token` 값을 Cookie, Local Storage 등에 저장합니다.

---

### (3) 로그아웃

- 요청 방식: `GET`
- 요청 URI: `/oauth2/connect/logout`

##### 요청 파라미터

| 항목                       | 타입     | 설명               | 비고(예시)                   |
|--------------------------|--------|------------------|--------------------------|
| id_token_hint            | string | 저장된 id_token     | 필수                       |
| post_logout_redirect_uri | string | 지정한 로그아웃 후 이동 URI | 예: `http://testsaas.com` |

- `post_logout_redirect_uri`는 통합관리포털에서 등록한 값이어야 합니다. 등록되지 않은 값으로 요청하면 오류가 발생합니다.

##### 사후 처리

- 로그아웃에 성공하면 지정한 post_logout_redirect_uri 페이지로 이동되며, 저장된 access_token, refresh_token, id_token을 삭제합니다.

---

### (4) Web to App

모바일 브라우저에서 로그인 화면을 띄운 뒤, 버튼으로 모바일 공무원증 앱을 실행해 로그인하는 방식입니다.
**연계 API 호출은 [(1) 로그인](#1-로그인)과 완전히 같습니다.** 앱 실행과 인증 완료 확인은 로그인 화면이 처리합니다.

#### 진행 순서

1. 모바일 브라우저에서 `/oauth2/authorize`를 호출합니다. (`web_login` 파라미터는 넣지 않습니다.)
2. 로그인 화면 상단의 **APP 탭**을 선택합니다. (APP 탭은 휴대폰·태블릿 등 모바일 기기에서 표시됩니다.)
3. **"모바일공무원증 App 로그인"** 버튼을 누르면 모바일 공무원증 앱이 실행됩니다.
4. 앱에서 인증을 마치고 브라우저로 돌아오면 자동으로 로그인되어 `redirect_uri`로 이동합니다.
5. 이후 과정(Token 요청, 사용자 정보 조회)은 [(1) 로그인](#1-로그인)과 같습니다.

#### 지원 환경

| 환경 | 지원 | 비고 |
|---|---|---|
| 모바일 Chrome, Safari 등 기본 브라우저 | ✅ | 권장 |
| 자사 앱 내 WebView | ⚠️ | 아래 [WebView 처리](#webview-에서-사용하는-경우)가 필요합니다 |
| 메신저 등 다른 앱의 인앱 브라우저 | ❌ | 앱 실행이 차단될 수 있습니다. 기본 브라우저로 열어 주세요 |

- 로그인 화면은 버튼을 누르면 아래 주소로 모바일 공무원증 앱을 실행합니다.
    - Android: `intent://verify_vp?...#Intent;scheme=bmc;action=kr.go.id.bmc.VERIFY_VP;end`
    - iOS: `bmc://verify_vp?...`
- 앱 실행은 사용자가 버튼을 눌러야 동작합니다. 스크립트로 자동 실행할 수 없습니다.
- iOS Safari 에서는 앱을 열지 묻는 확인 창이 표시될 수 있습니다.

#### WebView 에서 사용하는 경우

WebView 는 기본적으로 `intent://`, `bmc://` 주소를 열지 못하므로, 자사 앱에서 이 주소를 가로채 외부 앱으로 실행해야 합니다.

- Android (`WebViewClient`)

```kotlin
override fun shouldOverrideUrlLoading(view: WebView, request: WebResourceRequest): Boolean {
    val url = request.url.toString()
    if (url.startsWith("intent://") || url.startsWith("bmc://")) {
        try {
            val intent = if (url.startsWith("intent://")) {
                Intent.parseUri(url, Intent.URI_INTENT_SCHEME).apply {
                    addCategory(Intent.CATEGORY_BROWSABLE)
                    component = null
                    selector = null
                }
            } else {
                Intent(Intent.ACTION_VIEW, Uri.parse(url))
            }
            view.context.startActivity(intent)
        } catch (e: ActivityNotFoundException) {
            // 모바일 공무원증 앱 미설치 안내
        } catch (e: Exception) {
            // 잘못된 주소 등 실행 실패 처리
        }
        return true
    }
    return false
}
```

- iOS (`WKNavigationDelegate`)

```swift
func webView(_ webView: WKWebView,
             decidePolicyFor navigationAction: WKNavigationAction,
             decisionHandler: @escaping (WKNavigationActionPolicy) -> Void) {
    if let url = navigationAction.request.url, url.scheme == "bmc" {
        UIApplication.shared.open(url) { opened in
            // opened == false 이면 모바일 공무원증 앱 미설치 안내
        }
        decisionHandler(.cancel)
        return
    }
    decisionHandler(.allow)
}
```

- 앱 실행 후 브라우저(WebView)로 돌아왔을 때 같은 페이지와 세션이 유지되어야 로그인이 완료됩니다. 앱 전환 중 WebView 를 새로 만들거나 페이지를 다시 불러오지 않도록 해 주세요.

#### 확인 사항

- 앱이 열리지 않을 때
    - 모바일 Chrome/Safari 에서 직접 열어도 같은지 확인합니다. 기본 브라우저에서는 열리고 WebView 에서만 안 열리면 WebView 처리 문제입니다.
    - 모바일 공무원증 앱이 설치되어 있는지 확인합니다. 개발용 서버는 테스트용 앱, 운영용 서버는 운영 앱이 필요합니다.
    - `web_login=false`를 보내고 있지 않은지 확인합니다.
- 로그인 화면 대신 JSON 이 표시될 때
    - `web_login=false`를 제거합니다.
- `MP20004` 오류가 표시될 때
    - 로그인 화면 주소(`/login`)로 직접 접속하지 말고, 반드시 `/oauth2/authorize`로 시작합니다.

---

### (5) App to App

- 자사 모바일 앱이 WebView 없이 모바일 공무원증 앱을 직접 실행하고, 인증 완료 후 authorization code 를 받아 토큰 발급 단계로 연결하는 방식입니다.
- 모바일 브라우저에서 사용하는 경우는 [(4) Web to App](#4-web-to-app)을 참고하세요.

#### 연동 흐름

1. PKCE 값 생성
2. `/mobile/authorize` 호출
3. 응답에서 `nonce`, `qrData`, 세션 쿠키 저장
4. `qrData` 로 모바일 공무원증 앱 실행
5. `/mobile/txCheck` 를 반복 호출해서 `COMPLETE` 확인
6. `/login` 호출 시 `username=nonce`, `password=nonce` 사용
7. `/login` 응답의 JSON 에서 `code` 추출
8. `/oauth2/token` 호출 시 `code`, 원래의 `code_verifier`, 동일한 `redirect_uri`, 클라이언트 인증 정보 사용

- `/mobile/authorize`, `/mobile/txCheck`, `/login` 은 **같은 세션 쿠키**로 호출해야 합니다. 앱의 HTTP 클라이언트가 응답의 쿠키를 저장해 다음 요청에 보내도록(쿠키 저장소 사용) 구현해 주세요.
- App to App 에서는 `redirect_uri` 로 실제 이동이 일어나지 않고, `/login` 응답 JSON 으로 `code` 를 받습니다. `redirect_uri` 에는 통합관리포털에 등록한 값(앱 전용 스킴 등)을 사용합니다.

#### PKCE 값 생성

- 앱은 시작 전에 아래 값을 먼저 생성해야 합니다.

| 항목                    | 타입     | 설명                                 | 비고(예시)                        |
|-----------------------|--------|------------------------------------|-------------------------------|
| code_verifier         | string | PKCE 원본 값                          | 이후 `txCheck`, `token` 단계까지 유지 |
| code_challenge        | string | `BASE64URL(SHA256(code_verifier))` | `authorize` 요청 시 사용           |
| code_challenge_method | string | `S256`                             | 고정값                           |
| state                 | string | 랜덤 문자열                             | -                             |

#### 가. 인가 요청

- 요청 방식: `POST`
- 요청 URI: `/mobile/authorize`

##### 요청 헤더

| 항목           | 설명                                  | 비고(예시) |
|--------------|-------------------------------------|--------|
| Content-Type | `application/x-www-form-urlencoded` | 고정값    |

##### 요청 본문

| 항목                    | 타입     | 설명                  | 비고(예시) |
|-----------------------|--------|---------------------|--------|
| response_type         | string | `code`              | 고정값    |
| scope                 | string | `openid`            | 고정값    |
| client_id             | string | 지정한 client_id       | 필수     |
| redirect_uri          | string | 지정한 redirect_uri    | 필수. 통합관리포털에 등록된 값 |
| code_challenge        | string | PKCE code challenge | 필수     |
| code_challenge_method | string | `S256`              | 고정값    |
| state                 | string | 랜덤 문자열              | -      |

##### 요청 예시

```text
POST /stg/auth/mobile/authorize
Content-Type: application/x-www-form-urlencoded

response_type=code
&scope=openid
&client_id=연계서비스ID
&redirect_uri=지정한 redirect_uri
&code_challenge=E9Melhoa2OwvFrEMTJguCHaoeK1t8URWbuGJSstw-cM
&code_challenge_method=S256
&state=abc123
```

##### 응답 항목

| 항목                 | 타입     | 설명                                 | 비고(예시)        |
|--------------------|--------|------------------------------------|---------------|
| nonce              | string | 이후 로그인 요청에 사용하는 값                  | 필수 저장         |
| qrData.spDid       | string | 앱 실행용 SP DID                       | -             |
| qrData.serviceCode | string | 앱 실행용 서비스 코드(발급 받은 Service Code) | -             |
| qrData.nonce       | string | 서버가 생성한 nonce                      | 서버 응답값 그대로 사용 |
| qrData.callBackUrl | string | 검증 callback URL                    | 서버 응답값 그대로 사용 |
| qrData.encryptType | number | 암호화 타입                             | 고정값: 2        |

##### 응답 예시

```json
{
  "nonce": "988cef69d625e4db508b6b78151cabf5...",
  "qrData": {
    "spDid": "did:omn:example",
    "serviceCode": "bmc.service",
    "nonce": "988cef69d625e4db508b6b78151cabf5...",
    "callBackUrl": "환경별 서버 설정값",
    "encryptType": 2
  }
}
```

##### 후속 처리

1. 응답에서 `nonce`, `qrData`, 세션 쿠키를 저장합니다.
2. 최초에 생성한 `code_verifier`, 요청에 사용한 `redirect_uri` 도 함께 유지합니다.
3. 서버가 준 `qrData` 로 모바일 공무원증 앱을 실행합니다.
4. 인증 요청은 2분 후 만료됩니다. 만료되면 `/mobile/authorize`부터 다시 시작합니다.

##### 세션 쿠키 참고

- 응답의 `Set-Cookie` 로 받은 세션 쿠키를 이후 `/mobile/txCheck`, `/login` 요청에 그대로 보내야 합니다.

| 환경  | Context Path | Cookie Name       | Cookie Path |
|-----|--------------|-------------------|-------------|
| stg | `/stg/auth`  | `mgsaas_auth_stg` | `/stg/auth` |
| prd | `/auth`      | `mgsaas_auth`     | `/`         |

---

#### 나. 모바일 공무원증 앱 실행

- `/mobile/authorize` 응답의 `qrData` 값을 바꾸지 않고 아래 주소의 파라미터로 넣어 앱을 실행합니다.

```text
bmc://verify_vp?
  appName={자사서비스앱이름}&
  type=VERIFY&
  spDid={qrData.spDid}&
  serviceCode={qrData.serviceCode}&
  callBackUrl={qrData.callBackUrl}&
  nonce={qrData.nonce}&
  encryptType=2
```

- 파라미터 값은 **URL 인코딩해서** 넣어야 합니다. 특히 `callBackUrl`은 `:`, `/` 같은 문자가 들어 있어 인코딩하지 않으면 주소가 잘못 해석될 수 있습니다. 아래 구현 예시처럼 Android 는 `Uri.Builder`의 `appendQueryParameter`, iOS 는 `URLComponents`의 `queryItems`를 쓰면 자동으로 인코딩됩니다. 직접 문자열을 이어 붙일 때만 따로 인코딩하면 됩니다.

```text
인코딩 전: callBackUrl=https://saas.go.kr/auth/spnoneprofile/verify
인코딩 후: callBackUrl=https%3A%2F%2Fsaas.go.kr%2Fauth%2Fspnoneprofile%2Fverify
```

- `appName`은 별도로 등록하지 않아도 됩니다. 자사 서비스를 나타내는 영문 이름을 넣으면 됩니다.
- Android 는 action `kr.go.id.bmc.VERIFY_VP` 로 실행합니다. Android 11 이상에서 실행 전에 앱 설치 여부를 확인하려면(`resolveActivity` 등) `AndroidManifest.xml`에 아래 `<queries>`가 필요합니다.

```xml
<queries>
    <intent>
        <action android:name="kr.go.id.bmc.VERIFY_VP" />
        <data android:scheme="bmc" />
    </intent>
</queries>
```

- iOS 에서 `canOpenURL`로 설치 여부를 확인하려면 `Info.plist`의 `LSApplicationQueriesSchemes`에 `bmc`를 추가합니다.

##### 구현 예시

- Android (Kotlin)

```kotlin
val launcher = registerForActivityResult(ActivityResultContracts.StartActivityForResult()) { result ->
    // 모바일 공무원증 앱에서 돌아온 시점: 즉시 txCheck 를 호출합니다.
    checkTx()
}

fun launchGovernmentIdApp(qrData: QrData, appName: String) {
    val uri = Uri.Builder()
        .scheme("bmc")
        .authority("verify_vp")
        .appendQueryParameter("appName", appName)
        .appendQueryParameter("type", "VERIFY")
        .appendQueryParameter("spDid", qrData.spDid)
        .appendQueryParameter("serviceCode", qrData.serviceCode)
        .appendQueryParameter("callBackUrl", qrData.callBackUrl)
        .appendQueryParameter("nonce", qrData.nonce)
        .appendQueryParameter("encryptType", "2")
        .build()
    try {
        launcher.launch(Intent("kr.go.id.bmc.VERIFY_VP", uri))
        startTxCheckPolling()
    } catch (e: ActivityNotFoundException) {
        // 모바일 공무원증 앱 미설치 안내
    }
}
```

- iOS (Swift)

```swift
func launchGovernmentIdApp(qrData: QrData, appName: String) {
    var components = URLComponents()
    components.scheme = "bmc"
    components.host = "verify_vp"
    components.queryItems = [
        URLQueryItem(name: "appName", value: appName),
        URLQueryItem(name: "type", value: "VERIFY"),
        URLQueryItem(name: "spDid", value: qrData.spDid),
        URLQueryItem(name: "serviceCode", value: qrData.serviceCode),
        URLQueryItem(name: "callBackUrl", value: qrData.callBackUrl),
        URLQueryItem(name: "nonce", value: qrData.nonce),
        URLQueryItem(name: "encryptType", value: "2")
    ]
    guard let url = components.url else { return }

    UIApplication.shared.open(url) { opened in
        if opened {
            self.startTxCheckPolling()
        } else {
            // 모바일 공무원증 앱 미설치 안내
        }
    }
}
```

##### 앱 복귀 처리

- 인증 결과는 모바일 공무원증 앱이 서버로 직접 전달합니다. 자사 앱은 `/mobile/txCheck` 로 완료 여부만 확인합니다.
- 앱을 실행한 직후부터 `txCheck` 폴링을 시작하고, 자사 앱이 다시 화면에 돌아온 시점(Android `onResume`·Activity 결과, iOS `sceneWillEnterForeground` 등)에 한 번 더 즉시 확인하면 사용자가 기다리는 시간이 줄어듭니다.
- 앱이 백그라운드에 있는 동안 폴링이 멈출 수 있으므로, 복귀 시점 확인을 함께 구현하는 것을 권장합니다.

#### 다. 검증 요청

- 요청 방식: `POST`
- 요청 URI: `/mobile/txCheck`

##### 요청 본문

| 항목           | 타입     | 설명                          | 비고(예시) |
|--------------|--------|-----------------------------|--------|
| codeVerifier | string | 최초 생성한 `code_verifier` 원본 값 | 필수     |

##### 요청 예시

```text
POST /stg/auth/mobile/txCheck
Content-Type: application/x-www-form-urlencoded
Cookie: mgsaas_auth_stg=...

codeVerifier=dBjftJeZ4CVP-mB92K27uhbUJU1p1r_wW1gFWFOEjXk
```

##### 응답 항목

| 항목             | 타입      | 설명       | 비고(예시)                                    |
|----------------|---------|----------|-------------------------------------------|
| result         | boolean | 처리 결과    | -                                         |
| txCompleteCode | string  | 인증 상태 코드 | `WAITING`, `COMPLETE`, `TIMEOUT`, `ERROR` |

##### 응답 예시

```json
{
  "result": true,
  "txCompleteCode": "WAITING"
}
```

##### 후속 처리

- `WAITING`: 계속 폴링 (1~2초 간격 권장, 최대 2분)
- `COMPLETE`: 다음 `/login` 진행
- `TIMEOUT`: 인증 요청이 만료되었습니다. `/mobile/authorize`부터 다시 시작합니다.
- `ERROR`: 실패 처리. 세션 쿠키 누락, `codeVerifier` 불일치, 이용기관 확인 실패 등의 경우입니다.

##### 참고

- `/mobile/authorize` 응답에서 받은 세션 쿠키를 그대로 보내야 합니다.
- `codeVerifier` 는 최초 PKCE 생성 시의 원본값과 정확히 같아야 합니다.

---

#### 라. 인가 코드 (authorization code) 발급

- 요청 방식: `POST` (GET 으로 호출하면 `MP20004` 오류가 발생합니다)
- 요청 URI: `/login`

##### 요청 본문

| 항목       | 타입     | 설명      | 비고(예시)                     |
|----------|--------|---------|----------------------------|
| username | string | `nonce` | `/mobile/authorize` 응답값 사용 |
| password | string | `nonce` | `/mobile/authorize` 응답값 사용 |

##### 요청 예시

```text
POST /stg/auth/login
Content-Type: application/x-www-form-urlencoded
Cookie: mgsaas_auth_stg=...

username=988cef69d625e4db508b6b78151cabf5...
&password=988cef69d625e4db508b6b78151cabf5...
```

##### 응답 항목

| 항목   | 타입     | 설명                 | 비고(예시)           |
|------|--------|--------------------|------------------|
| code | string | authorization code | 이후 토큰 발급 단계에서 사용 |

##### 응답 예시

```json
{
  "code": "authorization_code_value"
}
```

##### 후속 처리

1. `/login` 응답의 JSON 에서 `code` 값을 추출합니다.
2. 이 값을 저장한 뒤 `/oauth2/token` 단계에 사용합니다.

##### 참고

- 여기서 사용하는 `nonce` 는 `/mobile/authorize` 응답에서 받은 값입니다.
- 요청시 세션 쿠키를 같이 보내야 합니다.
- `txCheck` 결과가 `COMPLETE`가 된 뒤에 호출해야 합니다.

---

#### 마. 토큰 발급

- 요청 방식: `POST`
- 요청 URI: `/oauth2/token`

##### 요청 본문

| 항목            | 타입     | 설명                          | 비고(예시)                                   |
|---------------|--------|-----------------------------|------------------------------------------|
| grant_type    | string | `authorization_code`        | 고정값                                      |
| client_id     | string | 지정한 client_id               | 연계서비스 ID (ex: `LKSV2099010119000196`)    |
| client_secret | string | 지정한 client_secret           | API 키                                    |
| redirect_uri  | string | 지정한 redirect_uri            | `/mobile/authorize` 요청 때와 같은 값           |
| code          | string | 발급 받은 code                  | -                                        |
| code_verifier | string | 최초 생성한 `code_verifier` 원본 값 | 필수                                       |

##### 응답 항목

| 항목            | 타입      | 설명                   | 비고(예시) |
|---------------|---------|----------------------|--------|
| access_token  | string  | API 요청 인증에 사용        | -      |
| refresh_token | string  | Access Token 갱신에 사용  | -      |
| id_token      | string  | 로그아웃 시 사용            | -      |
| scope         | string  | `openid`             | 고정값    |
| token_type    | string  | `Bearer`             | 고정값    |
| expires_in    | Integer | Access Token 유효기간(초) | `3600` |

---

#### 확인 포인트

##### 모바일 공무원증 앱이 열리지 않을 때

- 앱이 설치되어 있는지 확인합니다. 개발용 서버는 테스트용 앱, 운영용 서버는 운영 앱이 필요합니다.
- 실행 전에 설치 여부를 확인하는 경우, Android 11 이상에서 `<queries>` 설정이 있는지 확인합니다. (설정이 없으면 설치되어 있어도 미설치로 판단됩니다)
- `qrData` 값을 URL 인코딩해서 넣었는지 확인합니다.

##### `/login` 에서 `code` 가 안 나올 때

- 세션 쿠키가 계속 유지되고 있는지 확인합니다. (HTTP 클라이언트의 쿠키 저장 여부, `Secure` 쿠키이므로 `https` 사용 여부)
- `POST` 로 호출했는지 확인합니다.
- `username`, `password` 에 `nonce` 를 넣었는지 확인합니다.
- `nonce` 가 `/mobile/authorize` 응답값과 동일한지 확인합니다.
- `txCheck` 완료 후 호출했는지 확인합니다.
- `MP30005` 오류는 세션의 nonce 와 다르거나 모바일 공무원증 검증이 끝나지 않은 경우입니다.

##### 토큰 발급 단계에서 오류가 날 때

- `/login` 응답의 `code` 를 사용했는지 확인합니다.
- 최초 생성한 `code_verifier` 와 동일한 값을 사용했는지 확인합니다.
- `redirect_uri` 가 authorize 요청 때와 동일한지 확인합니다.
- client 인증 정보가 포함되어 있는지 확인합니다.

##### 사전 확인

- client_id, client_secret, redirect_uri 는 등록된 값이어야 합니다.
- 잘못된 client_id, client_secret, redirect_uri 로 요청하면 정상 동작하지 않습니다.
- App to App 흐름에서는 authorize 단계의 세션 쿠키, nonce, code_verifier 연결이 끊기지 않아야 합니다.

---

## 에러 코드

API 호출이 실패하면 아래 형식의 JSON 이 해당 HTTP 상태코드와 함께 반환됩니다. (브라우저로 접속한 경우에는 오류 화면이 표시됩니다)

```json
{
  "errorStatus": "401 UNAUTHORIZED",
  "errorCode": "MP30005",
  "errorMessage": "만료된 인증서 요청입니다 [상세 사유]"
}
```

- 상세 사유가 없으면 `errorMessage` 가 `null` 일 수 있습니다.

| 코드      | 에러 메시지                    | 상태코드 |
|---------|---------------------------|------|
| MP10001 | 시스템 장애로 통신이 원활하지 않습니다     | 500  |
| MP10002 | 잘못된 요청입니다                 | 400  |
| MP10003 | 요청하신 데이터가 없습니다            | 404  |
| MP10004 | 등록된 Client ID가 없습니다       | 404  |
| MP10005 | 등록된 ApiKey가 없습니다          | 404  |
| MP10006 | 등록된 서비스가 없습니다             | 404  |
| MP10007 | 지원하지 않는 형식입니다             | 405  |
| MP20001 | 인증되지 않았습니다                | 401  |
| MP20002 | 접근 권한이 없습니다               | 403  |
| MP20003 | 요청에 필요한 항목이나 값이 잘못되었습니다   | 400  |
| MP20004 | OAuth2 인증 흐름을 통한 접근이 아닙니다 | 401  |
| MP30001 | 잘못된 토큰 형식입니다              | 400  |
| MP30002 | 유효하지 않은 토큰입니다             | 401  |
| MP30003 | 유효하지 않은 API키입니다           | 401  |
| MP30004 | 유효하지 않은 접근입니다             | 401  |
| MP30005 | 만료된 인증서 요청입니다             | 401  |
