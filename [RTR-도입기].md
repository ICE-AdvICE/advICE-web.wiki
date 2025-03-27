# 🔐 JWT 기반 인증 시스템 리팩토링: Refresh Token Rotation(RTR) 도입기

JWT 기반 인증 시스템에서 발생하는 만료 이슈와 사용자 경험 문제를 해결하기 위해  
**Refresh Token Rotation(RTR)** 구조를 도입했습니다.  
이 문서는 그 과정을 단계별로 정리한 기록입니다.

---

## ⚠️ 문제 상황: 자동 로그아웃, 짧은 세션, UX 악화

기존 로그인 방식에서는 `accessToken`만을 발급받고, 이를 저장해서 인증에 사용했습니다.  
하지만 이 방식에는 **명확한 한계**가 있었습니다.

### 🧨 대표적인 문제들

- accessToken은 만료 시간이 짧음 (보안상 이유)
- 만료되면 **다시 로그인해야 하는 불편** 발생
- 사용자는 갑자기 로그아웃된 느낌을 받음
- 로그인 유지 상태를 프론트에서 제대로 확인할 수 없음

> 특히 브라우저 새로고침 후, accessToken이 만료되어 `"ATE"` 응답을 받고 나서야 로그아웃된 걸 인지하게 됩니다.

---

## 💡 해결책: Refresh Token 기반 구조 (RTR)

이를 해결하기 위해 `refreshToken`을 도입하고, accessToken이 만료되었을 때  
**자동으로 refreshToken을 이용해 새로운 토큰을 재발급받는 구조**로 전환했습니다.

이 구조를 **Refresh Token Rotation(RTR)** 이라고 부릅니다.

RTR의 핵심은 다음과 같습니다:

- **accessToken**: 유효시간 짧음, 모든 요청 시 Authorization 헤더에 사용
- **refreshToken**: 유효시간 김, 자동 재발급 요청에 사용, 쿠키로 안전하게 관리
- **재발급 시 refreshToken도 함께 회전(Rotation)** → 보안성 강화

---

## 🍪 왜 쿠키에 저장했는가?

refreshToken을 저장하는 위치는 인증 시스템 설계에서 매우 중요한 요소입니다.

### 비교: 저장 방식별 장단점

| 저장 위치         | 장점                                               | 단점                                         |
|------------------|----------------------------------------------------|---------------------------------------------|
| `localStorage`   | 간단하고 사용 쉬움                                 | XSS에 취약, refreshToken 노출 위험          |
| `sessionStorage` | 탭 단위 격리, 새로고침 가능                        | 브라우저나 탭 종료 시 초기화                |
| **`HttpOnly Cookie` (선택)** | 자동 전송, JS 접근 불가(XSS 방어), 서버 친화적 | 쿠키 설정이 복잡, CSRF 대비 필요           |

### 선택 이유

> 우리는 **HttpOnly 쿠키 방식**을 선택했습니다.

- 자바스크립트에서 접근이 불가능하기 때문에 refreshToken 탈취 가능성이 낮음
- axios 요청 시 자동으로 쿠키 전송 (`withCredentials: true`)
- refreshToken을 직접 다루지 않아도 되므로 로직이 단순화됨

결과적으로 **보안성과 유지 편의성**을 모두 만족시키는 선택이었습니다.

---

## 📦 전체 구조 요약

```text
[로그인 시]
 - accessToken → 응답 본문
 - refreshToken → Set-Cookie (HttpOnly)

[요청 시]
 - accessToken → Authorization 헤더
 - refreshToken → 자동 쿠키 전송

[accessToken 만료 시]
 - ATE 응답 → refresh API 호출
 - 새로운 accessToken과 refreshToken 회전 발급

```

## ✅ 목표

- accessToken 만료 시 자동 갱신 처리
- refreshToken을 안전하게 관리
- 진짜 로그아웃이란 무엇인가에 대한 고민
- 쿠키 기반 보안 처리 & 세션 유지

---

## 1️⃣ 로그인 응답 구조 개선

### 기존 응답 구조

```json
{
  "code": "SU",
  "message": "Success.",
  "token": "eyJhbGciOiJIUzI1NiJ9...",
  "expirationTime": 3600
}
```

- accessToken만 존재
- 만료 시 자동 로그아웃 → 사용자 불편

### 개선된 응답 구조

#### 📦 응답 본문

```json
{
  "code": "SU",
  "message": "Success.",
  "accessToken": "eyJhbGciOiJIUzI1NiJ9...",
  "expirationTime": 3600
}
```

#### 🍪 응답 헤더

```
Set-Cookie: refresh_token=ad60ae5c-f821-...; HttpOnly; Secure;
```

### 로그인 처리 코드

```ts
export const signInRequest = async (requestBody, setCookie) => {
  const response = await axios.post(SIGN_IN_URL(), requestBody, {
    withCredentials: true,
    headers: { "Content-Type": "application/json" },
  });

  const accessToken = response.data.accessToken;
  const refreshToken = response.headers['refresh-token'];

  setCookie('accessToken', accessToken, {
    path: '/',
    expires: new Date(Date.now() + 3600 * 1000),
  });

  if (refreshToken) {
    setCookie('refreshToken', refreshToken, {
      path: '/',
      httpOnly: true,
      secure: true,
    });
  }

  return { data: response.data, headers: response.headers };
};
```

