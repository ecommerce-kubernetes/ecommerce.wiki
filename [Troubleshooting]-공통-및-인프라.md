## 1. Spring Cloud Bus 설정 갱신시 설정값이 변경되지 않는 문제

### 증상
유저 서비스 토큰 만료 시간을 수정하여 **Spring Cloud Bus**를 이용해 설정을 최신화 하려 했으나, 설정값이 변경되지 않는 문제가 발생

### 문제 코드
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
### 문제 원인
스프링 빈의 생명주기와 `@Value`의 동작 방식 그리고 `Spring Cloud Bus`의 설정 변경 방법 동작

#### Spring Cloud Bus의 설정 변경
**Spring Cloud Bus**의 `Refresh` 이벤트는 애플리케이션을 종료하고 다시 띄우는것이 아닌 서버는 계속 동작중인 상태에서 변경된 설정 정보만 메모리에 로드하는 **Hot Reload**방식

#### 스프링 빈은 싱글톤
스프링 빈은 기본적으로 싱글톤 빈으로 생성

#### `@Value` 의 동작방식
`@Value` 애노테이션은 빈이 생성되는 시점에 설정 파일에 있는 값을 불러와 필드에 주입함.
---
즉 문제의 원인은 `Spring Cloud Bus`를 통해 설정값을 변경하더라도 애플리케이션이 재실행 되는것이 아니므로 기존의 싱글톤 빈은 그대로 유지되며 컨테이너는 동일한 빈을 그대로 사용.
그런데 `@Value` 애노테이션은 빈이 생성되는 시점에 설정 파일 값을 불러와 필드에 주입하므로, 빈이 재생성 되지 않는 한 주입된 설정값은 변경되지 않음
따라서 스프링 컨테이너는 변경된 설정 정보를 알고 있음에도 `TokenGenerator`빈을 재생성 하지 않았기 때문에 해당 빈에 변경된 설정 값이 반영되지 않은것이 문제의 원인

### 해결방법
- `@RefreshScope`를 적용해 `refresh`시점에 빈이 재생성 되도록 하는 방법
- `Environment`를 주입받아 필요한 시점에 설정 값을 직접 조회하는 방법
- `@ConfigurationProperties`를 사용해 설정 값을 객체로 바인딩하고 관리하는 방법

### 해결
`@ConfigurationProperties`를 사용해 설정값을 객체로 바인딩하여 관리하는 방법을 사용해 해당 문제를 해결함.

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
