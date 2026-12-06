# neon-city-racer

**Blade Runner Style Neon City Racer** — NEON CANAL: City Pop Night Flight

블레이드 러너풍 수로 도시를 시티팝 감성으로 재해석한 three.js + GLSL 셰이더 웹 체험입니다.
`index.html` 하나로 동작하며, 크롬에서 파일을 열고 **▶ PLAY**를 누르면 바로 시작합니다. (three.js·웹폰트를 CDN에서 불러오므로 인터넷 연결 필요)

![screenshot](screenshot.png)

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

## 특징

- 가로·세로로 끝없이 반복되는 격자형 수로 도시 (메가 구조물, 비틀린 타워, 팔각 타워, 쌍둥이 타워 등)
- 물 반사, 네온 간판, 홀로그램, 애니메이션 LED 전광판, 연기·증기 파티클, 비, 번개
- 1층 상점가, 공중 부유 상점, 가로수, 가로등, 자판기, 비행차 교통
- 블룸 · 시티팝 색보정 · VHS 후처리
- Web Audio로 실시간 합성하는 시티팝 루프 (외부 음원 없음)

간판과 광고의 브랜드·문구는 모두 가상으로 만든 오리지널입니다.
