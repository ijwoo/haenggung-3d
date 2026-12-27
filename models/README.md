# GLB 슬롯
이 폴더에 아래 이름으로 GLB 를 넣고 새로고침하면 프로시저럴 모델 대신 바로 사용됩니다. (`npm run build` 전에 넣으면 dist 에도 포함)

| 파일 | 자동 맞춤 크기 | 방향 |
|---|---|---|
| bike.glb | 가장 긴 변 1.72m | +X 진행 |
| pole.glb | 높이 10m | 전선 가로대가 X 축 |
| lamp.glb | 높이 5.2m | 암이 +X |
| tree.glb | 높이 7.5m | - |
| ac_unit.glb | 가장 긴 변 0.85m | 정면 +Z |

크기·회전은 `src/slots.ts` 의 `SLOTS` 에서 조정합니다. Draco/Meshopt 압축 GLB 는 지원하지 않으니 비압축으로 받으세요.
수천 개가 인스턴싱되므로 tree·ac_unit 은 5천 폴리곤 이하를 권장합니다.
Sketchfab CC BY 모델은 저작자 표기가 필요합니다. 사용한 모델의 제목·작가·URL 을 여기에 적어 두세요.
