# Spring Cloud Bus 설정 갱신시 `@Value` 값 미적용 문제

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

---

# Docker 기반 Jenkins에서 TestContainers 테스트 실패 문제

> **요약 **
> - **문제:** Jenkins 파이프라인 빌드중 TestContainers 에 관련된 문제로 인해 테스트가 실패.
> - **원인:** Jenkins가 Docker 컨테이너 내부에서 실행되는 구조로 인해, Ryuk 컨테이너 초기화 과정에서 문제가 발생하였으며, Testcontainers가 `HostPortWaitStrategy`를 통해 Redis 컨테이너의 호스트 포트에 접근하는 과정에서 네트워크 제약으로 인해 정상적인 연결이 이루어지지 않음
> - **해결:** `Ryuk` 컨테이너 비활성화와 Jenkins의 Docker Pipeline 플러그인을 사용하여 파이프라인 내에서 빌드와 테스트 단계에서만 일회용으로 컨테이너를 동적으로 띄우도록 설정하여 문제를 해결.

## 1. 첫번째 문제: RyukResourceReaper 실패
애플리케이션 Jenkins 파이프라인 빌드중 **TestContainers** 초기화 단계에서 `RyukResourceReaper` 관련 예외가 발생하여 테스트가 실패됨

### 문제 원인
**TestContainers**는 테스트중 실행된 컨테이너를 정리하기 위해 `Ryuk`라는 보조 컨테이너를 실행한다
현재 **Jenkins**는 **Docker** 컨테이너를 통해 실행되고 있는데 `Ryuk`가 **Docker 소켓**을 제어하려는 과정에서 권한 문제로 인해 발생.

### 해결
Jenkins 파이프라인 환경 변수에 `Ryuk` 비활성화 옵션을 주입하여 해결 
```
env.TESTCONTAINERS_RYUK_DISABLED = "true
```

## 2. 두번째 문제: HostPortWaitStrategy 실패
빌드 진행 도중 `ContainerLaunchException`과 함께 연결 시간 초과 예외가 발생
로그를 확인하니 `Testcontainers`가 띄운 `Redis` 컨테이너를 확인하지 못하고 `HostPortWaitStrategy` 단계에서 타임아웃이 발생.

### 문제 원인
**Testcontainers**는 컨테이너가 정상적으로 실행되었는지 확인하기 위해 `HostPortWaitStrategy`를 사용해 컨테이너를 실행, 컨테이너의 포트를 호스트에 바인딩, 테스트 코드가 해당 호스트 `IP:PORT`로 접속하여 준비상태를 확인하는 절차를 진행한다.
**Testcontainers**는 **Redis** 컨테이너의 포트를 호스트 기준 주소로 접근하려 하지만 **Jenkins**는 컨테이너 내부에서 실행되고 있기 때문에 호스트 주소에 직접 접근할 수 없어 문제가 발생

### 해결
Jenkins 컨테이너 내부에서 실행되는 테스트 코드가 **Testcontainers**가 생성한 **Redis** 컨테이너에서 접근할 수 없는 구조가 문제였다 따라서 테스트가 실행되는 환경 자체를 **Jenkin 내부가 아닌 밖으로 빼서 호스트와 동일한 네트워크를 사용하는 별도의 컨테이너에서 수행하도록 하는 방법을 사용.
이를 위해 Jenkins의 `Docker Pipeline` 플러그인을 사용하여 파이프라인 내에서 빌드와 테스트 단계에서만 일회용으로 컨테이너를 동적으로 띄울 수 있도록 설정하여 **Testcontainers**가 실행한 **Redis**컨테이너에 빌드 컨테이너가 `localhost` 기준으로 접근할 수 있도록 변경함.

<details>
<summary><b>젠킨스 파이프라인 스크립트</b></summary>

```pipeline
pipeline {
...
	stage('Build & Test') {
    	agent {
        	docker {
            	image 'eclipse-temurin:21-jdk'
                args '-v /var/run/docker.sock:/var/run/docker.sock --network host' //호스트 네트워크 공유
                reuseNode true
            }
        }
        
        steps {
        	dir('user-service') {
            	script {
                	env.TESTCONTAINERS_HOST_OVERRIDE = "localhost"
                    env.TESTCONTAINERS_RYUK_DISABLED = "true"
                    
                    sh "chmod +x gradlew"
                    sh "./gradlew clean build"
                }
            }
        }
    }
}
```
</details>