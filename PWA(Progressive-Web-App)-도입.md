# PWA(Progressive Web App) 도입

---

## 도입 배경

* **사용자 행동 분석** 결과, 코딩존 예약 시스템의 접속 환경은 **모바일(스마트폰·태블릿)** 이 80% 이상을 차지했다.
* 학우들이 “매번 링크를 눌러 접속해야 하는 점”과 “불안정한 교내 Wi-Fi 환경에서의 느린 로딩”을 불편함으로 지적했다.
* 기존 구조는 **React 웹앱**으로, 정적 자원(HTML, JS, CSS, 이미지 등)을 서버에서 직접 내려받기 때문에
  → **매 접속 시 네트워크 의존도가 높고, 초기 로딩 지연이 발생**했다.

---

## 해결 과정

### 해결 방향

* **기술 선택 근거: PWA + Workbox 조합**

  * PWA는 기존 React SPA를 유지하면서도 **“설치 가능한 앱” 형태로 변환할 수 있는 유일한 브라우저 표준 기술**이다.
  * `Service Worker`를 통해 정적 자원을 캐싱하고, 오프라인 접근을 가능하게 하며,
    **Workbox**를 사용하면 빌드 시 자동으로 캐시 자원을 관리할 수 있다.
  * 별도의 네이티브 앱 개발 없이도 **웹 배포만으로 앱 수준의 접근성**을 제공할 수 있다.

* **실제 구현 기준:**

  * React 앱의 빌드 결과(`build/`)를 **Workbox의 `globPatterns`** 로 정적 자원 자동 등록.
  * `registerServiceWorker.js`를 통해 **서비스워커를 브라우저에 등록**하고, 배포 환경에서는 자동 활성화.
  * `manifest.json`으로 앱 이름, 아이콘, 표시 모드(`standalone`), 색상, 시작 URL을 지정해 **홈 화면 설치 지원**.
  * `skipWaiting` 메시지 수신 시 새 서비스워커를 즉시 활성화하여 **버전 동기화 문제**를 해결.

---

## 구현 요약 (코드 기반)

* **Service Worker 등록**

  ```js
  // registerServiceWorker.js
  navigator.serviceWorker.register(`${process.env.PUBLIC_URL}/service-worker.js`);
  ```

  → 앱 최초 실행 시 브라우저에 서비스워커 등록.

* **Workbox 기반 자동 캐싱**

  ```js
  // build/service-worker.js
  workbox_precaching_precacheAndRoute([
    { url: "index.html", revision: "..." },
    { url: "static/js/main.js", revision: "..." },
    { url: "static/css/main.css", revision: "..." },
    ...
  ]);
  ```

  → HTML, JS, CSS, 이미지 등을 자동 사전 캐싱(precache)하여, 네트워크 장애 시에도 화면 로드 가능.

* **Manifest 구성**

  ```json
  {
    "name": "AdvICE",
    "short_name": "AdvICE",
    "display": "standalone",
    "start_url": "/?source=pwa",
    "theme_color": "#002D56",
    "background_color": "#ffffff",
    "icons": [
      { "src": "icons/icon-192x192.png", "sizes": "192x192" },
      { "src": "icons/icon-512x512.png", "sizes": "512x512" }
    ]
  }
  ```

  → 홈 화면에 아이콘 설치, Splash 화면 및 색상 테마 지정.

---

## 통신 흐름 (Mermaid Live)

```mermaid
sequenceDiagram
    autonumber
    participant U as 사용자(브라우저)
    participant App as React App
    participant Reg as registerServiceWorker.js
    participant SW as service-worker.js
    participant M as manifest.json
    participant Cache as Cache Storage

    U->>App: 코딩존 예약 서비스 접속
    App->>Reg: 서비스워커 등록 스크립트 실행
    Reg->>SW: navigator.serviceWorker.register(swUrl)
    SW->>Cache: precacheAndRoute()로 정적 자원 사전 캐싱
    SW-->>Reg: onupdatefound → onstatechange (상태 변경 감지)
    U->>M: manifest.json 요청
    M-->>U: 앱 이름/아이콘/테마 색상 전달
    U->>Cache: HTML, JS, CSS, 이미지 요청
    Cache-->>U: 캐시된 자원 반환 (오프라인 시에도 표시)
```

---

## 결과

* 최초 접속 이후에는 **정적 자원들이 캐시에 저장되어 재방문 속도 개선.**
* 네트워크가 불안정하거나 오프라인이어도 **기본 UI는 정상 표시.**
* 모바일 홈 화면에 “AdvICE” 아이콘을 추가해 **앱처럼 전체화면 실행 가능.**
* 사용자는 **주소 입력 없이 즉시 접근 가능한 환경**을 경험.




