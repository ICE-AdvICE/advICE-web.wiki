<h1 data-pm-slice="1 1 []"><span>로그인 응답 및 처리 방식 개선</span></h1><h2><span>기존 응답 (Before)</span></h2><pre><code><span>{
    "code": "SU",
    "message": "Success.",
    "token": "eyJhbGciOiJIUzI1NiJ9...",
    "expirationTime": 3600
}</span></code></pre><h3><span>기존 코드 (</span><code><span>signInResponse</span></code><span>)에서 처리 방식</span></h3><pre><code><span>const signInResponse = (responseBody) =&gt; {
  const { code, token, expirationTime } = responseBody;

  if (code === 'SU' &amp;&amp; token &amp;&amp; expirationTime) {
    const now = new Date().getTime();
    const expires = new Date(now + expirationTime * 1000);

    // 액세스 토큰을 쿠키에 저장
    setCookie('accessToken', token, { expires, path: '/' });

    onLogin(true);
    window.location.reload();
  }
};</span></code></pre><div><hr></div><h2><span>기존 코드 문제점</span></h2><ol data-spread="true" start="1"><li><p><span><strong>리프레시 토큰 없음 → 토큰 갱신 불가</strong></span></p><ul data-spread="false"><li><p><span>기존 응답에는 </span><code><span>token</span></code><span> (액세스 토큰)만 존재하여 일정 시간이 지나면 로그인 만료됨.</span></p></li><li><p><code><span>refreshToken</span></code><span>이 없으므로 사용자가 다시 로그인해야 함.</span></p></li></ul></li><li><p><span><strong>네이밍 불명확</strong></span></p><ul data-spread="false"><li><p><code><span>token</span></code><span>이라는 필드명은 </span><code><span>accessToken</span></code><span>인지 </span><code><span>refreshToken</span></code><span>인지 구분하기 어려움.</span></p></li></ul></li></ol><div><hr></div><h2><span>수정된 응답 (After)</span></h2><pre><code><span>{
    "code": "SU",
    "message": "Success.",
    "accessToken": "eyJhbGciOiJIUzI1NiJ9...",
    "refreshToken": "67743a8e-b6e5-4a04-829a-dd0ddd669749",
    "expirationTime": 3600
}</span></code></pre><h3><span>수정된 코드 (</span><code><span>handleSignInResponse</span></code><span>)</span></h3><pre><code><span>const handleSignInResponse = (responseBody) =&gt; {
  if (!responseBody) {
    console.error('서버 응답 없음');
    alert('네트워크 오류입니다.');
    setError(true);
    onLogin(false);
    return;
  }

  const { code, accessToken, refreshToken, expirationTime } = responseBody;

  if (code === 'SU' &amp;&amp; accessToken &amp;&amp; refreshToken &amp;&amp; expirationTime) {
    const expires = new Date(Date.now() + expirationTime * 1000);

    // 액세스 토큰을 쿠키에 저장
    setCookie('accessToken', accessToken, { expires, path: '/' });

    // 리프레시 토큰을 저장 (httpOnly 쿠키로 저장해야 함, 여기서는 가정)
    setCookie('refreshToken', refreshToken, { path: '/' });

    onLogin(true);
    window.location.reload();
  } else {
    setError(true);
    const messages = {
      DBE: '데이터베이스 오류입니다.',
      SF: '로그인 실패입니다. 이메일 또는 비밀번호를 확인해주세요.',
      VF: '로그인 실패입니다.',
    };
    alert(messages[code] || '네트워크 오류입니다.');
  }
};</span></code></pre><div><hr></div><h2><span>코드 변경 요약 및 이유</span></h2>
변경 사항 | 기존 | 수정 후 | 이유
-- | -- | -- | --
토큰 관리 | token 하나만 있음 | accessToken, refreshToken 분리 | 토큰 갱신을 위해 리프레시 토큰 필요
쿠키 저장 | accessToken만 저장 | accessToken과 refreshToken 둘 다 저장 | 장기적인 인증을 위해 리프레시 토큰 필요
만료 시간 (expirationTime) | token의 유효 시간만 사용 | accessToken의 만료 시간 사용 | refreshToken이 있으므로, accessToken이 만료되면 자동 갱신 가능
네이밍 | token (모호함) | accessToken, refreshToken (명확함) | 어떤 토큰인지 명확하게 구분 가능
토큰 갱신 가능 여부 | ❌ 불가능 | ✅ 가능 | refreshToken을 이용해 새 accessToken 발급 가능

<div><hr></div><h2><span>결론</span></h2><ul data-spread="false"><li><p><span>기존 로그인 응답 및 처리는 </span><span><strong>리프레시 토큰이 없어 일정 시간이 지나면 사용자가 다시 로그인해야 하는 문제</strong></span><span>가 있었음</span></p></li><li><p><span>이를 개선하기 위해 </span><code><span>accessToken</span></code><span>과 </span><code><span>refreshToken</span></code><span>을 분리하여 토큰을 관리하고, 자동으로 갱신할 수 있도록 변경</span></p></li><li><p><span>네이밍을 명확하게 하고, 응답 처리 로직에서 발생할 수 있는 오류 메시지를 추가하여 </span><span><strong>사용자 경험을 향상</strong></span></p></li></ul><div><hr></div><p><span>✅ </span><span><strong>이제 사용자는 더 안정적인 로그인 환경을 이용할 수 있음.</strong></span></p>