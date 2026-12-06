# CRIME / LOCATION

경찰청 범죄 발생 장소별 통계를 탐색하는 반응형 데이터 시각화 웹사이트입니다.

## 실행
- `index.html`을 브라우저에서 열면 됩니다.
- 상단의 **CSV 데이터 불러오기**에서 경찰청 공식 CSV를 선택하세요.
- 범죄 대분류 / 중분류별 필터, 장소별 막대그래프·도넛 차트, 상세 표, 결과 CSV 저장을 지원합니다.
- CSV 파일은 브라우저 내에서 처리되며 업로드되지 않습니다.

## 데이터 출처
[공공데이터포털 - 경찰청 범죄 발생 장소별 통계](https://www.data.go.kr/data/3074463/fileData.do)

CSV의 `범죄대분류`, `범죄중분류` 열과 장소별 수치 열을 읽습니다. 데이터 기준연도는 다운로드한 파일의 메타데이터를 확인하세요.

## GitHub Pages
저장소 Settings → Pages → Build and deployment에서 Deploy from a branch를 선택하고 Branch `main`, Folder `/(root)`를 지정한 뒤 Save를 누르세요.

Chart.js는 jsDelivr CDN을 사용합니다.
