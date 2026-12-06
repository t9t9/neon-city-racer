# neon-city-racer

**Blade Runner Style Neon City Racer** — NEON CANAL: City Pop Night Flight

블레이드 러너풍 수로 도시를 시티팝 감성으로 재해석한 three.js + GLSL 셰이더 웹 체험입니다.
`index.html` 하나로 동작하며, 크롬에서 파일을 열고 **▶ PLAY**를 누르면 바로 시작합니다. (three.js·웹폰트를 CDN에서 불러오므로 인터넷 연결 필요)

![NEON CANAL](docs/screenshots/11_canal_shops_steam.jpg)

## 조작

| 키 | 기능 |
|---|---|
| W / S | 추진 / 감속·후진 |
| A / D | 좌·우 선회 |
| Q / E | 상승 / 하강 |
| SPACE | 부스터 |
| 우클릭 드래그 | 궤도 카메라 (R: 리셋) |
| 휠 | 줌 |
| C / 좌클릭 | 시점 전환 (CHASE · CINEMA · SKYLINE · COCKPIT) |
| P | 자동비행 |
| M / V / H | 음악 / VHS 효과 / HUD |

## 스크린샷

| | |
|---|---|
| ![타이틀](docs/screenshots/01_title.jpg)<br>**타이틀 화면** — 카세트 테이프 스타일 시작 화면 | ![게임 화면](docs/screenshots/02_gameplay_hud.jpg)<br>**플레이 화면** — 속도·고도·부스터 게이지 HUD와 카세트 덱 |
| ![노을 수로](docs/screenshots/03_canal_sunset.jpg)<br>**노을 수로** — 줄무늬 태양을 향해 달리는 수로 | ![부스터](docs/screenshots/13_boost.jpg)<br>**부스터** — 방사형 모션 블러와 시야각 확대 |
| ![스카이라인](docs/screenshots/04_skyline_high.jpg)<br>**고도 230m** — 지평선까지 이어지는 스카이라인 | ![궤도 카메라](docs/screenshots/12_orbit_view.jpg)<br>**궤도 카메라** — 우클릭 드래그로 내려다본 블록과 돔 |
| ![비틀린 타워](docs/screenshots/05_twisted_towers.jpg)<br>**다양한 건물 형태** — 비틀린 타워 · 오벨리스크 · 첨탑 | ![쌍둥이 메가타워](docs/screenshots/06_twin_megatower.jpg)<br>**쌍둥이 팔각 메가타워** — 네온 링과 공중 다리 |
| ![피라미드](docs/screenshots/07_pyramid_arcology.jpg)<br>**피라미드 아콜로지** — 높이 약 400의 메가 구조물 | ![LED 전광판](docs/screenshots/10_led_screen.jpg)<br>**LED 전광판** — 자막 · 신스웨이브 · 이퀄라이저 애니메이션 |
| ![상점가](docs/screenshots/08_shopping_street.jpg)<br>**수로변 상점가** — 1인칭 콕핏 시점 | ![공중 상점](docs/screenshots/09_floating_shop.jpg)<br>**공중 부유 상점** — 네온 하부 링과 등롱 |

## 특징

- 가로·세로로 끝없이 반복되는 격자형 수로 도시 (메가 구조물, 비틀린 타워, 팔각 타워, 쌍둥이 타워 등)
- 물 반사, 네온 간판, 홀로그램, 애니메이션 LED 전광판, 연기·증기 파티클, 비, 번개
- 1층 상점가, 공중 부유 상점, 가로수, 가로등, 자판기, 비행차 교통
- 블룸 · 시티팝 색보정 · VHS 후처리
- Web Audio로 실시간 합성하는 시티팝 루프 (외부 음원 없음)

간판과 광고의 브랜드·문구는 모두 가상으로 만든 오리지널입니다.
