# 정신건강 및 우울증 발생 현황 분석

공공데이터를 활용해 대한민국의 우울감 경험률, 우울증 진료 현황, 불안장애 진료 현황을 살펴보는 수업 프로젝트입니다.

## 프로젝트 목적
- 우울감 경험률과 의료기관 진료 환자 수의 차이를 이해합니다.
- 성별·연령별·지역별 정신건강 지표를 비교합니다.
- 공공데이터를 시각화하고 근거에 기반한 분석 요약을 제공합니다.
- 향후 공공 API를 연결한 AI Agent로 확장할 수 있는 기초 대시보드를 구축합니다.

## 대시보드
[대시보드 열기](https://hsc-class01.github.io/PHJ_Mental-health-and-Depression-analysis/)

GitHub Pages 배포 성공 기록을 확인했습니다. [HSC-Class01 프로젝트 목록](https://github.com/HSC-Class01)에서도 대시보드 아이콘으로 이동할 수 있습니다.

## 현재 포함된 데이터
1. 건강보험심사평가원 보도자료(2022-06-24): 2017~2021년 우울증·불안장애 진료 현황. 사용자가 제공한 HWP 첨부파일을 기반으로 수치를 정리했습니다.
2. 질병관리청 2025년 지역사회건강조사: 연간 우울감 경험률 2025년 시도별 자료 및 전국 시군구 중앙값 추이.
3. 국가통계포털·국민건강보험공단 자료는 데이터 정의와 원문 링크를 정리했으며, 원자료를 내려받아 검증하기 전까지 임의의 수치를 채우지 않았습니다.

## 데이터 정의와 주의사항
- **우울증 진료 환자 수**: HIRA 자료의 주상병 F32, F33 기준 진료 인원입니다. 건강보험 진료자료이며 전체 인구의 실제 우울증 유병자 수와 같지 않습니다.
- **불안장애 진료 환자 수**: HIRA 자료의 주상병 F40, F41 기준 진료 인원입니다.
- **연간 우울감 경험률**: 최근 1년 동안 연속 2주 이상 일상생활에 지장이 있을 정도의 우울감(슬픔·절망감 등)을 경험한 사람의 분율입니다. 임상적 우울증 진단과 다릅니다.
- 2025년 질병관리청 보도자료의 5.9%는 시군구 중앙값으로 소개된 수치입니다. 전국 인구 가중 평균으로 오해하지 않도록 표기합니다.
- 각 기관의 조사대상, 진단코드, 집계기간, 중복제거 기준이 다르므로 지표 간 단순 합산·직접 비교를 피합니다.
- 관찰된 증감만으로 원인을 단정하지 않습니다.

## 폴더 구조
- `index.html`: 시각화 대시보드
- `data/`: 출처별 정리 데이터(CSV)
- `docs/analysis.md`: 주요 분석 및 해석
- `README.md`: 프로젝트 설명과 출처

## 실행
`index.html`을 브라우저에서 열면 됩니다. Chart.js는 CDN으로 불러옵니다.

## 출처
- [KOSIS 국가통계포털](https://kosis.kr/)
- [KOSIS 우울감 경험률 통계표](https://kosis.kr/statHtml/statHtml.do?sso=ok&returnurl=https%3A%2F%2Fkosis.kr%3A443%2FstatHtml%2FstatHtml.do%3FtblId%3DDT_117_12_Y068%26orgId%3D177%26)
- [KOSIS 우울증상 유병률 통계표](https://kosis.kr/statHtml/statHtml.do?sso=ok&returnurl=https%3A%2F%2Fkosis.kr%3A443%2FstatHtml%2FstatHtml.do%3FtblId%3DDT_170002_C015%26orgId%3D170%26)
- [국민건강보험공단 우울증 검색](https://www.nhis.or.kr/nhis/etc/searchNhis.do?query=%EC%9A%B0%EC%9A%B8%EC%A6%9D&sorting=weight)
- [국민건강보험공단 연도별 시도별 불안·우울 진료 현황(2015~2024)](https://www.data.go.kr/data/15148649/fileData.do)
- [건강보험심사평가원 2017~2021년 우울증·불안장애 진료현황](https://www.hira.or.kr/bbsDummy.do?pgmid=%20HIRAA020041000100&brdScnBltNo=4&brdBltNo=10627)
- [건강보험심사평가원 2023년 우울증 외래 2차 평가 결과](https://www.hira.or.kr/bbsDummy.do?brdBltNo=11326&brdScnBltNo=4&pgmid=HIRAA020041000100)
- [질병관리청 2025년 지역사회건강조사 결과](https://www.kdca.go.kr/kdca/2848/subview.do?enc=Zm5jdDF8QEB8JTJGYmJzJTJGa2RjYSUyRjQyJTJGMjE1NTEzJTJGYXJ0Y2xWaWV3LmRvJTNG)
- [질병관리청 지역사회건강조사](https://chs.kdca.go.kr/chs/main.do)
- [대한정신약물학회](http://www.kcnp.or.kr/)

## AI Agent 확장 계획
1. 사용자가 분석할 지표·연도·지역을 질문합니다.
2. Agent가 해당 출처의 데이터와 정의를 확인합니다.
3. 통계량(증감률, 성별·연령별 차이)을 계산합니다.
4. 수치와 출처를 함께 제시하며 결과를 요약합니다.
5. 데이터가 없거나 정의가 다른 경우 비교 불가 사유를 알립니다.

현재 대시보드는 검증된 정적 데이터 기반의 분석 시제품이며, 실시간 API 수집이나 생성형 AI 호출 기능이 연결된 상태는 아닙니다.
