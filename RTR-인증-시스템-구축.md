## **⚠️ 문제 상황**

사용자로부터 **재로그인 빈도가 높아 불편하다**는 피드백(VOC)을 다수 접수함. 특히, **토큰이 자주 만료되어 로그인이 반복적으로 필요**하다는 문제가 발생

## 🕵️ **원인 분석**

- **Access Token 만료 주기가 짧음**: 보안 강화를 위해 만료 시간을 1시간이라는 짧은 시간으로 설정했으나, 사용자 경험이 저하됨
    - 토큰 유효 시간을 늘리고자 하니, Access Token이 탈취될 경우 장시간 동안 보안 위협에 놓여진다.
    - Refresh Token을 도입 부각
- **Refresh Token 미활용**: 기존 시스템에서는 Access Token 만료 시, 매번 로그인 페이지로 이동하도록 설계됨
- **인증 시스템 최적화 부족**: 사용자 활동 여부와 관계없이 일괄적으로 토큰을 만료시키는 정책이 적용됨

## **✅ 해결 방법**

**Refresh Token을 활용한 인증 유지 연장**

- Access Token 만료 시, Refresh Token을 사용하여 자동으로 새로운 Access Token을 발급
- 이를 통해 사용자는 별도의 로그인 절차 없이 인증 상태를 유지 가능

**Refresh Token Rotation(RTR) 방식 적용**

- Refresh Token을 한 번 사용할 때마다 새로운 Refresh Token을 발급하여 보안 강화
- 도난 방지를 위해 기존 Refresh Token을 즉시 폐기

**토큰 유효성 검증 최적화**

- **활동 감지 기반 토큰 갱신**: 사용자의 활동 여부에 따라 Access Token 만료 시간을 연장하는 방식 적용
- **세션 유지 전략 변경**: 기존 1시간 단위 일괄 만료 정책을 **Sliding Expiration(사용자 활동 시 갱신) 방식**으로 개선.

**RT를 JSON Body로 전달하지 않고 Cookie로 전달**

- Refresh Token은 재로그인을 위해 유효기간을 길게 설정한 토큰.
- 이러한 RT는 긴 만료 기간을 갖기에 서버-클라의 전달 간에 안정성이 요구.
- Cookie를 이용한 전달로 결정
    - Secure & HttpOnly
    - SameSite=Strict
    - Domain

## 🎯 **적용 결과**

- **UX** 개선 및 **사용자 불편 감소**
- **보안 강화** (Redis TTL, 로그아웃 시 RT 삭제)
- **Refresh Token** 탈취 방지 (RTR 적용)

# 로그인 시 AT & RT 반환으로 리팩토링 과정

---

**JwtToken VO 객체 생성**

```java
public record JwtToken(
	String accessToken,
	String refreshToken
) {}
```

- AT와 RT를 관리하기 위한 값 객체 생성

### Redis 연결을 위한 세팅

**RedisConfig 설정**

```java
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.data.redis.connection.RedisConnectionFactory;
import org.springframework.data.redis.core.StringRedisTemplate;
import org.springframework.data.redis.core.RedisTemplate;

@Configuration
public class RedisConfig {

	@Bean
	public RedisTemplate<String, String> redisTemplate(RedisConnectionFactory connectionFactory) {
		RedisTemplate<String, String> template = new RedisTemplate<>();
		template.setConnectionFactory(connectionFactory);
		return template;
	}

	@Bean
	public StringRedisTemplate stringRedisTemplate(RedisConnectionFactory connectionFactory) {
		return new StringRedisTemplate(connectionFactory);
	}
}
```

- RefreshTokenService에서 의존성 주입으로 사용하기 위해 Bean 등록

**Refresh Token 관리를 위한 Service 작성**

