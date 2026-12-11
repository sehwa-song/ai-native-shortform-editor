# Claude를 영상 편집에 94시간 갈아 넣었더니, 선을 넘어버렸습니다.


[YouTube source](https://www.youtube.com/watch?v=Wbrye-4mEuE) · [Timestamp 요약 / source 비교](transcript.md) · [Machine-readable labels](labels.json) · [Cross-video synthesis](../synthesis.md)

동일한 source clip에 single prompt, branding research, reference style library + Newtake generation을 차례로 적용한 creator의 편집 실험입니다. 개선의 중심은 tool 수보다 word timing, 구체적인 motion specification, human selection, low-resolution preview와 반복 feedback입니다. 영상 안의 비교 결과를 관찰한 것이며 product 자체의 독립 E2E 검증은 아닙니다.

## Metadata

| Field | 확인 결과 |
| --- | --- |
| Channel | 디자인하는AI |
| Upload date | 2026-12-03 |
| Duration | YouTube 28:52 / ffprobe 1731.594s |
| Views | 118,490 — 2026-12-11 수집 snapshot |
| Source format | 1920×1080, 30/1 fps; format 399+251-2 |
| Language | Korean 중심 / English podcast excerpts 포함 |
| Subtitles | manual 없음 / ko-orig auto 사용 |
| License | metadata license=null; 재배포 허락 확인되지 않음 |
| Description 요약 | ego-lite, Newtake referral link, 공개 prompts folder, WhisperX / yt-dlp repositories와 podcast source를 연결합니다. Reference channels로 Arthur Brooks, The Diary Of A CEO, Ali Abdaal을 명시하고 14개 chapters, Music attribution도 제공합니다. Music license 표기는 전체 영상의 재배포 허락과 다릅니다. |
| Raw evidence | repo 밖 `C:/Users/pxh7y/orca/workspaces/ai-native-shortform-editor-media/Wbrye-4mEuE/` |

Description 전문, raw metadata, media, subtitles, ASR는 위 external folder에 보관했습니다. 본 문서의 title은 원문이고 나머지 설명은 분석자의 요약입니다. Views, offer, pricing 관련 언급은 수집 / 영상 시점 정보입니다.

### 제공된 Chapters

Source chapter timecodes를 유지하고 topic은 요약했습니다. 마지막 end는 source media duration으로 잘랐습니다.

| Start–end | Topic 요약 |
| --- | --- |
| 00:00–01:37 | Output 비교와 실험 설계 |
| 01:37–04:48 | Single-prompt baseline |
| 04:48–05:21 | Branding prompt 설계 |
| 05:21–08:07 | Browser research와 analysis |
| 08:07–12:13 | Direction 선택과 identity |
| 12:13–14:18 | Sync / motion / project transfer 문제 |
| 14:18–15:49 | Reference component 설계 |
| 15:49–17:39 | MCP connection과 frame analysis |
| 17:39–19:21 | Component library / implementation |
| 19:21–22:05 | Assets 생성과 first library output |
| 22:05–24:00 | Human selection과 requirements |
| 24:00–27:30 | Preview / feedback / final output |
| 27:30–28:16 | Time와 reuse |
| 28:16–28:51 | Beginner tutorial / CTA |

## 전체 Section labeling

시간은 실제 MP4의 시작 기준, end-exclusive입니다. Section 경계는 semantic boundary이며 모든 cut을 열거한 shot list가 아닙니다. 마지막 end까지 빈 구간 없이 포함합니다.

| ID / Start–end | Type | On-screen / Subject | Editing technique | Key claim / 해석 |
| --- | --- | --- | --- | --- |
| S01 00:00.000–00:18.100 | hook | 동일 source의 baseline / enhanced vertical output 비교 / output comparison | split-screen, animated borders, labels | 같은 source와 agent여도 direction에 따라 결과 차이 |
| S02 00:18.100–01:37.000 | intro | motion vs live-action graphics와 experiment roadmap / graphic + outputs | neon-blue cards, zoom / motion transitions | 세 단계 실험과 creator의 투입 시간 소개 |
| S03 01:37.000–02:28.490 | tutorial step | source clip, Claude Code environment / folder 설정 / UI | screen recording, cursor, enlarged crop | source와 working folder를 먼저 준비 |
| S04 02:28.490–03:17.990 | tutorial step | natural-language prompt와 approval flow / UI + graphic | text highlight, approval diagram | vertical format, hook, silence trim, translated captions, music, render 전 승인 요청 |
| S05 03:17.990–03:57.990 | demo | agent task plan, music candidates와 edit plan / UI | scroll / highlight, waveform player | 작업 분해와 preview / approval 뒤 render |
| S06 03:57.990–04:48.000 | comparison | first output playback와 critique / output | vertical embed, zoom / annotation | basic cut / captions는 나오지만 잦은 punch-in과 text hierarchy 문제 |
| S07 04:48.000–05:21.000 | tutorial step | branding research prompt / clip color graphic / UI + graphic | step cards, color pointers | visual analysis와 research 기준을 먼저 설계 |
| S08 05:21.000–08:07.000 | demo | ego-lite research spaces, analysis document, image results / UI + graphic | screen recording, cards, explanatory overlays | 여러 research tracks와 style-frame workflow; 병렬 작업 수와 무료 여부는 creator claim |
| S09 08:07.000–09:27.000 | demo | direction candidates, visual identity와 style frame / UI | scroll, selected text, candidate board | human이 direction을 선택한 뒤 color / typography guide를 구체화 |
| S10 09:27.000–10:37.400 | comparison | branded output playback / issues / output | vertical embed, side-by-side notes | look이 잡혀도 framing, B-roll, motion, music은 미흡 |
| S11 10:37.400–12:13.000 | demo | 수정 prompt, new output와 sync critique / UI + output | highlight, output playback, annotation | centering / hook / B-roll / motion 수정 후에도 timing 문제 남음 |
| S12 12:13.000–13:13.000 | comparison | CapCut project transfer와 누락 effects 설명 / UI + graphic | layered timeline insert, missing-work graphic | editable project 전환 시 visual fidelity 손실 경험 |
| S13 13:13.000–14:18.000 | feature | WhisperX / motion / Newtake 역할 분리 graphic / graphic | waveform animation, tool links | alignment, motion specification, asset generation을 분리 제안 |
| S14 14:18.000–15:49.000 | tutorial step | reference analysis criteria와 reusable component concept / graphic + prompt | category cards, animated labels | look과 motion을 묶어 reusable style components로 표현 |
| S15 15:49.000–16:11.400 | tutorial step | Newtake plugin / MCP installation prompt / UI | enlarged screen recording | agent와 asset generator 연결 방법 소개 |
| S16 16:11.400–17:39.000 | demo | reference URLs, agent plan, downloaded frames / word alignment / UI | scroll / highlight, frame strips | reference evidence를 frame / word 단위로 구조화 |
| S17 17:39.000–19:21.000 | demo | component library, visual timelines, implementation MD, Newtake canvas / UI | scroll, cards, code document inserts | style cards와 implementation recipe를 분리해 재사용 |
| S18 19:21.000–20:48.810 | demo | edit prompt, Newtake assets, audio / video preview / UI | project navigation, generated previews | agent가 B-roll / music assets를 요청하고 편집에 사용 |
| S19 20:48.810–22:05.000 | comparison | library 기반 자동 output와 critique / output | vertical playback, annotation | asset / type는 개선되지만 identity와 motion detail 누락 |
| S20 22:05.000–24:00.000 | tutorial step | whiteboard selection, notes, requirements와 context compact / UI | copy / arrange cards, side chat, file preview | human selection을 구체적 requirements로 변환 |
| S21 24:00.000–24:57.310 | demo | requirements에 따른 agent 작업과 Remote Control 설명 / UI + graphic | scroll, task-duration graphic | 장기 render 작업을 관찰하는 방식; 소요 시간은 creator 경험 |
| S22 24:57.310–26:38.867 | demo | 540×960 preview, component ID feedback, identity board merge / UI + output | preview playback, text highlight, board transfer | low-res preview에서 문제를 찾고 targeted feedback 반복 |
| S23 26:38.867–27:30.000 | demo | final vertical output playback / output | split frame, generated B-roll, kinetic type, 3D graphic | 반복 수정 후 creator가 제시한 최종 결과 |
| S24 27:30.000–28:16.000 | feature | time summary, Skill reuse, Newtake project asset list / graphic + UI | time graphic and project navigation | library / workflow 재사용 및 asset 수정; 시간은 self-report |
| S25 28:16.000–28:51.594 | CTA | Newtake tutorial / templates 화면과 credit offer / UI + graphic | category cards, canvas template, end line | beginner template workflow 소개; incentive는 영상 시점 claim |

## Feature inventory와 Evidence captures

`shown`: 영상 안에서 UI / output 확인. `claimed`: 설명 또는 copy로만 소개. `explained`: concept / 개인 workflow. `shown`도 이 분석에서 product를 직접 실행했다는 뜻은 아닙니다. 같은 capture를 여러 feature의 context로 재사용하며, 실행 장면이 없는 항목은 그 한계를 명시합니다.

| ID / Feature | 하는 일 / UI | Timestamp | Evidence / 한계 | Capture |
| --- | --- | --- | --- | --- |
| F01 Source folder / environment | local clip과 작업 folder를 agent에 지정<br>UI: Claude desktop environment dialog | [02:14](https://www.youtube.com/watch?v=Wbrye-4mEuE&t=134s), [02:20](https://www.youtube.com/watch?v=Wbrye-4mEuE&t=140s) | **shown**<br>현재 제품 설정이나 다른 환경의 호환성은 미검증 | ![Source folder / environment](captures/0165000-prompt.jpg) |
| F02 Natural-language edit planning | 요청을 task list와 edit plan으로 구체화<br>UI: chat와 task breakdown / candidates | [02:45](https://www.youtube.com/watch?v=Wbrye-4mEuE&t=165s), [03:44](https://www.youtube.com/watch?v=Wbrye-4mEuE&t=224s) | **shown**<br>구조화된 edit-command API / JSON schema는 공개되지 않음 | ![Natural-language edit planning](captures/0224000-plan.jpg) |
| F03 Render approval gate | 계획 / preview를 승인한 다음 render 요청<br>UI: chat plan와 music candidates | [02:55](https://www.youtube.com/watch?v=Wbrye-4mEuE&t=175s), [03:44](https://www.youtube.com/watch?v=Wbrye-4mEuE&t=224s), [03:55](https://www.youtube.com/watch?v=Wbrye-4mEuE&t=235s) | **shown**<br>persistent permission model이나 rollback은 확인되지 않음 | ![Render approval gate](captures/0224000-plan.jpg) |
| F04 Vertical reframe / face centering | portrait frame에 speaker를 crop / center<br>UI: vertical playback | [04:26](https://www.youtube.com/watch?v=Wbrye-4mEuE&t=266s), [11:20](https://www.youtube.com/watch?v=Wbrye-4mEuE&t=680s) | **shown**<br>automatic tracking의 frame-by-frame accuracy는 미측정 | ![Vertical reframe / face centering](captures/0266000-baseline.jpg) |
| F05 Silence trim / hook reorder | pause 제거와 강한 문장을 시작에 배치<br>UI: prompt + edited output | [02:38](https://www.youtube.com/watch?v=Wbrye-4mEuE&t=158s), [04:10](https://www.youtube.com/watch?v=Wbrye-4mEuE&t=250s), [11:20](https://www.youtube.com/watch?v=Wbrye-4mEuE&t=680s) | **shown**<br>원본과 timecode별 cut diff는 제공되지 않음 | ![Silence trim / hook reorder](captures/0165000-prompt.jpg) |
| F06 Translation / emphasized captions | English speech에 Korean captions와 emphasis<br>UI: vertical playback, yellow / serif keywords | [04:26](https://www.youtube.com/watch?v=Wbrye-4mEuE&t=266s), [11:20](https://www.youtube.com/watch?v=Wbrye-4mEuE&t=680s), [25:20](https://www.youtube.com/watch?v=Wbrye-4mEuE&t=1520s) | **shown**<br>translation / sync 품질의 정량 평가 없음 | ![Translation / emphasized captions](captures/0266000-baseline.jpg) |
| F07 BGM candidates / preview | music options를 듣고 선택<br>UI: inline audio players | [03:31](https://www.youtube.com/watch?v=Wbrye-4mEuE&t=211s), [03:44](https://www.youtube.com/watch?v=Wbrye-4mEuE&t=224s) | **shown**<br>music 사용 권한을 독립 검증하지 않음 | ![BGM candidates / preview](captures/0224000-plan.jpg) |
| F08 Clip visual / semantic analysis | topic, color, framing을 analysis document로 정리<br>UI: report와 HEX color values | [06:45](https://www.youtube.com/watch?v=Wbrye-4mEuE&t=405s) | **shown**<br>73.8% 같은 수치는 creator report 표시이며 재계산 안 함 | ![Clip visual / semantic analysis](captures/0405000-clip-analysis.jpg) |
| F09 ego-lite parallel research | 여러 browser spaces에서 reference research<br>UI: browser spaces / image search | [07:05](https://www.youtube.com/watch?v=Wbrye-4mEuE&t=425s), [07:15](https://www.youtube.com/watch?v=Wbrye-4mEuE&t=435s) | **shown**<br>진정한 동시 실행 수, 성능, 무료 정책은 별도 검증 없음 | ![ego-lite parallel research](captures/0435000-parallel-research.jpg) |
| F10 Research ranking / direction candidates | 수집 assets와 세 direction으로 선택 지원<br>UI: candidate board와 research report | [08:19](https://www.youtube.com/watch?v=Wbrye-4mEuE&t=499s), [08:25](https://www.youtube.com/watch?v=Wbrye-4mEuE&t=505s) | **shown**<br>215장 / 90분은 creator self-report | ![Research ranking / direction candidates](captures/0505000-directions.jpg) |
| F11 Visual identity / style frame | color, typography, materials, composition guide 생성<br>UI: identity text와 frame candidates | [09:00](https://www.youtube.com/watch?v=Wbrye-4mEuE&t=540s), [09:10](https://www.youtube.com/watch?v=Wbrye-4mEuE&t=550s), [09:20](https://www.youtube.com/watch?v=Wbrye-4mEuE&t=560s) | **shown**<br>static frame만으로 motion quality를 보장하지 않음 | ![Visual identity / style frame](captures/0550000-identity.jpg) |
| F12 B-roll / transitions / camera / caption motion | still B-roll와 animation을 반복 개선<br>UI: branded output / revised output | [11:20](https://www.youtube.com/watch?v=Wbrye-4mEuE&t=680s), [11:40](https://www.youtube.com/watch?v=Wbrye-4mEuE&t=700s), [21:20](https://www.youtube.com/watch?v=Wbrye-4mEuE&t=1280s), [27:20](https://www.youtube.com/watch?v=Wbrye-4mEuE&t=1640s) | **shown**<br>결과가 버전마다 달라 feature 안정성을 보장하지 않음 | ![B-roll / transitions / camera / caption motion](captures/0680000-branding-output.jpg) |
| F13 Editable CapCut project transfer | video / audio / captions / effects layer 분리를 시도<br>UI: CapCut timeline insert | [12:24](https://www.youtube.com/watch?v=Wbrye-4mEuE&t=744s), [12:26](https://www.youtube.com/watch?v=Wbrye-4mEuE&t=746s) | **shown**<br>creator가 unsupported effects 누락을 보고; round-trip fidelity 검증 없음 | ![Editable CapCut project transfer](captures/0746000-capcut.jpg) |
| F14 WhisperX word alignment | word timing과 caption lead / lag 분석에 사용한다고 설명<br>UI: waveform graphic와 agent task logs | [13:20](https://www.youtube.com/watch?v=Wbrye-4mEuE&t=800s), [16:59](https://www.youtube.com/watch?v=Wbrye-4mEuE&t=1019s), [17:08](https://www.youtube.com/watch?v=Wbrye-4mEuE&t=1028s) | **claimed**<br>alignment log 일부만 보임; 정확도 benchmark / raw output 검증 없음 | ![WhisperX word alignment](captures/0800000-whisperx.jpg) |
| F15 Frame-level reference analysis / yt-dlp | reference clips와 frames를 local 분석<br>UI: task log와 frame samples | [17:08](https://www.youtube.com/watch?v=Wbrye-4mEuE&t=1028s), [17:19](https://www.youtube.com/watch?v=Wbrye-4mEuE&t=1039s) | **shown**<br>source access 범위 / download rights / production support는 별도 검토 | ![Frame-level reference analysis / yt-dlp](captures/1028000-frame-analysis.jpg) |
| F16 Style component library | layout, type, motion, rhythm, B-roll, sound 등을 cards로 정리<br>UI: whiteboard cards와 category timelines | [18:00](https://www.youtube.com/watch?v=Wbrye-4mEuE&t=1080s), [18:20](https://www.youtube.com/watch?v=Wbrye-4mEuE&t=1100s) | **shown**<br>reference 12개 기준 전부의 정량 정확도를 재검증한 것은 아님 | ![Style component library](captures/1080000-library.jpg) |
| F17 Implementation recipes in Markdown | component별 구현 수치를 별도 MD로 저장<br>UI: Finder와 implementation document | [18:34](https://www.youtube.com/watch?v=Wbrye-4mEuE&t=1114s), [18:42](https://www.youtube.com/watch?v=Wbrye-4mEuE&t=1122s) | **shown**<br>해당 MD 원문 / 실행 code를 확보하거나 실행하지 않음 | ![Implementation recipes in Markdown](captures/1122000-implementation.jpg) |
| F18 Newtake MCP connection | installation prompt로 asset generator 연결<br>UI: plugin prompt / chat approval | [15:54](https://www.youtube.com/watch?v=Wbrye-4mEuE&t=954s), [16:00](https://www.youtube.com/watch?v=Wbrye-4mEuE&t=960s), [16:06](https://www.youtube.com/watch?v=Wbrye-4mEuE&t=966s) | **shown**<br>clean environment에서 handshake / auth / scopes 미검증 | ![Newtake MCP connection](captures/0960000-mcp.jpg) |
| F19 Canvas transfer / duplication | library를 Newtake canvas에 올리고 다음 작업에 재사용한다고 소개<br>UI: Newtake project / canvas | [18:58](https://www.youtube.com/watch?v=Wbrye-4mEuE&t=1138s), [19:15](https://www.youtube.com/watch?v=Wbrye-4mEuE&t=1155s) | **claimed**<br>같은 cards 전체 transfer / duplication 동작은 끝까지 확인되지 않음 | ![Canvas transfer / duplication](captures/1080000-library.jpg) |
| F20 AI image / video / music generation | 편집에 필요한 B-roll와 BGM 생성 요청<br>UI: project assets, inline audio / video previews | [20:01](https://www.youtube.com/watch?v=Wbrye-4mEuE&t=1201s), [20:19](https://www.youtube.com/watch?v=Wbrye-4mEuE&t=1219s), [20:28](https://www.youtube.com/watch?v=Wbrye-4mEuE&t=1228s) | **shown**<br>model, cost, generation success rate, rights 미검증 | ![AI image / video / music generation](captures/1219000-generated-assets.jpg) |
| F21 Three.js graphics | 3D B-roll graphics를 code로 만들도록 요청<br>UI: prompt와 neon 3D output | [19:43](https://www.youtube.com/watch?v=Wbrye-4mEuE&t=1183s), [21:20](https://www.youtube.com/watch?v=Wbrye-4mEuE&t=1280s), [27:20](https://www.youtube.com/watch?v=Wbrye-4mEuE&t=1640s) | **claimed**<br>output graphics는 보이지만 Three.js execution stack 자체는 미검증 | ![Three.js graphics](captures/1280000-auto-result.jpg) |
| F22 Human selection / notes | 원본 library에서 필요한 component를 골라 별도 frame에 묶음<br>UI: whiteboard selected cards와 annotation | [22:32](https://www.youtube.com/watch?v=Wbrye-4mEuE&t=1352s), [22:41](https://www.youtube.com/watch?v=Wbrye-4mEuE&t=1361s), [22:53](https://www.youtube.com/watch?v=Wbrye-4mEuE&t=1373s) | **shown**<br>template 자동 선택보다 human effort가 추가됨 | ![Human selection / notes](captures/1361000-selection.jpg) |
| F23 Requirements from board / side chat | 선택 cards와 implementation docs를 요구사항으로 변환<br>UI: side chat와 requirements file | [23:00](https://www.youtube.com/watch?v=Wbrye-4mEuE&t=1380s), [23:28](https://www.youtube.com/watch?v=Wbrye-4mEuE&t=1408s) | **shown**<br>requirements와 actual timeline의 자동 traceability는 미확인 | ![Requirements from board / side chat](captures/1408000-requirements.jpg) |
| F24 Session compact | heavy task 전에 context를 정리<br>UI: compact command와 summary | [23:48](https://www.youtube.com/watch?v=Wbrye-4mEuE&t=1428s), [24:00](https://www.youtube.com/watch?v=Wbrye-4mEuE&t=1440s) | **shown**<br>50% threshold에 대한 성능 인과관계는 creator 의견 | ![Session compact](captures/1408000-requirements.jpg) |
| F25 Remote Control / phone monitoring | 실행 중 session을 phone에서 확인한다고 소개<br>UI: toggle 설명 / duration graphic | [24:45](https://www.youtube.com/watch?v=Wbrye-4mEuE&t=1485s), [24:50](https://www.youtube.com/watch?v=Wbrye-4mEuE&t=1490s) | **claimed**<br>phone 측 live interaction / connection은 미시연 | ![Remote Control / phone monitoring](captures/1485000-remote.jpg) |
| F26 Low-resolution preview | 540×960 preview를 먼저 만들어 review<br>UI: chat output link와 preview playback | [25:00](https://www.youtube.com/watch?v=Wbrye-4mEuE&t=1500s), [25:05](https://www.youtube.com/watch?v=Wbrye-4mEuE&t=1505s) | **shown**<br>final export encode settings / latency benchmark 없음 | ![Low-resolution preview](captures/1500000-preview.jpg) |
| F27 Component ID feedback / identity reuse | 누락된 component ID와 color tokens로 targeted 수정<br>UI: chat feedback와 board merge | [25:49](https://www.youtube.com/watch?v=Wbrye-4mEuE&t=1549s), [26:16](https://www.youtube.com/watch?v=Wbrye-4mEuE&t=1576s) | **shown**<br>patch-only render / undo / partial retry는 확인되지 않음 | ![Component ID feedback / identity reuse](captures/1576000-feedback.jpg) |
| F28 Reusable Skill | 다음 clip도 같은 style로 편집하도록 Skill 저장 제안<br>UI: narration; 완전한 saved Skill 내용 없음 | [27:47](https://www.youtube.com/watch?v=Wbrye-4mEuE&t=1667s), [27:53](https://www.youtube.com/watch?v=Wbrye-4mEuE&t=1673s) | **claimed**<br>다음 clip에 실제 재사용한 결과는 없음 | ![Reusable Skill](captures/1576000-feedback.jpg) |
| F29 Asset project management / regeneration | 생성 assets를 project에서 확인하고 수정 / 재생성한다고 소개<br>UI: Newtake project thumbnails | [28:00](https://www.youtube.com/watch?v=Wbrye-4mEuE&t=1680s), [28:06](https://www.youtube.com/watch?v=Wbrye-4mEuE&t=1686s) | **shown**<br>모든 regeneration action의 성공을 보여 주지는 않음 | ![Asset project management / regeneration](captures/1219000-generated-assets.jpg) |
| F30 Beginner tutorial / templates | product ad, story, explainer 중 선택; 소재·storyboard·edit workflow<br>UI: tutorial choices와 template canvas | [28:24](https://www.youtube.com/watch?v=Wbrye-4mEuE&t=1704s), [28:36](https://www.youtube.com/watch?v=Wbrye-4mEuE&t=1716s) | **shown**<br>template 완료와 실제 final export는 미시연 | ![Beginner tutorial / templates](captures/1716000-tutorial.jpg) |
| F31 Tutorial credit incentive | tutorial credit와 signup reward를 소개<br>UI: end CTA narration / overlay | [28:42](https://www.youtube.com/watch?v=Wbrye-4mEuE&t=1722s), [28:45](https://www.youtube.com/watch?v=Wbrye-4mEuE&t=1725s) | **claimed**<br>영상 시점 offer이며 현재 pricing / credit policy로 취급하지 않음 | ![Tutorial credit incentive](captures/1716000-tutorial.jpg) |

### Capture provenance

Feature timestamp는 narration / demonstration의 reference이고, 아래 capture timestamp가 실제 JPEG seek 시점입니다. Scene detector로 전환 후보를 찾은 다음 반복 / 흐린 frame을 피하도록 targeted seek를 사용했습니다.

| Capture | MP4 timestamp |
| --- | --- |
| [hook](captures/0003000-hook.jpg) | 00:03.000 |
| [prompt](captures/0165000-prompt.jpg) | 02:45.000 |
| [plan](captures/0224000-plan.jpg) | 03:44.000 |
| [baseline](captures/0266000-baseline.jpg) | 04:26.000 |
| [clip-analysis](captures/0405000-clip-analysis.jpg) | 06:45.000 |
| [parallel-research](captures/0435000-parallel-research.jpg) | 07:15.000 |
| [directions](captures/0505000-directions.jpg) | 08:25.000 |
| [identity](captures/0550000-identity.jpg) | 09:10.000 |
| [branding-output](captures/0680000-branding-output.jpg) | 11:20.000 |
| [capcut](captures/0746000-capcut.jpg) | 12:26.000 |
| [whisperx](captures/0800000-whisperx.jpg) | 13:20.000 |
| [analysis-criteria](captures/0902000-analysis-criteria.jpg) | 15:02.000 |
| [mcp](captures/0960000-mcp.jpg) | 16:00.000 |
| [frame-analysis](captures/1028000-frame-analysis.jpg) | 17:08.000 |
| [library](captures/1080000-library.jpg) | 18:00.000 |
| [implementation](captures/1122000-implementation.jpg) | 18:42.000 |
| [generated-assets](captures/1219000-generated-assets.jpg) | 20:19.000 |
| [auto-result](captures/1280000-auto-result.jpg) | 21:20.000 |
| [selection](captures/1361000-selection.jpg) | 22:41.000 |
| [requirements](captures/1408000-requirements.jpg) | 23:28.000 |
| [remote](captures/1485000-remote.jpg) | 24:45.000 |
| [preview](captures/1500000-preview.jpg) | 25:00.000 |
| [feedback](captures/1576000-feedback.jpg) | 26:16.000 |
| [final](captures/1640000-final.jpg) | 27:20.000 |
| [tutorial](captures/1716000-tutorial.jpg) | 28:36.000 |

## 영상 자체의 Editing style

- Scene-change proxy: **83 events / 1731.594s = 2.88 events/min**. `ffmpeg select=gt(scene,0.3)` 기준입니다. 실제 camera cut rate는 별도 manual shot count를 하지 않았으므로 **[추정] cut-rate proxy**로만 사용합니다.
- 첫 3초는 두 portrait results를 비교하기 시작합니다. 완성 결과 차이를 먼저 보여 준 뒤 난이도와 실험 단계로 넘어가므로 outcome-first hook입니다. 0초의 검은 frame만 보고 hook 부재로 판단하면 안 됩니다.
- 영상 자체는 16:9 tutorial / essay이고 그 안에 9:16 result를 넣습니다. Blue-purple gradient, glow border, floating cards, blurred UI background, keyword callout, bottom Korean captions로 긴 workflow를 구조화합니다.
- 화면 전체의 hard cut보다 같은 layout 안의 crop, scroll, card animation, output playback이 많습니다. Detector의 83 events / 2.88 per minute는 실제 컷을 과소계수할 수 있으며 변화 중 연속 frames를 중복 검출하기도 합니다.
- Baseline → branded → reference-based → human-selected → final output 순서로 before/after를 반복합니다. narration / UI recording / infographic / example playback을 교차시켜 28분 workflow의 인과관계를 보여 줍니다.
- Shortform example에는 emphasized type, split-screen, centered speaker, still / moving B-roll, animated graphics와 music이 들어갑니다. 이는 tutorial 자체의 평균 pacing과 분리해 해석해야 합니다.
- Caption lead / lag, transition duration, easing / recoil 수치가 중요하다고 설명하지만 이 분석에서 실제 원본 reference 5개를 따로 받아 측정하지 않았습니다. 이 영상 안에서 보이는 UI / output만 근거로 삼았습니다.
- Creator가 말한 50분 library + 50분 render는 self-report이며 94시간 전체 실험 또는 추가 refinement 2시간과 동일한 작업 범위가 아닙니다. Generation / render 대기 시간은 영상에서 압축되어 재생 속도만으로 latency를 추정할 수 없습니다.

## Source와 불확실성

- Creator output 비교를 관찰한 분석입니다. Claude / Newtake / CapCut을 직접 조작해 독립 검증한 보고서가 아닙니다.
- WhisperX는 이 영상에서 소개된 tool이고, 이번 분석에 실제 사용한 ASR은 faster-whisper입니다. 둘을 동일한 alignment 검증으로 취급하지 않습니다.
- 가격, model naming, 무료 정책, credit incentive는 영상 시점 claim으로만 기록합니다.
- Video generation assets와 podcast excerpt의 원본 권리는 별도입니다. Music license만으로 전체 video / transcript 재배포를 허용했다고 해석하지 않았습니다.
- Acquisition: yt-dlp 2026.12.06 직접 download 성공. 첫 metadata 추출은 2026.08.19였고 이후 update했습니다. JS challenge warning이 있었지만 media / subtitles download는 성공했습니다. player-client / cookie / browser fallback은 필요하지 않았습니다.
- Captures: 25 JPEG, width ≤1280 px, Pillow quality=80. Raw frames / MP4 / WAV / model cache는 repo 밖에만 있습니다.
- ASR result와 subtitles의 차이는 [transcript.md](transcript.md)에 별도로 기록했습니다.
