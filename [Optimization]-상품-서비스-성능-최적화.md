# 환경
- CPU : 1코어
- Memory : 1G

# [카테고리]
## 카테고리 전체 조회 (2026-03-09)
### 테스트 결과
### 테스트 변수
- Max_VUs: 150
- Min_VUs: 9
- Ramp_Up: 10s
- Hold: 20s
- Ramp_Down: 10s

### 결과
#### Summary
| Metric | Value |
|------|------|
| avg | 1.13s | 
| min | 15ms |
| max | 1.19s | 
| p(90) | 2.47s |
| p(95) | 2.85s |
| fail rate | 0% |

#### Details
<details>
  <summary> 세부 지표 </summary>

  - 지표
  
<img width="1000" height="500" alt="image" src="https://github.com/user-attachments/assets/897a6140-16f1-45a9-a5e3-ea9e6416b546" />

  - 대시보드

<img width="1000" height="500" alt="image" src="https://github.com/user-attachments/assets/0304efd6-d125-4d44-b9da-db2c513247ec" />

</details>

### 예상 원인 분석

#### 1. CPU 사용률 포화
- 부하 테스트 과정에서 테스트 대상 컨테이너의 CPU 사용률이 100% 도달
- 동시 요청을 처리하기 위해 다수의 애플리케이션 쓰레드가 생성되어 CPU 자원이 포화

#### 2. 데이터베이스 커넥션 풀 병목
- 대기 상태의 DB 커넥션 수가 증가후 정체
- 애플리케이션 풀 사이즈 충분하지 못함

#### 3. 애플리케이션 로직 
- Zipkin 병목 구간 분석 결과 쿼리 성능은 안정적 하지만 데이터를 조립하는 로직 구간에서 0.7초 병목이 발생
- 데이터 조립 로직에서 성능 저하 로직이 존재한다고 판단

### 성능 튜닝 시도

#### 애플리케이션 로직 수정