```java
import java.time.Duration;
import org.springframework.stereotype.Service;
import lombok.RequiredArgsConstructor;
import org.springframework.data.redis.core.StringRedisTemplate;

@Service
@RequiredArgsConstructor
public class RefreshTokenService {
	private final StringRedisTemplate redisTemplate;
	private static final String REFRESH_TOKEN_PREFIX = "RT:";
	private static final Duration REFRESH_TOKEN_VALIDITY = Duration.ofDays(7);

	public void storeRefreshToken(String email, String refreshToken) {
		redisTemplate.opsForValue().set(REFRESH_TOKEN_PREFIX + email, refreshToken, REFRESH_TOKEN_VALIDITY);
	}

	public String getRefreshToken(String email) {
		return redisTemplate.opsForValue().get(REFRESH_TOKEN_PREFIX + email);
	}

	public void deleteRefreshToken(String email) {
		redisTemplate.delete(REFRESH_TOKEN_PREFIX + email);
	}
}
```

- Token이 생성 될 경우에 레디스에 저장, 삭제할 수 있는 Service 구현
- Redis에서 Refresh Token의 TTL을 설정하여 자동 삭제되도록 구성, 불필요한 토큰을 줄임.

**JWT Token Provider에서 AT & RT 발급**

```java
    public JwtToken create(String email) {

        Date expiredDate = Date.from(Instant.now().plus(1, ChronoUnit.HOURS));

        String accessToken = Jwts.builder()
                .signWith(key)
                .setSubject(email)
                .setIssuedAt(new Date())
                .setExpiration(expiredDate)
                .compact();

        String refreshToken = UUID.randomUUID().toString();

        return new JwtToken(accessToken, refreshToken);
    }
```

- AccessToken은 Email과 만료 기간의 정보를 갖고있는 JWT로 반환
- RefreshToken은 단순 문자열로 반환

**로그인 할 경우에 RT 레디스에 저장**

```java
@Override
public ResponseEntity<? super SignInResponseDto> signIn(SignInRequestDto dto) {
    try{
				...검증 로직

        JwtToken jwtToken = jwtProvider.create(email);
        // 레디스에 RT 저장
        refreshTokenService.storeRefreshToken(email, jwtToken.refreshToken());

        return SignInResponseDto.success(jwtToken);
    } catch(Exception exception){
        ...
    }
}
```

- RT는 Redis에서 TTL을 이용하여 유효 기간을 관리
- 랜덤 문자열로 이루어진 RT를 제공하고 레디스에 저장

### **이전 상황: AT만 반환할 경우**
<img width="1293" alt="image (5)" src="https://github.com/user-attachments/assets/db6c4b07-cb84-4dc4-9949-10ef06df9960" />


### **리팩토링 이후: AT와 RT 반환**
<img width="1064" alt="image (6)" src="https://github.com/user-attachments/assets/e78e97c7-9b9c-4710-8b6e-0b21a5ea4f6b" />
<img width="1289" alt="image (7)" src="https://github.com/user-attachments/assets/aebbfe56-0125-405d-92aa-76689eb71961" />


## 만료된 AT일 경우 AT & RT 재발급 구현 과정

---

### **⚠️ 문제상황**

- 기존 `JwtAuthenticationFilter`에서는 **Access Token이 만료되면 모든 API 요청에서 `401 Unauthorized`를 반환**
- 하지만 **Refresh Token API(`/api/v1/auth/refresh`)에서는 만료된 Access Token에서도 email을 사용해야 함**
- `SecurityContextHolder`에 email이 저장되지 않으므로 `@AuthenticationPrincipal`에서 email을 가져올 수 없음

### **✅ 해결 방법**

- **Refresh Token API 요청인 경우에는 Access Token이 만료되었어도 `SecurityContextHolder`에 email을 저장하도록 수정**
- **다른 API에서는 기존 로직을 유지하여 Access Token이 만료되면 `401 Unauthorized` 반환**

**refresh API 호출 시 email을 @AuthenticationPrincipal로 파싱해 오는 로직을 사용하기에 만료된 토큰이라도 email 파싱**

