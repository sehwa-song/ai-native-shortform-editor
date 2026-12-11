# Edit plan / REST contract

Step 1은 single-process local API다. [JSON Schema](edit-commands.schema.json)는 runtime schema와 test로 일치 여부를 검사한다.
Core와 API response에는 source path 대신 `assetId`를 사용한다. 파일 locator는 server catalog에만 보관한다.

Plan은 command array이며 모든 command가 **동일한 base `projectRevision`**을 가진다.
`in`/`out`/`at`은 **source seconds**, `out`은 exclusive다. `at`은 clip 내부의 절대 source 시각이다.
`move.toIndex`는 이동 후 timeline의 zero-based index다. `add_clip`은 마지막에 추가한다.
`import_asset`은 ffprobe로 등록된 catalog asset만 허용한다. Plan에서 path·duration을 지정할 수 없다.
Command shape와 unknown fields는 Schema, asset 존재·source bounds·ID 중복·revision은 core가 검증한다.
빈 plan과 500개 초과 plan은 거절한다. 각 command 이후 timeline이 유효해야 한다.
Clip 길이는 최소 1 output frame(1/30s, 1e-6 여유)이다. 더 짧은 trim/split은 거절한다.

```json
[
  {"type":"add_clip","projectRevision":1,"clipId":"intro","assetId":"REGISTERED_ASSET_ID","in":0.5,"out":4},
  {"type":"split","projectRevision":1,"clipId":"intro","newClipId":"intro-right","at":2},
  {"type":"move","projectRevision":1,"clipId":"intro-right","toIndex":0}
]
```

`dryRun(project, plan, catalog)`은 `{diff, after}`를 반환하며 project/history를 변경하지 않는다.
`apply(...)`는 전체 검증 후 `{project, diff}`를 반환한다. Revision은 plan당 1 증가한다.
API는 private candidate를 atomic temp-file rename으로 저장한 뒤 응답한다. 실패한 plan은 JSON·history를 변경하지 않는다.
Undo/redo는 assets·timeline snapshot을 복구하고 revision은 항상 1 증가한다. 새 apply는 redo를 비운다.
Catalog는 undo에도 보존되어 import undo 뒤 redo 또는 재import가 가능하다.
`set_caption`은 clip metadata stub이며 Step 1 export에 burn-in하지 않는다.

| Method / path (`/api` prefix) | Request / response |
| --- | --- |
| POST `/projects` | `{name}` → project (201) |
| GET `/projects/:id` | project (history 포함, source path 제외) |
| POST `/projects/:id/assets/register` | `{path,projectRevision}`; `MEDIA_DIR` 내부 local file만 허용, ffprobe 후 import → `{asset,project}` (201) |
| POST `/projects/:id/assets/upload?projectRevision=N` | Multipart file 1개, 최대 2GiB; ffprobe 후 import → `{asset,project}` (201) |
| POST `/projects/:id/plans` | `{mode:"dry-run" 또는 "apply",plan:[...]}`; dry-run은 `{projectRevision,diff,after}`, apply는 `{project,diff}` |
| POST `/projects/:id/undo` 또는 `/redo` | `{projectRevision}` → project |
| POST `/projects/:id/export` | `{projectRevision,preset:"draft" 또는 "final",encoder:"h264_nvenc" 또는 "libx264"}` → verified result와 download URL |
| GET `/projects/:id/exports/:exportId` | 검증 완료 MP4 stream. 단일 `Range` 요청은 206 (preview seek) |
| GET `/health` | `{ok,gpuUUID,mediaRoot,pid,uptimeSeconds}` — 현장 operator 확인용 |

Stale revision은 HTTP 409, 없는 project/export는 404, invalid request/plan/media는 400, 서버 내부 I/O 오류는 500이다.
Error body는 `{error, code?, commandIndex?}`다. `code`는 `STALE_REVISION`(409, message에 current revision 포함),
`INVALID_SHAPE`(schema 위반; 해당 command의 variant 기준 field 오류), `INVALID_COMMAND`(core 검증 실패)이며,
`commandIndex`는 실패한 zero-based command 위치다(plan 전체 shape 오류는 `null`). Planner는 이 값으로 해당 command만 수정해 재제출한다.
Export는 요청 시점 revision의 immutable snapshot을 사용하며 result에 그 revision을 반환한다.
Output timing은 `outputSegments()`가 정의한다. Clip 경계를 누적 timeline에서 30fps frame으로 반올림하므로 clip 수와 무관하게 총 오차 ≤1 frame이며,
각 segment는 video frame 수·audio sample 수가 정확히 같다(Step 2 caption remap은 이 함수를 사용한다). 검증 허용 오차는 2/30s 고정이다.
Export는 process 안에서 한 번에 하나씩 queue로 실행한다. Render timeout은 max(180s, 3s×output 초+60s)다.
자동 fallback은 NVENC 실패 후 CPU render를 한 번 실행한다. 실제 encoder·fallback 여부·compact 사유와 ffprobe 수치를 반환한다.
Silent source에는 무음 audio를 생성한다. Input audio는 stereo 48kHz AAC로 재인코딩한다.
Caption·전환·배속·multi-track은 아직 render 범위가 아니다.