### 왜 쿠키에 저장했는가?

- `HttpOnly` 쿠키는 JS에서 접근 불가 → **XSS 방지**
- 요청마다 자동 전송됨 → `axios` + `withCredentials` 사용
- 보안성과 유지 편의성을 동시에 확보

---

## 2️⃣ Access Token 자동 재발급 처리

### 만료된 토큰 응답 (code: `"ATE"`)

```json
{
  "code": "ATE",
  "message": "Access Token Expired"
}
```

### 재발급 요청 방식

- POST `/api/v1/auth/refresh`
- 헤더: `Authorization: Bearer <accessToken>`
- 쿠키: `refresh_token`

### 성공 응답

```json
{
  "code": "SU",
  "message": "Success.",
  "accessToken": "new.jwt.access.token...",
  "expirationTime": 3600
}
```

#### 📦 응답 헤더

```
Set-Cookie: refresh_token=new-refresh-token...; HttpOnly; Secure;
```

### 재발급 처리 코드

```ts
let isRefreshing = false;
let refreshSubscribers = [];

export const refreshTokenRequest = async (setCookie, accessToken, navigate) => {
  if (isRefreshing) {
    return new Promise((resolve) => {
      refreshSubscribers.push((newToken) => resolve({ accessToken: newToken }));
    });
  }

  isRefreshing = true;
  try {
    const response = await axios.post(
      REFRESH_TOKEN_URL(),
      {},
      {
        headers: { Authorization: `Bearer ${accessToken}` },
        withCredentials: true,
      }
    );

    if (response?.data?.code === "SU") {
      const newAccessToken = response.data.accessToken;
      const newRefreshToken = response.headers['refresh-token'];

      setCookie('accessToken', newAccessToken, {
        path: '/',
        expires: new Date(Date.now() + 3600 * 1000),
      });

      if (newRefreshToken) {
        setCookie('refreshToken', newRefreshToken, {
          path: '/',
          httpOnly: true,
          secure: true,
        });
      }

      refreshSubscribers.forEach((callback) => callback(newAccessToken));
      refreshSubscribers = [];

      return { accessToken: newAccessToken };
    }
  } catch (error) {
    navigate('/');
    return null;
  } finally {
    isRefreshing = false;
  }
};
```

---

## 3️⃣ 로그아웃 로직 개선

### 기존 로그아웃

```ts
setCookie('accessToken', '', { path: '/', expires: new Date(0) });
setCookie('refreshToken', '', { path: '/', expires: new Date(0) });
navigate('/');
```

- 쿠키만 지움 → 서버에선 여전히 refreshToken 살아있음

### 개선된 로그아웃 흐름

- DELETE `/api/v1/auth/sign-out`
- accessToken + 쿠키(refreshToken) 함께 전송
- 서버에서 refreshToken 폐기
- 실패 시 refresh 후 재시도

### 개선 코드

```ts
export const logoutRequest = async (accessToken, setCookie, navigate) => {
  try {
    const response = await axios.delete(LOGOUT_URL(), {
      headers: { Authorization: `Bearer ${accessToken}` },
      withCredentials: true,
    });

    return response.data;
  } catch (error) {
    if (error.response?.status === 401 || error.response?.data?.code === "ATE") {
      const newToken = await refreshTokenRequest(setCookie, accessToken, navigate);
      if (newToken?.accessToken) {
        return logoutRequest(newToken.accessToken, setCookie, navigate);
      } else {
        setCookie('accessToken', '', { path: '/', expires: new Date(0) });
        setCookie('refreshToken', '', { path: '/', expires: new Date(0) });
        navigate('/');
        return { code: "RF_FAIL", message: "Token refresh failed, user logged out." };
      }
    }

    return error.response?.data || { code: "UN", message: "Unexpected error occurred." };
  }
};
```

---

## ✍️ 정리하며

이 프로젝트를 통해 다음과 같은 인증 흐름을 완성했습니다:

1. 로그인 시 accessToken + refreshToken 분리 저장
2. accessToken 만료 시 자동 재발급 처리
3. 로그아웃 시 refreshToken 폐기 및 쿠키 정리

---

## 📌 남은 과제

- **브라우저를 닫거나 일정 시간 후에 쿠키가 사라짐**  
  → 원인 파악해야할 필요가 있음

### 해결 방향

- `session-only` 쿠키 전환 (expires 생략)
- 서버 측 세션 타이머 운영 고려

---

## 📂 기타

- 작성자: 박준서  
- GitHub: [[@Debuging-JunSeoPark](https://github.com/Debuging-JunSeoPark)](https://github.com/Debuging-JunSeoPark)  
- 블로그: [[juncci.tistory.com](https://juncci.tistory.com/)](https://juncci.tistory.com)

```
