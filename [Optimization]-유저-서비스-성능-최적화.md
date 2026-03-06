# 환경
- CPU : 1코어
- Memory : 1G

# [유저 로그인 (2026-03-06)]
## 테스트 결과
### 환경
- Max_VUs:200
- Min_VUs:18
- Ramp_Up: 10s
- Hold: 20s
- Ramp_Down: 10s

### 결과
#### Summary
| Metric | Value |
|------|------|
| avg | 9.54s | 
| min | 180.33ms |
| max | 24.79s | 
| p(90) | 12.7s |
| p(95) | 18.49s |
| fail rate | 0% |

#### Details
<details>
  <summary> 세부 지표 </summary>

  - 지표
  <img width="1000" height="500" alt="image" src="https://github.com/user-attachments/assets/c2bca775-c1b9-4ed6-8166-659917c796cd" />

  - grafana 대시보드
  <img width="1000" height="500" alt="image" src="https://github.com/user-attachments/assets/db82ba9a-878b-4b40-b8ed-62bd8cdf1b0f" />

</details>

### 예상 원인 분석
#### 1. CPU 사용률 포화
- 부하 테스트 과정에서 테스트 대상 컨테이너의 **CPU 사용률이 100%**에 도달한 후 지속적으로 유지되는 스로틀링 현상 확인
- 동시 요청을 처리하기 위해 다수의 애플리케이션 스레드가 생성되면서 CPU 자원이 포화상태에 도달했다고 예상됨.
#### 2. 데이터베이스 커넥션 풀 병목
- 대기 상태의 DB 커넥션 수가 최대 175개 까지 증가한 뒤 정체되는 현상 확인
- 애플리케이션 커넥션 풀 사이즈(10)가 테스트 동시 요청 처리에 충분하지 못하였고 커넥션을 확보하지 못한 요청들이 커넥션 풀 대기 큐에서 장시간 블로킹 되는 현상이 발생

#### 3. 응답 지연 발생
- 제한된 커넥션 풀을 초과하는 요청들은 DB 커넥션을 획득하기 위해 대기 상태에 진입
- 이 과정에서 요청들이 큐에 누적되며 대기시간 점차 증가
- 그 결과 후반부 요청의 경우 최대 27초 수준의 응답 지연 발생

### 튜닝 전략
