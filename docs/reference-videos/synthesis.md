# Reference videos 종합 분석

[Index / 분석 방법](README.md) · [Project 목표 / P0·P1·P2](../../README.md)


세 영상은 같은 종류의 evidence가 아닙니다. **V1**은 Skills discovery를 위한 promotional short, **V2**는 Final Cut의 organization / generated-media 관리 tutorial, **V3**는 agent 기반 편집 결과를 단계별로 비교한 creator experiment입니다. Product direction은 아직 선택하지 않습니다. 아래 후보와 검증 작업은 논의를 위한 제안 **[추정]**입니다.

## Feature × Video matrix

- **S**: 영상 안의 UI / output 확인. Product 독립 실행 검증은 아님.
- **C**: narration / copy claim만 있음. **E**: concept / workflow 설명. **—**: 확인하지 못함.
- `Fxx`는 각 영상의 feature table 및 `labels.json.features[].id`입니다. 같은 feature의 scope가 영상별로 다를 수 있습니다.

| Feature / workflow | [V1: Skills short](a_MedBjLMfA/README.md) | [V2: Final Cut 관리](UthXRCRqGgA/README.md) | [V3: Claude 실험](Wbrye-4mEuE/README.md) |
| --- | --- | --- | --- |
| Natural language → edit workflow | C F03 / F09 | — | S F02 |
| Plan / review → render approval | — | — | S F03 |
| Cut / silence cleanup / hook reorder | C F03 / F07 | C F06 | S F05 |
| Vertical framing / face centering | — | — | S F04 |
| Captions / translation / emphasis | C F03 | — | S F06 |
| Audio level / SFX / music | C F03 / F07 | C F04 / F06 | S F07 / F20 |
| Reference video analysis | C F04 / F05 / F06 | — | S F15 |
| Word timing / alignment | — | — | C F14 |
| Clip semantic / color analysis | — | — | S F08 |
| Browser research / direction selection | C F09 | — | S F09 / F10 |
| Visual identity / static style frame | C F02 / F04 | — | S F11 |
| Reusable style component library | C F01 / F10 | — | S F16 / F17 |
| Human component selection / requirements | — | — | S F22 / F23 |
| Motion / B-roll / transitions | C F02 / F04 / F07 | — | S F12 |
| 3D graphics generation | C F08 | — | C F21 (output는 보임; stack 미검증) |
| MCP로 asset generation 연결 | — | — | S F18 / F20 |
| Editable project / layers | — | E F01 / S F03 (object 구조; layer 편집 조작 미시연) | S F13 (CapCut transfer에 누락 있음) |
| Library / source organization | — | S F02 / F03 | S F01 / F29 (다른 scope) |
| Generated-media / proxy cleanup | — | S F07–F11 | — |
| Archive / retention / external storage | — | S·C·E F13–F17 | — |
| Low-resolution preview / targeted feedback | — | — | S F26 / F27 |
| Remote monitoring | — | — | C F25 |
| Skill / template로 다음 작업 재사용 | C F10 | — | C F28 / S F30 (다음 clip 검증 없음) |
| MP4 export의 format / failure / retry 검증 | — | — | Output / preview link는 보이나 독립 E2E 검증 없음 |

V2의 screen recording에서 보이는 hierarchy를 우리 web timeline 구현 증거로 해석하지 않습니다. V3의 edited output을 보았다는 사실도 해당 서비스의 command API, render engine, licensing, reliability를 검증했다는 뜻은 아닙니다.

## 공통 패턴과 다른 점

