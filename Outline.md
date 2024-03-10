## Analysis

### A1. Level Preference
 - [x] 몇 레벨을 가장 많이 하는가?

### A2. Song Preference
 - [x] 어느 곡을 선호하는가 (레벨 bias 없이 곡의 선호도만을 확인)
  - [x] Step 1. 동 레벨 차트 내 순위 산출 (0-1 normalized)
  - [x] Step 2. 해당 곡의 차트 내 순위 aggregation
  - [ ] 레벨 내의 차트 갯수가 너무 적을 경우 처리 필요

### A3. Chart Preference
 - [x] 해당 곡의 선호도(ref. A-2) 대비 특정 레벨의 선호도가 높/낮은 것 산출

### A4. Ranking on a subset
 - [ ] 특정 레벨 내 차트들의 픽률
 
### A5. Change Analysis : 저번 달과 이번 달의 비교 분석
 - [ ] 상기 A1 - A5 기능의 시간에 따른 변화 (top n개 기준)
 - [ ] 변화 폭이 가장 큰 것 산출 (하위권 제외. low sample이라 의미없음)
 - [ ] 특정 레벨 내의 변화 (A4) : e.g. 사다리 걷어차기론

### A6. New Chart(Song) Analysis : 신곡 관련 분석
 - [ ] 신곡 영향도 분석 (업데이트 주)
   - [ ] 신곡 여부 데이터 수집
 - [ ] 신곡 선호도 변화 트래킹 (물빠짐 분석) : A5 + A2 를 신곡에 한해 보는 형태.

### A7. Basic Mode
 - [ ] 갓반인 분석
 - [ ] 갓반인  vs 풀모드 비교 분석

### A-ETC. 기타 고려 사항
 1. 신곡은 나왔을 때 순위가 높다. -> 구곡은 자연스레 순위가 떨어지는데 이걸 선호도가 떨어졌다고 보면 안됨.
 2. 언제까지가 신곡인가? 나온지 2달 된거도 신곡? 3달은?
 3. 플레이 목적이 아닌 outlier (e.g. Dignity D26) 를 걸러낼것인가? 걸러낸 outlier를 다시 분석할것인가?
 4. 풀숏리를 같은 view로 분석 할 것인가?


## Deliverable : Interactive Dashboard
### Streamlit based

## Model

### M1. Chart Rank Distribution
 - Chart rank의 pick count 분포에 대한 모델링 및 파라메터 산출
 - 곡 별 픽률로 검증 <- 곡 별 픽률 모아야함.