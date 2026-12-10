# 지역별 UV·날씨 대시보드

Open-Meteo에서 지역별 기온, 습도, 풍속, 자외선 지수를 수집하고 지도에서 확인하는 Docker Compose 프로젝트입니다. 기존 자외선 지도에 외부 API와 주기적 갱신을 연결했습니다.

## 데이터 흐름

1. `data-generator` 컨테이너에서 cron이 10분마다 `update_data.sh`를 실행합니다.
2. 스크립트가 18개 지역을 조회해 `data/weather.json`과 요약 HTML을 공유 폴더에 기록합니다.
3. nginx 컨테이너가 지도와 JSON을 제공합니다. 지도에서 지역을 선택하면 해당 지역의 데이터를 표시합니다.

## 담당

Docker Compose 구성, cron 설정, API 수집 스크립트, 지도 마커 위치 조정과 날씨 지표 표시를 담당했습니다.

## 실행

```bash
docker compose up --build
```

`http://localhost:8080`을 열어 지역을 선택합니다. 수집 결과는 `/data/weather.json`에서 확인할 수 있습니다. 첫 수집에는 네트워크 연결이 필요합니다. 지역 데이터가 없으면 화면에 기본 예시값이라고 표시됩니다.

지도 원본에는 Simplemaps 저작권 표기가 포함되어 있습니다. [지도 사용 조건](https://simplemaps.com/resources/svg-license)