1. **입력보다 output 예시를 먼저 보여 줍니다.** V1은 성과 / 목록, V2는 본문의 문제 preview, V3는 같은 source의 before/after로 시작합니다. 우리 demo도 완성 clip과 짧은 수정 과정을 먼저 보여 주는 구성이 가능합니다 [추정].
2. **Style의 정적 요소와 시간 요소를 분리해야 합니다.** V3의 09:27–12:13에서는 color / typography가 잡힌 뒤에도 framing, B-roll, caption sync가 부족합니다. Reference 분석이 mood board에 머물면 실행할 편집 명령이 부족할 수 있습니다 [추정].
3. **Reusable unit의 경계가 중요합니다.** V1은 Skills 목록, V2는 Library / topic folder, V3는 component IDs / implementation MD를 사용합니다. 우리 제품에서는 project, source asset, timeline command, style preset을 구분해 저장할 근거가 됩니다 [추정].
4. **결과 확인과 수정이 핵심 workflow입니다.** V3의 22:05 이후 human selection과 24:57 이후 preview / feedback이 품질 개선의 중심입니다. 자동 생성 한 번의 만족도보다 수정 가능성과 적용 여부를 보여 주는 것이 중요할 수 있습니다 [추정].
5. **생성 결과와 재생성 가능한 중간 산출물을 구분합니다.** V2의 04:35–05:31은 generated media 관리, V3의 24:57 이후는 low-res preview를 다룹니다. Source 보존, cache 정리, final export lifecycle은 서로 다른 상태로 설계할 후보입니다 [추정].

## Project README의 P0 / P1 / P2와 매핑

README의 우선순위를 변경하거나 구현 완료로 표시하지 않았습니다. 아래는 조사 evidence와 연결한 검증 항목입니다.

| Priority / 기존 목표 | 연결되는 evidence | 다음에 확인할 것 [추정] |
| --- | --- | --- |
| P0: file import / timeline / clip placement | V2 05:31–06:22 object hierarchy, V3 12:13–13:13 CapCut transfer | 사용자 소유 clip을 import하고 source와 timeline instance를 분리. 두 clip의 순서 변경이 save / reload 후 유지되는지 확인 |
| P0: trim / split / preview | V3 02:28–04:48 baseline, V1 F03은 claim | 같은 fixture에서 split / trim을 실행하고 preview와 timeline timecode가 맞는지 확인. 단순히 agent가 성공했다고 말하는지 대신 실제 state diff 확인 |
| P0: MP4 export | V3의 여러 final outputs는 참고만 가능 | source→command→preview→MP4까지 직접 검증. ffprobe duration / dimensions / audio, rendered frame과 preview 일치 여부 확인 |
| P0: natural language → edit commands | V3 03:17–03:58 plan, 23:00대 requirements | 지원 command whitelist와 validation을 만들고 잘못된 time range, asset ID, unsupported request를 실제 engine이 어떻게 처리하는지 확인 |
| P0: URL / style 분석 범위 검증 | V1 F04–F06 claim, V3 16:11–19:21 frame / component analysis | subtitles-only, accessible frames, local file의 분석 결과를 구분. Music+overlay short V1을 text-only 분석의 실패 fixture로 사용 |
| P1: captions / silence / audio / speed | V3 F05–F07 / F14 / F26; V1 F03 | ASR와 forced alignment를 구분하고 code-switching / music clip에서 caption timing 확인. Speed editing은 세 영상에서 독립 실행 검증 부족 |
| P1: review / modification / errors | V3 F03 / F22 / F23 / F26 / F27 | command별 applied / failed 상태, 부분 수정, undo, render 실패 후 재시도와 중복 실행 방지 확인 |
| P2: effects / transitions / compositing | V1 F02 / F04 / F08, V3 F12 / F21 | 제한된 effect 하나를 같은 engine에서 preview / export. Editable project transfer에서 누락되었던 fidelity 문제를 별도 fixture로 확인 |
| P2: external generation API | V3 F18 / F20 / F29 | generation을 편집 engine과 분리한 adapter로 시도. 실제 latency / cost / failed jobs / asset provenance를 기록 |
| 현 README에 별도 항목 없음: cache / archive | V2 F07–F17 | P0 범위를 늘리기 전에 source와 derived asset의 저장 경계를 정함. Cleanup으로 사용자 original이 없어지지 않는지 확인 |

## Gaps / opportunities

