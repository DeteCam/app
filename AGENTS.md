# app 작업 규칙

> **이 문서로 알 수 있는 것**: app 저장소에만 해당하는 규칙. 목표, 요구사항, 검증 · 문서 규칙은 [docs의 AGENTS.md](https://github.com/DeteCam/docs/blob/main/AGENTS.md)가 기준이다.

## 먼저 읽을 것

1. [docs README](https://github.com/DeteCam/docs/blob/main/README.md): 무엇을 만들고 어디까지 왔나
2. [docs AGENTS.md](https://github.com/DeteCam/docs/blob/main/AGENTS.md): 목표와 지킬 것
3. [할 일](https://github.com/DeteCam/docs/blob/main/할_일.md): 지금 할 일과 기다리는 것
4. [설계 한눈에](https://github.com/DeteCam/docs/blob/main/design/설계_한눈에.md): 앱이 왜 다음 자리를 안내하고, 재는 동안 연결을 끊는지
5. 이 저장소의 [README](README.md), [만드는 계획](specs/001-receiver-control/plan.md), [앱과 수신기의 API 계약](docs/앱_수신기_API_계약.md)과 [필드](docs/앱_수신기_API_필드.md)

## 이 저장소의 규칙

1. **재는 동안 사용자를 움직이게 하지 않는다(R3).** 걷거나 폰을 들고 움직이는 기능을 넣지 않는다. 사람은 수신기를 옮길 때만 움직인다.
2. **좌석 정보를 입력받지 않는다(R10).** 배치도, 응시자 자리, 책상 좌표가 그 예다. 책상 후보는 폰 AR이 현장에서 자동으로 찾는다.
3. **결과는 "확정"이 아니라 "의심"으로 보여 준다.** 얼마나 믿을 만한지도 함께 보여 준다. 의심 구역은 실제 카메라를 포함한 비율과 구역의 크기를 함께 평가한다.
4. 앱과 수신기는 [API 계약](docs/앱_수신기_API_계약.md)과 [필드 문서](docs/앱_수신기_API_필드.md)에 적은 대로만 주고받는다. 둘을 바꾸면 receiver와 [server](https://github.com/DeteCam/server)의 코드, [서버 스펙](https://github.com/DeteCam/docs/blob/main/specs/001-server-cloud/spec.md)도 함께 고친다. 서버 DB가 같은 이름을 쓰기 때문이다.
5. 앱은 위치를 계산하지 않고 다음 자리도 고르지 않는다. 둘 다 수신기가 한다. 앱은 받은 값을 보여 준다.
6. 앱과 서버는 server의 [`openapi.json`](https://github.com/DeteCam/server/blob/main/openapi.json)대로만 주고받는다. 올리는 차례와 거절당했을 때 할 일은 [SPEC-003](specs/003-server-sync/spec.md)에 있다. 점검하는 동안에는 서버를 부르지 않는다.
7. 실측하지 않은 정확도 숫자를 화면이나 문서에 넣지 않는다.
8. 커밋과 PR에 AI 도구 흔적을 남기지 않는다.
