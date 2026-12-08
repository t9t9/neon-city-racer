# neon-city-racer

[English](README.md) | **한국어**

**Blade Runner Style Neon City Racer** — *NEON CANAL: City Pop Night Flight*

블레이드 러너풍 수로 도시를 시티팝 감성으로 재해석한 three.js + GLSL 셰이더 웹 체험입니다.
노을 진 끝없는 네온 도시를 비행차로 날아다니며, 실시간으로 합성되는 시티팝 루프를 들을 수 있습니다.

![NEON CANAL](docs/screenshots/11_canal_shops_steam.jpg)

## 실행 방법

1. 이 저장소를 내려받거나 클론합니다.
2. 크롬에서 `index.html`을 엽니다.
3. **▶ PLAY**를 누릅니다.

빌드나 로컬 서버가 필요 없고, `index.html` 파일 하나로 동작합니다.
three.js와 웹폰트를 CDN에서 불러오기 때문에 인터넷 연결은 필요합니다.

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

처음에는 자동비행으로 시작하며, 비행 키를 누르면 수동 조종으로 바뀝니다.

## 스크린샷

| | |
|---|---|
| ![타이틀](docs/screenshots/01_title.jpg)<br>**타이틀 화면** — 카세트 테이프 스타일 시작 화면 | ![게임 화면](docs/screenshots/02_gameplay_hud.jpg)<br>**플레이 화면** — 속도·고도·부스터 게이지 HUD와 카세트 덱 |
| ![노을 수로](docs/screenshots/03_canal_sunset.jpg)<br>**노을 수로** — 줄무늬 태양을 향해 달리는 수로 | ![부스터](docs/screenshots/13_boost.jpg)<br>**부스터** — 방사형 모션 블러와 시야각 확대 |
| ![스카이라인](docs/screenshots/04_skyline_high.jpg)<br>**고도 230m** — 지평선까지 이어지는 스카이라인 | ![궤도 카메라](docs/screenshots/12_orbit_view.jpg)<br>**궤도 카메라** — 우클릭 드래그로 내려다본 블록과 돔 |
| ![비틀린 타워](docs/screenshots/05_twisted_towers.jpg)<br>**다양한 건물 형태** — 비틀린 타워 · 오벨리스크 · 첨탑 | ![쌍둥이 메가타워](docs/screenshots/06_twin_megatower.jpg)<br>**쌍둥이 팔각 메가타워** — 네온 링과 공중 다리 |
| ![피라미드](docs/screenshots/07_pyramid_arcology.jpg)<br>**피라미드 아콜로지** — 높이 약 400m의 메가 구조물 | ![LED 전광판](docs/screenshots/10_led_screen.jpg)<br>**LED 전광판** — 자막 · 신스웨이브 · 이퀄라이저 애니메이션 |
| ![상점가](docs/screenshots/08_shopping_street.jpg)<br>**수로변 상점가** — 1인칭 콕핏 시점 | ![공중 상점](docs/screenshots/09_floating_shop.jpg)<br>**공중 부유 상점** — 네온 하부 링과 등롱 |

## 특징

- **끝없는 격자형 도시**: 수로와 블록이 가로·세로로 끊김 없이 반복됩니다. 지구라트, 피라미드 아콜로지, 쌍둥이 메가타워, 비틀린 타워, 팔각 타워, 공중 다리로 이어진 쌍둥이 타워, 유리 돔 등이 섞여 있고, 원경 스카이라인이 지평선까지 이어집니다.
- **자유 비행**: 가속, 기울어지는 선회, 상승·하강, 부스터 에너지, 건물 충돌, 4가지 시점과 궤도 카메라를 지원합니다.
- **셰이더 효과**: 물결과 세로 네온 번짐이 있는 물 반사, 절차적 창문 불빛, 구름과 별이 있는 줄무늬 노을 하늘, 비, 번개, 서치라이트.
- **도시 디테일**: 애니메이션 LED 전광판, 네온 간판과 홀로그램, 1층 상점가, 구룡성채 스타일 벽면 증축과 실외기, 야자수와 벚꽃 가로수, 가로등, 자판기, 쓰레기통, 다리, 공중 부유 상점, 연기·증기 파티클이 있습니다.
- **교통**: 비행차 약 110대가 8개 고도층을 오갑니다. 인스턴싱으로 그려서 전체 교통이 draw call 몇 개로 처리됩니다.
- **후처리**: 블룸, 시티팝 색보정, 색수차, VHS 스캔라인과 그레인.
- **절차적 사운드**: Web Audio API로 실시간 합성하는 시티팝 루프입니다(FM 일렉트릭 피아노, 옥타브 베이스, 드럼, 리드). 엔진음, 부스터 효과음, 빗소리, 천둥도 같은 방식으로 합성하며, 오디오 파일은 쓰지 않습니다.
- **자동 품질 조절**: 프레임이 떨어지면 해상도를 자동으로 낮춥니다.

## 기술 스택

- [three.js](https://threejs.org/) r170 (importmap으로 ES 모듈 로드)
- 커스텀 GLSL 셰이더 (ShaderMaterial, 인스턴싱 소품용 `onBeforeCompile` 버텍스 래핑)
- EffectComposer: UnrealBloomPass + 커스텀 색보정/VHS 패스
- Web Audio API
- 간판·광고판·전광판 글자 텍스처용 Canvas 2D

도시 안의 브랜드, 간판, 문구는 모두 가상으로 만든 오리지널입니다.