| Gap | 영상에서 드러난 근거 | 제품 실험 후보 [추정] |
| --- | --- | --- |
| 설명한 변경이 실제 적용됐는지 불명확 | V3는 component가 빠진 결과를 보고 사람이 다시 요청 | plan의 각 요구사항을 timeline / render evidence와 연결하는 applied-change view |
| Reference의 look만 맞고 motion은 약함 | V3의 branding 결과와 후속 motion 분석 | caption onset, duration, position, scale, easing을 제한된 numeric style schema로 추출 |
| 너무 큰 library를 agent가 고르면 direction 누락 | V3 21:28–23:46 critique / selection | 3–5개의 작은 style choices를 보여 주고 사용자가 선택한 subset만 compile |
| 전사만으로 화면 정보를 놓침 | V1의 전체 핵심은 text overlays, ASR는 speech 0개 | visual OCR / layout / scene evidence와 audio analysis를 별도 lanes로 유지 |
| Editable export와 visual fidelity 충돌 | V3 12:13–13:13 CapCut effects 누락 | 하나의 timeline model / renderer로 preview와 export를 공유하고 외부 project format 지원은 별도 scope로 제한 |
| Long job의 기다림과 반복 render 비용 | V3 low-res preview / Remote Control 설명 | 실제 stage와 artifact를 보여 주는 job state, 저해상도 draft / final 두 단계 출력 |
| Cache 정리와 original 보존 혼동 | V2 narration의 비유와 실제 generated-media dialog 범위 차이 | derived assets의 byte size와 regeneration 가능성을 분리 표시 |

Cut-rate 수치만으로 좋은 shortform style을 정의하지 않습니다. V1 38.43, V2 6.46, V3 2.88은 동일 threshold의 **scene-change events/min**이며, shot cut / scroll / overlay의 검출 특성이 다릅니다. V3는 long tutorial이고 내부 shortform output은 별도 층위입니다.

## 후보 Direction 3개

### A. Natural-language rough-cut editor

사용자 소유 talking-head clip에 cut / split / reorder / captions 요청을 적용하고 timeline과 preview에서 고친 뒤 MP4를 내보내는 방향입니다. Reference URL은 초기에 metadata / limited style suggestion으로 좁힙니다.

- **장점 [추정]:** README P0와 직접 연결되며 command 실행과 export를 짧은 demo로 검증하기 쉽습니다. V3의 baseline처럼 최소 효과만으로도 workflow가 완성됩니다.
- **단점 [추정]:** 기존 editors와 차별성이 약할 수 있습니다. Caption timing / crop / 원치 않는 silence deletion이 실제 사용자 만족도를 좌우합니다.
- **의도적 범위 [추정]:** one source type, 제한된 commands, 한 render pipeline. Asset generation과 다양한 외부 project export는 후속 검토.
- **검증:** 같은 60초 source와 세 요청을 사용해 manual 작업 대비 시간 / 수정 횟수 측정. MP4의 duration / audio sync / reloaded timeline을 확인. 만족도는 creator의 claim이 아니라 사용자 review로 판단.

### B. Reference style → reusable edit recipe

Reference에서 hook / pacing / typography / caption motion의 제한된 parameters를 추출하고, evidence frames와 함께 보여 준 뒤 사용자 source에 적용하는 방향입니다.

- **장점 [추정]:** 프로젝트의 URL scenario와 가장 가까우며 V1의 Rea-video / MotionClone claim과 V3의 component library를 더 검증 가능한 workflow로 바꿀 수 있습니다.
- **단점 [추정]:** URL 접근 / rights, visual analysis, parameter extraction, renderer 표현 범위가 동시에 필요합니다. Style 재현을 주관적 유사성만으로 평가하면 실패 원인을 찾기 어렵습니다.
- **의도적 범위 [추정]:** 하나의 접근 가능한 reference 또는 사용자 제공 local file; layout / text style / caption cadence 등 3–5개 parameters. 원본의 문구·identity·assets 복제를 전제로 하지 않음.
- **검증:** V1처럼 narration이 없는 clip과 V3처럼 UI-heavy clip을 구분해 분석. 추출 값과 근거 timestamp를 사람이 검토하고, 적용 전후 timeline commands / rendered frames를 대조. 저작권과 API 지원 범위는 별도 확정.

