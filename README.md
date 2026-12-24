# 김재원 · Jaewon Kim

임상병리사로 일하다 보건의료 데이터 연구원이 됐습니다. 명지병원에서는 검체 정보와 진료 기록을 연결했고, 지금은 한양대학교 직업환경의학연구실에서 **근로자의 고용 이력과 암 발생의 관계**를 연구합니다.

**[포트폴리오 보기 (PDF · 14쪽)](https://github.com/jxewonkim/jxewonkim/blob/main/portfolio/Kim_Jaewon_Portfolio.pdf)** · [PDF 내려받기](https://github.com/jxewonkim/jxewonkim/raw/main/portfolio/Kim_Jaewon_Portfolio.pdf) · [jxewon.kim@gmail.com](mailto:jxewon.kim@gmail.com)

## 대표 프로젝트

### [약물 복용 기간과 이상반응 위험](https://github.com/jxewonkim/rwe-cohort-demo) · 모의 코호트 분석

약을 복용하는 동안 이상반응 위험비(HR)가 **1.50**이 되도록 1만 명의 모의 진료자료를 만들었습니다. 첫 처방 전의 시간까지 복용 기간으로 세면 보정 위험비는 **0.37**이었습니다. 처방 시작일과 종료일에 맞춰 복용 여부를 갱신한 시간가변 Cox 모형에서는 **1.52**로 추정됐습니다.

<a href="https://github.com/jxewonkim/rwe-cohort-demo/blob/main/output/forest.png"><img src="https://raw.githubusercontent.com/jxewonkim/rwe-cohort-demo/main/output/forest.png" width="540" alt="모의 진료자료 분석 결과. 처방 경험을 고정한 모형의 보정 위험비는 0.37, 시간가변 모형에서는 보정 전 1.95, 보정 후 1.52입니다. 점선은 설정값 1.50입니다."></a>

[R 분석 코드](https://github.com/jxewonkim/rwe-cohort-demo/blob/main/R/04_analysis.R) · [모형별 추정치](https://github.com/jxewonkim/rwe-cohort-demo/blob/main/output/models.csv) · [200회 반복 실험](https://github.com/jxewonkim/rwe-cohort-demo/blob/main/output/simulation.csv)

### [들숨](https://github.com/jxewonkim/deulsum-ios) · 옥외 근로자의 미세먼지 흡입량 추정

에어코리아 측정소의 미세먼지 농도에 이동 시간과 활동 강도를 반영해 흡입량을 추정하는 iOS 시제품입니다. 30분을 걸었는데 농도 기록이 20분치만 있다면, 그 20분의 흡입량만 계산하고 나머지 10분은 ‘미산정’으로 표시합니다.

[Swift 계산 코드](https://github.com/jxewonkim/deulsum-ios/blob/main/packages/ExposureCore/Sources/ExposureCore/ExposureCalculator.swift) · [30분 이동 예시](https://github.com/jxewonkim/deulsum-ios/blob/main/fixtures/synthetic/partial-coverage.json)

### [비 오는 날의 지역 상권](https://github.com/jxewonkim/bigcontest-2026-rain-commerce) · 2026 빅콘테스트 팀장

서울 강남구와 강원 춘천시에서 비가 하루 10mm 이상 내린 날의 카드 결제 건수를 분석했습니다. 경험적 베이즈 방법으로 보정한 결과, 공통 업종 **27개 중 24개**에서 춘천시의 감소율이 더 크게 추정됐습니다. 이 결과를 바탕으로 소상공인 지원 우선순위를 제안했습니다.

[Python 분석 코드](https://github.com/jxewonkim/bigcontest-2026-rain-commerce/blob/main/analysis/03_vulnerability/vulnerability.py) · [업종별 결과표](https://github.com/jxewonkim/bigcontest-2026-rain-commerce/blob/main/results/rain_effect_by_industry.csv) · [지원 우선순위](https://github.com/jxewonkim/bigcontest-2026-rain-commerce/blob/main/results/priority_top10.csv)

## 연구와 경력

**한양대학교 직업환경의학연구실** · 학생연구원 · 2025.03 – 현재  
연구과제 4건의 통계분석과 보고서 작성을 맡았습니다. 약 1천만 명 규모의 고용보험코호트 원자료를 정제하고 R과 SAS로 분석했습니다. 과제마다 양식이 다른 회의록과 연구비 증빙자료를 정리하는 작업도 자동화했습니다.

**명지병원 인체유래물은행** · 연구원 · 2021.08 – 2025.03  
개설 허가 신청과 현장 실사를 준비했습니다. 전산팀과 전자의무기록(EMR) 추출 프로그램을 공동 개발하고 SQL로 약 5,000명의 검체 정보와 임상정보를 연결해 [데이터뱅크](https://github.com/jxewonkim/jxewonkim/blob/main/assets/portfolio-05.png)를 구축했습니다.

**국립암센터** · 임상병리사 · 2021.02 – 2021.08  
입원 예정 환자의 코로나19 검체를 채취하고 분자유전검사실에서 RT-PCR 검사와 정도관리를 맡았습니다.

### [야간 교대근무와 전립선암 발생](https://github.com/jxewonkim/jxewonkim/blob/main/assets/portfolio-09.png) · 석사학위논문

고용보험 자료만으로는 누가 야간에 일했는지 알 수 없습니다. 각 일자리의 업종과 직종을 K-CAREX 직업노출매트릭스에 연결해 야간 교대근무 비율이 높은 집단을 구분했습니다. 시간가변 Cox 모형을 이용해 이 집단에서 일한 누적 기간과 전립선암 발생의 연관성을 분석했습니다.

- 한양대학교 보건대학원 역학 및 보건통계전공 · 2027년 2월 석사 학위 수여 예정
- 2026년 대한직업환경의학회 가을학술대회 · 제1저자 포스터 발표

## 연구 도구와 앱

- **[SciJerry Literature Reviewer LITE](https://github.com/jxewonkim/SciJerry-Literature-Reviewer-LITE-)** · 논문 PDF에서 연구 대상, 노출 정의, 결측치 처리 등 방법론 13개 항목을 뽑아 한국어와 영어로 정리하고 Word로 저장합니다.
- **[골든링크](https://github.com/jxewonkim/jxewonkim/blob/main/assets/portfolio-11.png)** · 재난안전 AI 해커톤에서 OSMnx와 NetworkX로 도로 통제 전후의 응급실 이동 시간을 비교하고 지도에서 시연했습니다.
- **[CHEDDAR](https://apps.apple.com/kr/app/id6800428180)** · 연인이나 가족, 친구와 함께 쓰는 가계부 <sub>App Store · 2026.09</sub>
- **[인화 INHWA](https://apps.apple.com/kr/app/id6812630401)** · 네 컷 사진과 영상을 날짜와 장소별로 모으는 공유 사진첩 <sub>App Store · 2026.10</sub>

<details>
<summary>개발 중인 앱과 도구 4개 더 보기</summary>

- [일어나 늦겠다](https://github.com/jxewonkim/ireona-neutgetda-ios) · 5분 더 자면 목적지에 얼마나 늦게 도착할지 대중교통 경로로 계산합니다.
- [어딨니내차](https://github.com/jxewonkim/parking-floor-ios) · 휴대폰의 기압 변화와 경사로 통과 기록으로 지하주차장에서 주차한 층을 추정합니다.
- [멈칫멈칫](https://github.com/jxewonkim/mumchit-ios) · 주식 주문 전 90초 동안 원래 계획과 지금의 매매 이유를 돌아보는 앱입니다.
- [DevSift](https://github.com/jxewonkim/devsift) · Mac에서 개발 도구의 캐시가 차지하는 공간을 확인합니다.

</details>

<details>
  <summary>GitHub 활동 통계 · 매일 갱신</summary>

<br>

<p>
  <a href="https://github.com/jxewonkim/jxewonkim/blob/main/stats/coding-hours.txt"><picture>
    <source media="(prefers-color-scheme: dark)" srcset="./stats/hours-dark.svg">
    <img src="./stats/hours-light.svg" width="49%" alt="한국 시간대별 커밋 수">
  </picture></a>
  <a href="https://github.com/jxewonkim/jxewonkim/blob/main/stats/github-stats.txt"><picture>
    <source media="(prefers-color-scheme: dark)" srcset="./stats/github-dark.svg">
    <img src="./stats/github-light.svg" width="49%" alt="공개 저장소와 커밋, 별, 풀 리퀘스트 및 이슈 통계">
  </picture></a>
</p>

<sub>커밋은 직접 만든 공개 저장소의 기본 브랜치에서 집계합니다. 포크와 봇은 제외하며, 시간은 한국 표준시 기준입니다.</sub>

<br><br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./profile-3d-contrib/profile-night-rainbow.svg">
  <img src="./profile-3d-contrib/profile-green.svg" width="100%" alt="jxewonkim의 GitHub 활동을 보여주는 3D 기여 그래프">
</picture>

</details>

<sub>프로젝트 개발에 AI 코딩 에이전트를 활용했습니다. CHEDDAR와 인화의 소스 코드는 비공개입니다.</sub>
