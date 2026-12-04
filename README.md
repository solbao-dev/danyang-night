# 밤에도 열린다냥 · 단양 밤구경 메타버스

남한강이 감싼 단양읍에 해가 지면 열리는 '열 번째 구경'을 3D로 둘러보는 웹앱입니다.

## 무엇을 보여 주나
드론 시점으로 단계마다 밤이 넓어지는 과정을 보여 줍니다. 자동 재생(▶)은 7단계 전체가 약 1분에 끝납니다.

1. 단양읍: 말굽처럼 휘감아 흐르는 남한강과 읍내
2. 18:00 점등: 강 건너 달맞이길 경관가로등 78주(단양 심볼마크 모양)
3. 1단계 · 2027: 수변특설무대 광장 토요 야시장(매대 12동)
4. 2단계 · 2028: 수변로 명품거리 강변 포장마차 30곳(약 0.7km)
5. 3단계 · 2029: 고수대교 ↔ 상진 수변무대 2.2km 밤 산책길, 등불배, 장미터널
6. 2030~: 못골 · 옛 KBS 부지(예정지, 경계 추정)
7. 전체 조망

## 바로 가기

**▶ [처음부터 보기 (드론 투어)](https://solbao-dev.github.io/danyang-night/)**

| 단계 | 바로 가기 |
|---|---|
| 단양읍 전경 | [열기](https://solbao-dev.github.io/danyang-night/?step=1) |
| 18:00 점등 · 달맞이길 경관가로등 78주 | [열기](https://solbao-dev.github.io/danyang-night/?step=2) |
| 1단계 · 2027 수변특설무대 야시장 | [열기](https://solbao-dev.github.io/danyang-night/?step=3) |
| 2단계 · 2028 수변로 명품거리 포차 30곳 | [열기](https://solbao-dev.github.io/danyang-night/?step=4) |
| 3단계 · 2029 2.2km 밤 산책길 | [열기](https://solbao-dev.github.io/danyang-night/?step=5) |
| 2030~ 못골 · 옛 KBS 부지 | [열기](https://solbao-dev.github.io/danyang-night/?step=6) |
| 전체 조망 | [열기](https://solbao-dev.github.io/danyang-night/?step=7) |
| 🚶 직접 걸어보기 | [열기](https://solbao-dev.github.io/danyang-night/?walk=1) |

## 조작
- 휴대폰: 한 손가락 = 회전, 두 손가락 = 확대/이동, 미니맵 탭 = 이동. 걷기 모드에서는 왼쪽 조이스틱을 씁니다.
- PC: 드래그 = 회전, 휠 = 확대. 발표할 때는 → / PageDown 키로 다음, ← / PageUp 키로 이전으로 넘깁니다. 프레젠터 리모컨도 그대로 쓸 수 있습니다.
- 주소 뒤에 `?step=3`를 붙이면 3번째 단계에서 바로 시작하고, `?walk=1`을 붙이면 걷기 모드로 시작합니다.

## 배포 (GitHub Pages)
- `index.html`: 앱 전체가 들어 있는 한 파일이며, 이 파일만 있어도 열립니다.
- `manifest.webmanifest`, `icon-*.png`, `apple-touch-icon.png`: 휴대폰 '홈 화면에 추가' 때 쓰는 앱 아이콘
- `sw.js`: 한 번 열어 두면 와이파이가 끊겨도 다시 열립니다(발표장 대비).