### C. Human-directed style board + agent execution

사용자가 style cards / notes로 direction을 정하면 agent가 요구사항과 edit plan을 만들고, 필요할 때 asset generation을 연결하는 방향입니다.

- **장점 [추정]:** V3에서 개선 효과가 보인 human selection / component-ID feedback을 제품의 직접 interaction으로 만들 수 있습니다. 반복 작업에 preset과 board를 재사용할 수 있습니다.
- **단점 [추정]:** Canvas / editor / generation job의 UI scope가 크고, 사용자의 direction 작업도 남습니다. Hackathon에서 generation latency와 비용이 demo를 지배할 수 있습니다.
- **의도적 범위 [추정]:** 작은 preset board와 한 개 generation adapter, draft approval / final export. Multi-agent research와 무제한 canvas는 필수로 두지 않음.
- **검증:** 같은 source로 자동 선택과 사용자 선택을 비교. 요구사항 누락 개수, 수정 왕복 횟수, preview까지 시간, asset generation 비용을 기록. Board를 다음 clip에 재사용해 동일 style이 유지되는지 확인.

## 결정을 위한 Open questions

| Question | 현재 evidence로 알 수 없는 것 | 필요한 검증 |
| --- | --- | --- |
| 첫 사용자는 creator, marketer, professional editor 중 누구인가? | 영상 시청자의 불만과 실제 구매 / 사용 수요는 다름 | 세 target별 작은 workflow interview / hands-on review |
| Style 분석이 어떤 값으로 편집 engine에 전달되는가? | V3의 MD 내용과 실제 renderer contract 미확보 | 최소 numeric recipe와 command schema 작성 후 실제 적용 |
| URL만으로 어떤 platform의 어떤 source를 분석할 것인가? | 이번 3개 public YouTube download 성공은 보편 지원 증거가 아님 | platform별 접근 / rights 검토, local-file fallback, 실패 상태 정의 |
| Captions / music / overlay가 없는 input도 다룰 수 있는가? | Short V1은 ASR만으로 설명을 복원할 수 없음 | visual-only / speech-only / mixed-language fixtures |
| Draft와 final의 fidelity는 유지되는가? | V3는 CapCut 변환에서 effects 누락 | 같은 timeline에서 두 resolutions로 render해 layout / frame timing 비교 |
| 장기 작업의 실용적 latency / cost는 어느 정도인가? | Creator의 18 / 30 / 50분은 서로 다른 작업과 환경 | 우리 engine에서 stage별 wall-clock / cost / failure rate 측정 |
| Library를 다음 clip에 재사용하면 품질이 유지되는가? | V3는 재사용 제안까지, 다음 clip 결과는 없음 | 두 번째 source로 동일 preset의 실제 E2E 반복 |

## 공통 선행 검증 Backlog

Direction을 고르기 전에 공통으로 필요한 작은 검증입니다. Feature 개발 결정이나 priority 변경을 대신하지 않습니다.

1. **Source → timeline → preview → MP4:** 사용자 소유 2개 clip으로 import, trim, split, reorder를 한 번씩 실행. `ffprobe`와 대표 rendered frames로 결과를 확인.
2. **Command boundary:** `asset_id`, time unit, range validation, project revision, operation result를 명시한 작은 contract 작성. Natural language request가 같은 contract를 사용하는지 확인.
3. **Draft / correction loop:** 저해상도 preview 뒤 한 항목만 수정하고, 의도하지 않은 나머지 clip 변경이 없는지 비교.
4. **Reference evidence:** local file / URL / subtitles-only source를 구분하고, 지원 가능한 분석과 누락된 evidence를 그대로 표시. 이 조사에서 확인한 music-only short와 mixed-language 예시를 fixture 설계에 참고.
5. **선택 후 추가 spike:** A면 captions / silence, B면 numeric style recipe, C면 board selection / generation adapter 하나를 구현해 평가. 세 방향을 동시에 MVP 범위로 채택하지 않음.

이 Backlog는 제안 [추정]이며 최종 direction이나 기술 stack은 확정하지 않았습니다.
