# 🌤️ 실시간 날씨 대시보드 (Realtime Weather Dashboard)

> **글래스모피즘(Glassmorphism) 스타일의 미려하고 반응형인 실시간 날씨 조회 대시보드입니다.**  
> API 키 발급이 불필요하며, 전 세계 도시 검색 및 사용자 주변의 실시간 날씨 정보를 즉시 확인할 수 있습니다.

---

## ✨ 주요 기능 (Features)

*   **글래스모피즘 프리미엄 UI**: 투명하고 반사되는 유리 느낌의 레이아웃과 감각적인 색상 조화.
*   **다이나믹 날씨 테마 배경**: 현재 날씨 상태(맑음, 흐림, 비, 눈 등)와 낮/밤(is_day) 정보에 따라 실시간으로 변하는 백그라운드 그라데이션 애니메이션.
*   **위치 정보(Geolocation) 연동**: 접속한 사용자의 위도/경도 좌표를 활용해 실시간 날씨 조회 및 한글 지역 이름(역지오코딩) 변환 출력.
*   **도시 자동완성 검색**: 검색창에 영어 또는 한국어로 도시를 입력하면 연동되는 실시간 추천 목록을 클릭하여 빠르게 다른 지역 날씨 탐색 가능.
*   **디테일한 기상 정보 제공**: 기온뿐만 아니라 체감 온도, 습도, 풍속, 강수량, 일출/일몰 시간 표시.
*   **5일간의 날씨 예보**: 일주일 중 5일 동안의 최대/최소 기온 및 예상 날씨 아이콘 제공.
*   **온도 단위 토글**: °C(섭씨)와 °F(화씨) 단위를 클릭 한 번으로 모든 영역에 동적 변환 적용.

---

## 🛠️ 기술 스택 (Tech Stack)

*   **Core**: HTML5, Vanilla JavaScript (ES6+)
*   **Styling**: Vanilla CSS3 (Custom Variables, Keyframe Animations, Backdrop Filter)
*   **Icons**: Lucide Icons
*   **APIs (No API Key Required)**:
    *   [Open-Meteo Weather API](https://open-meteo.com/): 실시간 날씨 및 5일 일기예보 데이터
    *   [Open-Meteo Geocoding API](https://open-meteo.com/en/docs/geocoding-api): 전 세계 도시명 자동완성 검색
    *   [Nominatim OpenStreetMap API](https://nominatim.org/): 위도/경도 기준 한국어 지역명 주소 변환

---

## 🚀 시작하기 (Getting Started)

이 프로젝트는 서버 측 백엔드가 필요 없는 **순수 프론트엔드 프로젝트**입니다. 

### 1. 단순 실행 (파일 더블클릭)
`index.html` 파일을 크롬, 사파리 등의 브라우저로 직접 열어 실행할 수 있습니다.
> ⚠️ **주의**: 브라우저 보안상 로컬 파일 프로토콜(`file://`)에서는 사용자의 **현재 위치 정보 수집(Geolocation)** 기능이 차단될 수 있습니다. (차단 시 기본 서울 날씨로 정상 작동합니다.)

### 2. 로컬 웹 서버 구동 (추천)
위치 정보 연동 기능을 완벽하게 확인하려면 로컬 웹 서버(`http://localhost`) 환경으로 구동하는 것을 추천합니다.

**Python이 설치된 경우:**
```bash
python -m http.server 8000
```
이후 브라우저에서 `http://localhost:8000`에 접속합니다.

**Node.js가 설치된 경우:**
```bash
npx serve .
```
이후 브라우저에서 `http://localhost:3000` 또는 `http://localhost:5000`으로 접속합니다.

---

## 📁 폴더 구조 (Project Structure)

```text
├── index.html        # 메인 웹 페이지 마크업
├── style.css         # 글래스모피즘 테마 및 레이아웃 스타일시트
├── app.js            # 날씨 API 호출, 위치 로드 및 UI 조작 비즈니스 로직
└── README.md         # 프로젝트 안내 문서
```

---

## 📝 라이선스 (License)

이 프로젝트는 개인 학습 및 배포용으로 자유롭게 수정하고 활용하실 수 있습니다.
