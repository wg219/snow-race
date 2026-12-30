# 눈길 질주

브라우저에서 바로 실행되는 3D 레이싱 게임입니다. 탈것 15종으로 맵 11개를 달립니다. 벽과 천장을 달리는 중력 도시, 바닷속 용궁 마을, 매번 길이 바뀌는 랜덤 코스가 있습니다.

지름길, 도로 붕괴, 날씨 변화, 차량 튜닝, 충돌 감속이 들어 있습니다.

모드: 레이스, 아이템전(E 키), 다섯 괴수(이무기, 대왕문어, 흑룡, 왕지네, 폭군룡) 중 하나가 쫓아오는 보스 추격전. 폰에서는 왼쪽 화면을 밀어 조종합니다.

바로 실행: https://wg219.github.io/snow-race/

## 실행

웹 서버로 이 폴더를 열면 됩니다. 파일을 더블클릭하면(`file://`) 모델을 불러오지 못합니다.

```
python -m http.server 8000
```

그다음 `http://localhost:8000` 을 엽니다. 설치나 빌드 과정은 없습니다.

## 조작

| 동작 | PC | 휴대폰 |
|---|---|---|
| 운전 | 방향키 / WASD | 왼쪽·오른쪽 버튼 (가속 자동) |
| 부스터 | 스페이스 | 부스트 버튼 |
| 드리프트 | 감속하며 방향 전환 | 감속 + 방향 버튼 |
| 시점 / 멈춤 | C / P | - / 멈춤 버튼 |

## 파일

- `index.html`: 게임 전체 코드 (맵은 `MAPS`, 탈것은 `VEH` 배열)
- `car-data.js`, `dino-data.js`, `dragon-data.js`: 3D 모델 데이터
- `img/`: 하늘, 지면, 나무, 비늘 이미지

## 출처

- 콘셉트 GT 차체와 휠: [Car Concept](https://github.com/KhronosGroup/glTF-Sample-Assets/tree/main/Models/CarConcept), Khronos Group, CC BY 4.0 (경량화·수정)
- 하늘과 지면: Poly Haven, ambientCG (CC0)
- 나무: [EZ-Tree](https://github.com/dgreenheck/ez-tree) (MIT)로 생성
- 3D 엔진: [Three.js](https://threejs.org) (MIT)