```java
@Override
protected void doFilterInternal(HttpServletRequest request, HttpServletResponse response, FilterChain filterChain)
    throws ServletException, IOException {
    try {
        String token = parseBearerToken(request); // parseBearerToken()을 통해 인증된 토큰을 받음.
        String requestURI = request.getRequestURI();
        boolean isRefreshTokenRequest = "/api/v1/auth/refresh".equals(requestURI); // Refresh Token API 여부 체크

        if (token != null) {
            String email = jwtProvider.extractEmail(token); // Access Token에서 email 추출
            boolean isValid = jwtProvider.validate(token) != null; // Access Token이 유효한지 확인

            if (isValid) {
            
                ///...다른 API 요청
                
            } else if (isRefreshTokenRequest) {
                // Refresh Token API 요청이면 만료된 Access Token에서도 email 저장
                AbstractAuthenticationToken authenticationToken =
                    new UsernamePasswordAuthenticationToken(email, null, List.of()); // 권한 없이 email만 SecurityContext에 저장
                authenticationToken.setDetails(new WebAuthenticationDetailsSource().buildDetails(request));

                SecurityContext securityContext = SecurityContextHolder.createEmptyContext();
                securityContext.setAuthentication(authenticationToken);
                SecurityContextHolder.setContext(securityContext);
            } else {
            
                // 다른 API 요청에서는 401 반환
                
            }
        }
    } catch (Exception exception) {
        exception.printStackTrace();
    }

    filterChain.doFilter(request, response);
}

```

- **refresh API에 한해 @AuthenticationPrincipal 파싱할 경우 email 추출 가능**
- 추출된 email을 토대로 HTTP 요청 메세지의 refresh 토큰과 Redis의 refresh 토큰 비교 가능

### 만료된 AT라는 응답을 받을 경우
<img width="1287" alt="image (8)" src="https://github.com/user-attachments/assets/318c5abf-7374-405c-b77b-206fbb6ea1ec" />


### → AT와 RT 재발급
<img width="1293" alt="image (9)" src="https://github.com/user-attachments/assets/36fa9cab-4b6b-4718-ba1e-5d8777f921bd" />


## 로그아웃 할 경우

---

### **⚠️** 문제상황

- 레디스에 RT는 저장되어있기에 **탈취한** AT와 RT로 **지속적인 재발급**이 가능

### ✅ 해결 방법

- 사용자가 로그아웃을 할 경우 레디스에 저장된 RT를 삭제하여 탈취된 RT를 무효화

```java
@Override
public ResponseEntity<? super LogoutResponseDto> logout(String email) {
    try {
        refreshTokenService.deleteRefreshToken(email);
        return LogoutResponseDto.success();
    } catch(Exception exception){
				...
    }
}
```

- 레디스에 저장된 RT를 삭제
- 유출된 AT와 RT로 재발급 방지
    
    

### 로그아웃
<img width="1290" alt="image (10)" src="https://github.com/user-attachments/assets/622a8acb-a661-441a-b6ed-a85fd426f2e8" />

## HTTP Body로 RT를 전달하는 문제

---

### **⚠️** 문제상황

- JSON 바디에 Refresh Token(RT)을 포함하면 보안적으로 여러 가지 취약점이 발생 가능.
- Cross-Site Scripting 혹은 Cross-Site Request Forgery의 위험성에 노출 될 수 있다.
- RT는 긴 만료 기간을 갖기에 유출될 경우 AT보다 위험성이 크다.

### ✅ 해결 방법

- 쿠키를 사용하여 Refresh Token을 전달.
    - Secure & HttpOnly
    - SameSite=Strict
    - Domain

Cookie를 이용한 전달로 수정

```java
ResponseCookie refreshTokenCookie = ResponseCookie.from("refresh_token", dto.getRefreshToken())
    .httpOnly(true)   // JavaScript에서 접근 불가 (XSS 방어)
    .secure(false)     // 배포 시 true로 변경 예정, HTTPS 환경에서만 사용 가능
    .sameSite("Strict") // CSRF 방어
    .path("api/v1/auth/refresh") // 특정 경로에서만 접근 가능
    .maxAge(Duration.ofDays(7)) // 7일간 유지
    .build();
response.addHeader(HttpHeaders.SET_COOKIE, refreshTokenCookie.toString());
```
