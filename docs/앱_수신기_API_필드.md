# 앱 ↔ 수신기 API 필드

> **이 문서로 알 수 있는 것**: 앱과 수신기가 주고받는 메시지마다의 필드 이름, 단위, 뜻, 예시 JSON.
> 보내는 순서, 조각을 나누는 법, 오류 처리는 [API 계약](앱_수신기_API_계약.md)에 있다. 두 문서가 함께 하나의 계약이다.
> **상태**: 2026-12-23 기준 **초안**. 수신기 데몬은 이 문서대로 답한다. BLE 시험(U31)을 한 뒤에 계약과 함께 확정한다.

- 예시가 둘이면 위가 요청의 `body`, 아래가 답이다.
- 목록 필드(`desks` 같은 것)를 빼면 수신기는 빈 목록으로 본다. 다른 필드는 빠지면 `bad_request`다.
- 좌표와 단위는 [계약 1절](앱_수신기_API_계약.md#1-먼저-알아-둘-것)을 따른다. 길이는 m, 각도는 도(°), 시간은 초다.
- 서버에 저장하는 값은 [서버 스펙](https://github.com/DeteCam/docs/blob/main/specs/001-server-cloud/spec.md) 6절에 같은 이름으로 있다. 이름을 바꾸면 서버 스펙도 같이 고친다.
- U로 시작하는 번호는 [위험과 확인할 것](https://github.com/DeteCam/docs/blob/main/design/위험과_확인할_것.md)의 항목이다.

## 1. `GET /api/v1/status`

| 필드 | JSON | 뜻 |
|---|---|---|
| 일련번호 | `serial` | 수신기마다 하나 |
| 펌웨어 판 | `firmware` | CM4 데몬 `daemon`과 Pico `pico`의 버전. Pico가 답하지 않으면 `pico`는 `null` |
| 켜진 시간 | `uptime_s` | 데몬이 시작한 뒤 지난 시간(초). 데몬만 다시 켜져도 점검을 잃으므로 CM4가 켜진 시간이 아니다 |
| 전압 상태 | `throttled` | CM4의 전압 부족 기록(`vcgencmd get_throttled` 값) |
| 부품 상태 | `ax210`, `switch`, `nod` | AX210, 안테나 스위치, 머리 구동의 상태. `ok`(정상) 또는 `fault`(이상) |
| 머리 각도 | `nod_angle` | 기울기 센서(ADXL345)로 읽은 각도. Pico가 답하지 않으면 `null` |
| 판별 모델 | `model` | 버전과 sha256. 아직 받은 모델이 없으면 `null` |
| 보정표 | `calibration` | 가진 보정표의 목록. 대역, 채널, 놓는 면마다 하나다. 없으면 빈 목록 |

```json
{"serial": "DC-01", "firmware": {"daemon": "0.1.0", "pico": "0.1.0"}, "uptime_s": 312, "throttled": "0x0",
 "ax210": "ok", "switch": "ok", "nod": "ok", "nod_angle": 0.1, "model": {"version": "0.1.0", "sha256": "..."},
 "calibration": [{"band": "2.4", "channels": [1], "surface": "dielectric", "version": "1", "sha256": "..."}]}
```

- Pico가 답하지 않으면 `switch`와 `nod`도 `fault`가 된다. 이때도 필드는 빼지 않는다. 앱은 `null`을 그대로 서버에 올려 고장 난 채 마친 점검도 남긴다.
- 보정표 하나에는 대역 `band`, 그 표를 쓰는 채널 `channels`, 놓는 면 `surface`(7절의 값), `version`, `sha256`이 있다.
- 보조배터리 잔량은 없다. 배터리와 데이터 선이 없어 읽을 수 없다. 점검 전에 배터리의 표시등을 본다.

## 2. `PUT /api/v1/model`

| 필드 | JSON | 뜻 |
|---|---|---|
| 버전 | `version` | 서버에 등록된 모델의 버전 |
| 해시 | `sha256` | 모델 파일의 sha256. 16진수 64자 |
| 파일 | `data` | 모델 파일을 base64로 바꾼 글. 바꾸기 전의 크기가 512 kB까지다 |

```json
{"version": "0.1.0", "sha256": "ca56847038f3f329524caec5a86e14865f49918d68094c90dd021a5e67b927f6", "data": "bW9kZWwgZmlsZQ=="}
{}
```

- 파일의 형식은 결정 트리를 적은 JSON이다([ai SPEC-001](https://github.com/DeteCam/ai/blob/main/specs/001-camera-classifier/spec.md) 4절). 앱은 내용을 읽지 않고 그대로 넘긴다.
- 수신기는 `sha256`이 받은 파일과 맞고 읽을 수 있는 모델일 때만 바꾼다. 아니면 `bad_request`로 답하고 앞의 모델을 그대로 쓴다.
- 예시의 파일은 글자 열 개(`model file`)짜리다. 가짜 수신기는 내용을 보지 않아 이런 파일도 받는다.
- 한도를 넘으면 `too_large`다. 언제 보내는지는 [계약 7절](앱_수신기_API_계약.md#7-판별-모델과-보정표)에 있다.

## 3. `POST /api/v1/inspection`

| 필드 | JSON | 뜻 |
|---|---|---|
| 점검 번호 | `inspection_id` | 앱이 만든 UUID. 서버의 점검 번호로도 쓴다 |
| 폰 시각 | `phone_time_ms` | 수신기는 시계를 이 값에 맞춘다 |

```json
{"inspection_id": "7c0e2f4a-5b1d-4e8f-9a36-1d2c3b4a5f60", "phone_time_ms": 1798020000000}
{"inspection_id": "7c0e2f4a-5b1d-4e8f-9a36-1d2c3b4a5f60"}
```

- 수신기는 지난 자리와 결과를 비우고, 기기 번호 `device_id`와 해시에 섞을 소금값을 새로 만든다.
- 같은 번호가 다시 오면 비우지 않고 시계만 맞춘다.

## 4. `PUT /api/v1/room`

| 필드 | JSON | 뜻 |
|---|---|---|
| 공간 종류 | `space` | `exam`(시험실), `lodging`(숙소), `toilet`(화장실), `changing`(탈의실), `bath`(목욕탕) |
| 방 크기 | `size` | 가로, 세로, 높이. 가로는 `planes`의 첫 벽에 수직인 길이, 세로는 그 벽을 따라 잰 길이다 |
| 면 | `planes` | 종류 `type`(`wall`, `ceiling`, `floor`), 면 위의 한 점 `point`, 방 안쪽을 보는 길이 1의 방향 `normal` |
| 가구 윗면 | `furniture_tops` | 윗면의 꼭짓점 `points`. 시험실 밖에서만 |
| 벽 거치대 자리 | `wall_spots` | 거치대를 붙일 수 있는 벽 위의 점. 시험실 밖에서만 |
| 가리는 면 | `obstacles` | 방 안에 선 칸막이와 키 큰 가구의 세로 면. 네 꼭짓점 `points`. 없으면 빈 목록. 시험실 밖에서만 |
| 책상 후보 | `desks` | 폰이 자동으로 찾은 책상의 한가운데 `x`, `y`, `z`. 시험실에서만 |

```json
{"space": "lodging", "size": [4.4, 5.2, 2.5],
 "planes": [{"type": "wall", "point": [0.0, 2.6, 1.2], "normal": [1.0, 0.0, 0.0]},
  {"type": "wall", "point": [2.0, 0.0, 1.1], "normal": [0.0, 1.0, 0.0]},
  {"type": "floor", "point": [1.0, 1.0, 0.0], "normal": [0.0, 0.0, 1.0]}],
 "furniture_tops": [{"points": [[1.6, 2.0, 0.75], [2.2, 2.0, 0.75], [2.2, 2.6, 0.75], [1.6, 2.6, 0.75]]}],
 "wall_spots": [{"x": 0.0, "y": 3.4, "z": 1.2, "yaw": 0.0}, {"x": 0.0, "y": 3.4, "z": 1.9, "yaw": 0.0}],
 "obstacles": [{"points": [[3.8, 0.0, 0.0], [3.8, 1.2, 0.0], [3.8, 1.2, 2.0], [3.8, 0.0, 2.0]]}], "desks": []}
```

예시에는 꼭 있어야 하는 면 셋과 가구 하나만 적었다. 답은 `{}`이다. 다시 보내면 앞의 지도를 바꾸고, 이미 잰 자리가 있으면 다시 계산한다([계약 4절](앱_수신기_API_계약.md#4-한-자리를-재는-순서)).

- **`planes`에는 면 셋이 꼭 있어야 한다.** 첫 벽, 그 벽에 직각인 벽 하나, 바닥이나 천장 하나다. 수신기는 이 셋으로 방의 방향과 모서리를 찾는다. 하나라도 없으면 `bad_request`로 답한다. 벽을 더 보내면 방향과 모서리가 정확해진다.
- **폰은 놓을 수 있는 곳을 모두 보내고, 다음 자리는 수신기가 고른다**(11절).
- **가구 윗면**은 높이 0.30 ~ 2.00 m, 크기 0.25 × 0.15 m 이상인 것을 보낸다.
- **벽 거치대 자리**는 흡착판이 붙는 타일이나 유리 벽에서만 보낸다. 벽지나 페인트 벽뿐이면 빈 목록을 보낸다. 벽과 칸막이를 따라 1.2 m마다, 높이 1.2 m와 1.9 m에 하나씩 둔다. 칸막이는 양쪽 면에 둔다. `x`, `y`는 그 면 위의 점이고 `z`는 고리 중심의 높이다. `yaw`는 그 면을 등지고 앞을 보는 방향이다. 고리 중심은 벽에서 0.175 m 나온다(거치대의 설계 치수).
- **가리는 면**은 폭 0.4 m 이상이고 윗변이 바닥에서 1.0 m보다 높은 세로 면이다(시작값). 방의 벽은 `planes`에만 적는다. 수신기는 다음 자리에서 추정 위치가 곧게 보이는지 따질 때 쓴다. 빈 목록이면 가리는 것이 없다고 본다. 칸막이의 반사까지 위치 계산에 넣을지는 계산한 뒤에 정한다(U24).
- **방 크기**는 25 cm 안으로 잰다([SPEC-002](../specs/002-room-map-and-ar-display/spec.md) FR-1). 위치 계산은 이 오차를 표준편차 15 cm(높이 7.5 cm)로 가정했다.
- 좌석 배치도와 응시자 자리는 보내지 않는다(요구사항 R10).

## 5. `GET /api/v1/devices`

| 필드 | JSON | 뜻 |
|---|---|---|
| 훑는 상태 | `scan` | 주변 채널을 훑는 중이면 `state`가 `running`이고 남은 시간 `eta_s`가 있다. 끝나면 `done` |
| 임시 번호 | `device_id` | 이 점검 안에서 기기를 가리키는 번호 |
| 대역, 채널 | `band`, `channel` | `"2.4"` 또는 `"5"`, 기기가 쓰는 Wi-Fi 채널 |
| 제조사 번호 | `oui` | MAC 앞 3바이트 |
| 해시 | `mac_hash` | 소금값을 섞은 MAC의 해시. 같은 점검 안에서만 같은 기기를 가리킨다 |
| 초당 패킷 수 | `pps` | 훑는 동안 받은 값 |
| 특징 | `features` | 판별에 쓴 숫자 25개, 유효 숫자 네 자리. 차례는 ai 코드의 `FEATURE_NAMES`와 같다 |
| 카메라 확률 | `camera_prob` | 0에서 1 |
| 판정 | `judged` | `camera`(카메라 의심), `unsure`(애매함), `other`(카메라 아님) |
| 근거 | `reasons` | 왜 그렇게 보았는지 |
| 방향을 잴 수 있나 | `csi_available` | CSI를 얻을 수 없는 기기면 `false` |

훑는 중의 답과 다 훑은 뒤의 답이다.

```json
{"scan": {"state": "running", "eta_s": 40}, "devices": []}
{"scan": {"state": "done"}, "devices": [{"device_id": 3, "band": "2.4", "channel": 6, "oui": "ab:cd:ef", "mac_hash": "5f2c9e01b7d4a833",
 "pps": 28.4, "features": [0.93, 0.93], "camera_prob": 0.91, "judged": "camera", "reasons": ["올림 위주"], "csi_available": true}]}
```

- `running`이면 `devices`에는 그때까지 찾은 기기만 있다. 앱은 `eta_s`초와 30초 가운데 짧은 쪽 뒤에 다시 묻는다. 수신기는 데이터가 오가는 채널마다 30초씩 머물며 찾는다.
- **처음 한 바퀴는 몇 분 걸린다.** 데이터가 오가는 채널이 열 곳이면 약 5분 40초다(계산값). 다 훑기 전에도 찾은 기기를 잴 수 있다. 재는 동안에는 훑지 않고, 끝나면 처음 채널부터 다시 훑는다.
- 한 번 다 훑으면 `done`이 된다. 그 뒤에도 수신기는 쉬는 동안 계속 훑어 값을 새로 고친다.
- 카메라 확률이 높은 차례로 120대까지 보낸다. 답 하나의 한도(64 kB)를 넘지 않으려는 것이다.
- 예시의 `features`는 앞 두 개만 적었다.
- **MAC 원본은 보내지 않는다.** 화면에는 제조사와 임시 번호를 보인다.

## 6. `POST /api/v1/stimulus`

자극의 종류 `kind`(`light` 조명, `motion` 움직임)와 시작 `start_ms`, 끝 `end_ms`를 폰 시각으로 보낸다. 답은 `{}`이다. 시험실 밖에서만 쓴다.

```json
{"kind": "light", "start_ms": 1798020060000, "end_ms": 1798020065000}
```

## 7. `POST /api/v1/spots`

| 필드 | JSON | 뜻 |
|---|---|---|
| 자리 번호 | `seq` | 점검 안에서 몇째 자리인가 |
| 수신기 위치 | `x`, `y`, `z` | 머리가 0°일 때 고리 중심의 자리 |
| 방향, 기울기 | `yaw`, `pitch`, `roll` | 앞면이 보는 방향과 받침의 기울기(계약 1절) |
| 자세 오차 | `pose_error` | 추정한 표준편차. 수평 위치 `xy`, 높이 `z`, 방향 `yaw`, 기울기 `tilt`(pitch · roll 각각) |
| 놓인 곳 | `kind` | `furniture`(가구 위) 또는 `wall_mount`(벽 거치대) |
| 놓인 면 | `surface` | `dielectric`(유전체) 또는 `metal`(금속). 보정표를 고르는 데 쓴다 |

```json
{"seq": 1, "x": 0.42, "y": 1.10, "z": 0.95, "yaw": 92.0, "pitch": 0.6, "roll": -0.4,
 "pose_error": {"xy": 0.05, "z": 0.025, "yaw": 1.5, "tilt": 1.0}, "kind": "furniture", "surface": "dielectric"}
{"seq": 1}
```

- 방 지도를 보낸 뒤에 등록한다. 같은 번호를 다시 보내면 그 자리를 바꾼다. 이미 잰 자리면 다시 계산한다.
- 받침 앞면의 표식을 찍어 구한다. 표식에서 고리 중심까지의 거리는 [표식 배치 파일](https://github.com/DeteCam/receiver/blob/main/hardware/ar_markers/ar_marker_layout.json)에 있다.
- **머리의 앞뒤 각도는 수신기의 기울기 센서 값만 쓴다.** 중력을 기준으로 재므로 받침의 기울기가 이미 들어 있다. `pitch`는 더하지 않고, 두 값이 맞는지 볼 때만 쓴다.
- `roll`은 수신기가 알리지 않으므로 폰이 잰 이 값을 쓴다.

## 8. `POST /api/v1/measure`와 `GET /api/v1/measure/{id}`

시작할 때 측정 번호 `measure_id`, 자리 번호 `spot`, 대상 기기 `device_id`를 보낸다. 대상은 한 번에 한 대다. 수신기는 예상 시간 `expected_s`와 최대 시간 `max_s`를 답한다.

| 결과 필드 | JSON | 뜻 |
|---|---|---|
| 번호 | `measure_id`, `spot`, `device_id` | 시작할 때 보낸 값 |
| 상태, 남은 시간 | `state`, `eta_s` | 계약 4절의 표. `eta_s`는 결과가 나올 때까지 남은 초의 추정. 끝나면 0 |
| 실패 이유 | `fail_reason` | `failed`일 때만 아래 값 가운데 하나. 실패를 숨기지 않는다 |
| 지도 퍼짐 | `map_spread_deg` | 이 자리 지도의 방위각 퍼짐(°). 클수록 믿기 어렵다 |
| 믿을 만한 정도 | `confidence` | `high`(믿을 만함) 또는 `low`(믿기 어려움) |

| `fail_reason` | 뜻 |
|---|---|
| `no_signal` | 대상 기기의 신호가 없었다 |
| `few_packets` | 패킷이 모자랐다 |
| `head_stuck` | 머리가 걸려 자세를 맞추지 못했다 |
| `undervoltage` | 전압이 모자랐다 |
| `compute` | 재기는 했지만 계산에 실패했다 |
| `internal` | 재는 도중 수신기의 프로그램에 문제가 생겼다 |

`fail_reason`은 끝난 뒤(`done`, `failed`)에만 있고 `done`이면 `null`이다. 퍼짐과 `confidence`는 `done`에만 있다. 주고받는 예는 [계약 4절](앱_수신기_API_계약.md#4-한-자리를-재는-순서)에 있다.

방향은 이 답에 없다. 한 자리에서 잰 방향은 크게 틀릴 수 있어 합친 결과(10절)에서만 낸다.

## 9. `POST /api/v1/calibrate`

현장 각도 맞춤이다. 위치를 아는 송신기의 신호로 수신기가 놓인 방향을 고친다. 순서는 계약 4절과 같고 결과는 `GET /measure/{id}`로 받는다. 아래는 차례로 요청, 답, 결과다.

```json
{"measure_id": 4, "spot": 1, "transmitters": [{"device_id": 5, "x": 2.0, "y": 2.4, "z": 0.8}]}
{"measure_id": 4, "expected_s": 20, "max_s": 40}
{"measure_id": 4, "spot": 1, "state": "done", "eta_s": 0, "fail_reason": null, "yaw": 90.6}
```

- `transmitters`는 송신기 한두 개의 기기 번호와 좌표다. 점검자의 폰은 Wi-Fi를 끄므로 다른 폰이나 무선 어댑터를 쓴다.
- 수신기는 그 자리의 방향을 답의 `yaw`로 바꾼다. 앱도 서버에 올릴 때 이 값을 쓴다. 그 자리에서 이미 잰 측정이 있으면 다시 계산한다.

## 10. `GET /api/v1/result`

대상 기기를 `{"device_id": 3}`으로 묻는다.

| 필드 | JSON | 뜻 |
|---|---|---|
| 대상 기기 | `device_id` | 물은 기기 |
| 3차원 위치 | `x`, `y`, `z` | 높이를 포함한 추정 위치 |
| 방향 | `azimuth`, `elevation`, `from_spot` | 가장 믿을 만한 자리에서 그 위치를 본 수평 · 수직 방향과 그 자리 번호 |
| 의심 구역 | `zone` | 상자의 두 모서리 `min`, `max`. 상자는 앱의 좌표축과 나란하다(모양은 초안) |
| 합친 지도 퍼짐 | `map_spread_m` | 합친 지도의 위치 퍼짐(m) |
| 믿을 만한 정도 | `confidence` | `high` 또는 `low` |
| 의심 책상 | `suspect_desks` | 의심이 큰 차례로 여덟 곳까지(시작값). 좌표는 보낸 `desks`와 같다. 시험실에서만 |
| 추정기 판 | `method_ver` | 위치를 계산한 프로그램의 버전 |
| 안내 | `advice` | `stop`(멈춤) 또는 `next`(다음 자리) |

```json
{"device_id": 3, "x": 2.31, "y": 3.02, "z": 2.20, "azimuth": 41.0, "elevation": 12.5, "from_spot": 2,
 "zone": {"min": [1.9, 2.6, 1.8], "max": [2.7, 3.4, 2.5]}, "map_spread_m": 0.21, "confidence": "high",
 "suspect_desks": [], "method_ver": "0.1.0", "advice": "stop"}
```

- 수신기는 방의 축으로 계산한 상자를 앱의 좌표축으로 옮긴다. 벽이 앱의 축과 어긋난 방에서는 그 상자를 감싸는 상자가 되어 조금 커진다.
- 시험실에서는 앞벽 두 자리를 앱의 순서대로 모두 잰다(계약 5절). `advice`는 한 자리만 쟀으면 `next`, 두 자리를 다 쟀으면 `stop`이다.

**의심 책상을 여덟 곳까지 보내는 이유.** 폰은 빈 책상인지 묻지 않는다(R10). 감독관이 순위대로 위에서부터 보며 빈 책상을 건너뛴다. 합격 기준의 "의심 책상 3곳"은 사람이 앉은 책상만 센 3곳이다. 계산에서는 여덟 곳이면 충분했다. 앉은 책상 3곳 안에 든 카메라 가운데 여덟째 밖으로 밀린 것은 360대 가운데 1대였다([위치 추정 계산 결과](https://github.com/DeteCam/receiver/blob/main/simulation/결과_위치_추정.md) 3.5절).

## 11. `GET /api/v1/next`

근접 측정의 다음 자리를 `{"device_id": 3}`으로 묻는다. 시험실 밖에서만 쓴다.

| 필드 | JSON | 뜻 |
|---|---|---|
| 대상 기기 | `device_id` | 물은 기기 |
| 추정 위치 | `estimate` | 지금까지 합친 위치 |
| 다음 자리 후보 | `candidates` | 좋은 차례로 다섯 곳까지. 좌표, 앞면 방향 `yaw`, 놓는 곳 `kind`(7절), 고리 중심에서 추정 위치까지의 수평 거리 `distance` |
| 멈춤 여부 | `stop` | 더 재지 않아도 되면 `true` |
| 움직인 거리 | `moved` | 마지막 자리를 더했을 때 추정이 움직인 거리(m). 한 자리만 쟀으면 `null` |
| 잰 자리 수 | `spots_measured` | 지금까지 잰 자리의 수 |

```json
{"device_id": 3, "estimate": {"x": 2.3, "y": 3.0, "z": 2.2}, "candidates": [{"x": 1.9, "y": 2.3, "z": 0.75, "yaw": 60.3, "kind": "furniture", "distance": 0.8}],
 "stop": false, "moved": 0.42, "spots_measured": 3}
```

- **좌표의 뜻**: 가구 위면 받침을 놓을 윗면의 점이다. 벽 거치대면 앱이 보낸 `wall_spots`의 점이라 `z`가 고리 중심의 높이다. 받침 바닥은 고리 중심보다 0.24 m 아래다.
- **고르는 곳**: 앱이 보낸 `furniture_tops`와 `wall_spots`에서만 고른다. 이미 잰 자리에서 0.35 m 안의 자리는 뺀다.
- **거리가 먼저다.** 추정 위치에서 수평으로 0.5 ~ 1.3 m 떨어진 자리에서 고른다. 없으면 0.3 ~ 2.0 m로 넓히고, 그래도 없으면 남은 자리 전체에서 고른다.
- **보이는 자리가 그다음이다.** 그 거리 안에서 추정 위치가 곧게 보이는 자리를 앞세운다. 보이는지는 `obstacles`로 따진다. 하나도 보이지 않으면 보이지 않는 자리에서 고른다.
- **멈추는 때**: 가까운 자리를 2곳 잰 뒤부터 본다. `moved`가 0.3 m 이하면 멈춘다. 가까운 자리를 4곳 재면 더 재지 않는다. 고를 자리가 하나도 남지 않아도 멈춘다.
- `stop`이 `true`면 `candidates`는 빈 목록이다.

고르는 차례의 나머지는 [ai SPEC-002](https://github.com/DeteCam/ai/blob/main/specs/002-map-aware-direction/spec.md)의 S9에, 이 규칙으로 계산한 결과는 [놓을 수 있는 자리의 결과](https://github.com/DeteCam/receiver/blob/main/simulation/결과_놓을_수_있는_자리.md)에 있다.

## 12. `POST /api/v1/power`와 `/ws/v1/live`

```json
{"action": "shutdown"}
{"off_after_s": 30}
```

- 수신기는 답한 뒤 기록을 닫고 CM4를 끈다. 앱은 답을 받은 때부터 `off_after_s`초를 세고 나서 "받침 앞면 스위치를 내리세요"를 띄운다.
- BLE는 그보다 먼저 끊길 수 있다. 끊긴 것을 다 꺼진 것으로 보지 않는다. 답을 받기 전에 끊기면 그때부터 30초를 센다.
- 경보는 새로 의심되는 카메라의 번호 `{"device_id": 5}`다. 처음 훑는 동안에도 온다.
