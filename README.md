# 산책길 쓰레기통

은평구 거리 쓰레기통을 지도에서 가까운 순서로 찾는 웹앱입니다.

- `index.html`: 앱 화면과 기능
- `bins.js`: 쓰레기통 목록. `BINS`는 지도에 표시되는 곳, `NO_MAP`은 앱을 열 때 카카오 주소 검색으로 위치를 찾는 곳

`approx: true`인 곳은 근처 정류장이나 앞뒤 번지로 추정한 위치입니다.

## 자료 출처

- [서울시 가로휴지통 설치정보](https://data.seoul.go.kr/dataList/OA-15069/S/1/datasetView.do) (2025년 11월 기준)
- [서울시 버스정류소 위치정보](https://data.seoul.go.kr/dataList/OA-15067/S/1/datasetView.do)
- 지도와 주소 검색: 카카오맵 API. JavaScript 키는 카카오 디벨로퍼스에 등록한 도메인에서만 작동합니다.
- 일부 좌표: © [OpenStreetMap](https://www.openstreetmap.org/copyright) 기여자
