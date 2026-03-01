# Spring Cloud Bus 설정 갱신시 `@Value` 값 미적용 문제 해결

> **요약 **
> - **문제:** Spring Cloud Bus를 통해 설정(yml)을 갱신해도 `@Value`로 주입받은 값이 업데이트되지 않음.
> - **원인:** Spring Bean은 싱글톤이라 최초 생성 시 한 번만 `@Value`를 주입하기 때문 (Hot Reload 시 빈 재생성 안 됨).
> - **해결:** `@RefreshScope` 대신, 설정값을 객체로 바인딩하고 자동 갱신을 지원하는 `@ConfigurationProperties`로 구조를 리팩토링함.
 
---

### 증상
유저 서비스 토큰 만료 시간을 수정하여 **Spring Cloud Bus**를 이용해 설정을 최신화 하려 했으나, `TokenGenerator` 내의 `@Value` 변수들이 갱신된 값을 읽어오지 못하는 문제가 발생.

### 원인
스프링 빈의 생명주기와 `@Value`의 동작 방식 충돌
1. **Spring Cloud Bus의 동작:** `Refresh` 이벤트는 애플리케이션을 재시작 하는 것이 아니라, 서버가 띄워진 상태에서 설정 정보만 메모리에 로드하는 **Hot Reload** 방식임.
2. **싱글톤과 `@Value`의 한계:** 스프링 빈은 기본적으로 싱글톤으로 생성됨. `@Value`는 빈이 생성되는 시점에 딱 한번 설정값을 주입함.
3. **결론:** 컨테이너는 변경된 설정 정보를 인지했으나 `TokenGenerator`빈 자체가 재생성되지 않았기 때문에 기존에 주입된 설정값이 그대로 남아있음.

### 해결방안
1. **`@RefreshScope` 적용:** `Refresh` 시점에 해당 빈을 재생성하게 함
2. **`Environment` 객체 직접 주입:** 필요한 시점에 `env.getProperty()`로 조회
3. **`@ConfigurationProperties` 사용:** 설정값을 별도의 프로퍼티 객체로 바인딩 하여 관리

> `@ConfigurationProperties`는 기본적으로 갱신 이벤트를 수신하여 값을 업데이트하고 설정과 비지니스 로직을 분리할 수 있으므로 최종 사용 결정

### 코드 
<details>
<summary><b>1. 문제 발생 코드 </b></summary>

```java
@Component
@RequiredArgsConstructor
@Slf4j
public class TokenGenerator {

    @Value("${token.expiration_time}")
    private long ACCESS_TOKEN_EXPIRATION;
    @Value("${token.refresh_expiration_time}")
    private long REFRESH_TOKEN_EXPIRATION;
    @Value("${token.secret}")
    private String keyString;

    private SecretKey secretKey;

    public TokenData generateTokenData(Long userId, Role role) {
        Date now = new Date();
        String accessToken = genAccessToken(userId, role, now);
        String refreshToken = genRefreshToken(userId, now);
        return TokenData.of(accessToken, refreshToken);
    }

    private String genAccessToken(Long userId, Role role, Date date){
        return Jwts.builder()
                .subject(String.valueOf(userId))
                .claim("role", role.name())
                .claim("type", "ACCESS")
                .issuedAt(date)
                .expiration(new Date(date.getTime() + ACCESS_TOKEN_EXPIRATION))
                .signWith(secretKey)
                .compact();
    }

    private String genRefreshToken(Long userId, Date date) {
        return Jwts.builder()
                .subject(String.valueOf(userId))
                .claim("type", "REFRESH")
                .issuedAt(date)
                .expiration(new Date(date.getTime() + REFRESH_TOKEN_EXPIRATION))
                .signWith(secretKey)
                .compact();
    }
}
```

</details>

<details>
<summary><b>2. 수정된 코드</b></summary>

- TokenProperties
```java
@Getter
@Setter
@Configuration
@ConfigurationProperties(prefix = "token")
public class TokenProperties {
    private long expirationTime;
    private long refreshExpirationTime;
    private String secret;
}
```

- TokenGenerator
```java
@Component
@RequiredArgsConstructor
@Slf4j
public class TokenGenerator {

    private final TokenProperties tokenProperties;

    public TokenData generateTokenData(Long userId, Role role) {
        Date now = new Date();
        String accessToken = genAccessToken(userId, role, now);
        String refreshToken = genRefreshToken(userId, now);
        return TokenData.of(accessToken, refreshToken);
    }

    private SecretKey getSecretKey() {
        return Keys.hmacShaKeyFor(tokenProperties.getSecret().getBytes(StandardCharsets.UTF_8));
    }

    private String genAccessToken(Long userId, Role role, Date date){
        return Jwts.builder()
                .subject(String.valueOf(userId))
                .claim("role", role.name())
                .claim("type", "ACCESS")
                .issuedAt(date)
                .expiration(new Date(date.getTime() + tokenProperties.getExpirationTime()))
                .signWith(getSecretKey())
                .compact();
    }

    private String genRefreshToken(Long userId, Date date) {
        return Jwts.builder()
                .subject(String.valueOf(userId))
                .claim("type", "REFRESH")
                .issuedAt(date)
                .expiration(new Date(date.getTime() + tokenProperties.getRefreshExpirationTime()))
                .signWith(getSecretKey())
                .compact();
    }
}
```
</details>