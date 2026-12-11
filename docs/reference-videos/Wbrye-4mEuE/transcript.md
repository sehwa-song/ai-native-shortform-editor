# Timestamp 분석 요약 — Claude를 영상 편집에 94시간 갈아 넣었더니, 선을 넘어버렸습니다.

이 파일은 full transcript가 아닙니다. URL로 제공된 영상의 전문과 번역 전문은 재게시할 수 없어, 전체 구간을 따라가는 분석 요약으로 대체했습니다. Original narration은 Korean 중심이고, English excerpt가 있는 구간도 Korean content summary만 제공합니다. 발화의 원문을 확인하려면 source player를 사용하세요.

[YouTube source](https://www.youtube.com/watch?v=Wbrye-4mEuE) · [Video analysis](README.md)

## Source / ASR 비교

- Primary analysis: YouTube `ko-orig` auto subtitles. Manual subtitles 없음. `ko`도 수집했으나 `ko-orig`를 기준으로 삼았습니다.
- `en-orig`도 수집됐지만 English dub / alternate caption track이며 원 Korean narration의 manual transcription으로 취급하지 않았습니다. 일부 English podcast playback은 Korean auto track에서 speech가 생략됩니다.
- Auto subtitles: 805개 non-empty events. Caption display intervals의 합집합 1642.95s / 1731.594s. 이는 transcript accuracy나 실제 speech coverage가 아닙니다.
- Independent ASR: faster-whisper 1.2.1 / large-v3 / cuda, logical GPU index 1 (physical GPU 미확인), float16; language auto → `ko` (1.000). VAD on, beam size 5, word timestamps on; inference 260.4s.
- ASR: 649 segments, segment intervals 합집합 1583.58s. Word timestamps는 ASR 추정치이며 WhisperX forced alignment 결과가 아닙니다.
- Diarization은 수행하지 않았습니다. Narrator / inserted speaker 구분은 visual / content context 기반이며 개별 voice identity를 검증하지 않았습니다.
- PyAV 19 `metadata_errors` incompatibility로 최초 inference가 실패했습니다. ffmpeg의 16kHz mono PCM16을 NumPy float32로 읽어 input decoding 경로를 우회한 뒤 재실행했습니다.

### 5초 이상 비어 있는 구간

아래는 interval coverage의 공백입니다. Music / playback / silence / caption omission이 섞이므로 공백 자체가 recognition failure를 뜻하지 않습니다.

| Source | Gap ranges |
| --- | --- |
| ko-orig auto | 04:02–04:10, 11:33–11:39, 11:51–11:59, 20:53–21:07, 26:39–26:47, 26:49–26:55, 26:57–27:05, 27:07–27:30 |
| Whisper | 03:59–04:09, 20:51–20:58, 26:38–27:25 |

### 확인된 차이와 한계

- 15:29–15:32 Rea-video 평가에서 auto subtitles는 부정적 평가, Whisper는 부정 표현이 빠진 긍정적 문장으로 인식합니다. 15:31의 화면 caption을 추가 확인해 부정적 평가가 맞음을 확인했습니다. 부정어 누락으로 의미가 바뀌는 ASR 오류 사례입니다.
- 16:18의 channel name은 auto와 Whisper의 음차가 다릅니다. Arthur Brooks / The Diary Of A CEO / Ali Abdaal 표기는 source description과 화면의 URL list로 확인했습니다.
- 21:45–21:50의 motion 용어는 두 ASR 모두 부정확한 Korean 음차를 만듭니다. 21:46의 화면 caption으로 easing 관련 용어를 확인했지만 정확한 numerical easing / recoil 값은 [불명확]입니다.
- 26:39–27:26 final playback 구간 대부분에서 Korean auto는 music만 표시하고 Whisper도 거의 speech를 출력하지 않습니다. 27:25.99의 짧은 English ending만 포착됐습니다. English excerpt의 전사 완전성은 검증하지 못했습니다.
- 영상에 표시된 model 이름, 작업 시간, credit offer는 두 source에서 비슷하게 인식되어도 사실 검증을 뜻하지 않습니다. 영상 시점 creator claim으로만 유지했습니다.

## Timestamp별 분석 요약

문장 단위 전사가 아닌 section별 paraphrase입니다. `Speaker / context`는 정확한 speaker diarization label이 아닙니다.

| Start–end | Speaker / context | Korean 분석 요약 |
| --- | --- | --- |
| [00:00](https://www.youtube.com/watch?v=Wbrye-4mEuE&t=0s)–00:18 | narrator / UI 설명 | 같은 source와 agent여도 direction에 따라 결과 차이. 화면: 동일 source의 baseline / enhanced vertical output 비교. |
| [00:18](https://www.youtube.com/watch?v=Wbrye-4mEuE&t=18s)–01:37 | narrator / UI 설명 | 세 단계 실험과 creator의 투입 시간 소개. 화면: motion vs live-action graphics와 experiment roadmap. |
| [01:37](https://www.youtube.com/watch?v=Wbrye-4mEuE&t=97s)–02:28 | narrator / UI 설명 | source와 working folder를 먼저 준비. 화면: source clip, Claude Code environment / folder 설정. |
| [02:28](https://www.youtube.com/watch?v=Wbrye-4mEuE&t=148s)–03:17 | narrator / UI 설명 | vertical format, hook, silence trim, translated captions, music, render 전 승인 요청. 화면: natural-language prompt와 approval flow. |
| [03:17](https://www.youtube.com/watch?v=Wbrye-4mEuE&t=197s)–03:57 | narrator / UI 또는 output playback | 작업 분해와 preview / approval 뒤 render. 화면: agent task plan, music candidates와 edit plan. |
| [03:57](https://www.youtube.com/watch?v=Wbrye-4mEuE&t=237s)–04:48 | narrator / UI 또는 output playback | basic cut / captions는 나오지만 잦은 punch-in과 text hierarchy 문제. 화면: first output playback와 critique. |
| [04:48](https://www.youtube.com/watch?v=Wbrye-4mEuE&t=288s)–05:21 | narrator / UI 설명 | visual analysis와 research 기준을 먼저 설계. 화면: branding research prompt / clip color graphic. |
| [05:21](https://www.youtube.com/watch?v=Wbrye-4mEuE&t=321s)–08:07 | narrator / UI 또는 output playback | 여러 research tracks와 style-frame workflow; 병렬 작업 수와 무료 여부는 creator claim. 화면: ego-lite research spaces, analysis document, image results. |
| [08:07](https://www.youtube.com/watch?v=Wbrye-4mEuE&t=487s)–09:27 | narrator / UI 또는 output playback | human이 direction을 선택한 뒤 color / typography guide를 구체화. 화면: direction candidates, visual identity와 style frame. |
| [09:27](https://www.youtube.com/watch?v=Wbrye-4mEuE&t=567s)–10:37 | narrator / UI 또는 output playback | look이 잡혀도 framing, B-roll, motion, music은 미흡. 화면: branded output playback / issues. |
| [10:37](https://www.youtube.com/watch?v=Wbrye-4mEuE&t=637s)–12:13 | narrator / UI 또는 output playback | centering / hook / B-roll / motion 수정 후에도 timing 문제 남음. 화면: 수정 prompt, new output와 sync critique. |
| [12:13](https://www.youtube.com/watch?v=Wbrye-4mEuE&t=733s)–13:13 | narrator / UI 또는 output playback | editable project 전환 시 visual fidelity 손실 경험. 화면: CapCut project transfer와 누락 effects 설명. |
| [13:13](https://www.youtube.com/watch?v=Wbrye-4mEuE&t=793s)–14:18 | narrator / UI 설명 | alignment, motion specification, asset generation을 분리 제안. 화면: WhisperX / motion / Newtake 역할 분리 graphic. |
| [14:18](https://www.youtube.com/watch?v=Wbrye-4mEuE&t=858s)–15:49 | narrator / UI 설명 | look과 motion을 묶어 reusable style components로 표현. 화면: reference analysis criteria와 reusable component concept. |
| [15:49](https://www.youtube.com/watch?v=Wbrye-4mEuE&t=949s)–16:11 | narrator / UI 설명 | agent와 asset generator 연결 방법 소개. 화면: Newtake plugin / MCP installation prompt. |
| [16:11](https://www.youtube.com/watch?v=Wbrye-4mEuE&t=971s)–17:39 | narrator / UI 또는 output playback | reference evidence를 frame / word 단위로 구조화. 화면: reference URLs, agent plan, downloaded frames / word alignment. |
| [17:39](https://www.youtube.com/watch?v=Wbrye-4mEuE&t=1059s)–19:21 | narrator / UI 또는 output playback | style cards와 implementation recipe를 분리해 재사용. 화면: component library, visual timelines, implementation MD, Newtake canvas. |
| [19:21](https://www.youtube.com/watch?v=Wbrye-4mEuE&t=1161s)–20:48 | narrator / UI 또는 output playback | agent가 B-roll / music assets를 요청하고 편집에 사용. 화면: edit prompt, Newtake assets, audio / video preview. |
| [20:48](https://www.youtube.com/watch?v=Wbrye-4mEuE&t=1248s)–22:05 | narrator / UI 또는 output playback | asset / type는 개선되지만 identity와 motion detail 누락. 화면: library 기반 자동 output와 critique. |
| [22:05](https://www.youtube.com/watch?v=Wbrye-4mEuE&t=1325s)–24:00 | narrator / UI 설명 | human selection을 구체적 requirements로 변환. 화면: whiteboard selection, notes, requirements와 context compact. |
| [24:00](https://www.youtube.com/watch?v=Wbrye-4mEuE&t=1440s)–24:57 | narrator / UI 또는 output playback | 장기 render 작업을 관찰하는 방식; 소요 시간은 creator 경험. 화면: requirements에 따른 agent 작업과 Remote Control 설명. |
| [24:57](https://www.youtube.com/watch?v=Wbrye-4mEuE&t=1497s)–26:38 | narrator / UI 또는 output playback | low-res preview에서 문제를 찾고 targeted feedback 반복. 화면: 540×960 preview, component ID feedback, identity board merge. |
| [26:38](https://www.youtube.com/watch?v=Wbrye-4mEuE&t=1598s)–27:30 | narrator / UI 또는 output playback | 반복 수정 후 creator가 제시한 최종 결과. 화면: final vertical output playback. |
| [27:30](https://www.youtube.com/watch?v=Wbrye-4mEuE&t=1650s)–28:16 | narrator / UI 설명 | library / workflow 재사용 및 asset 수정; 시간은 self-report. 화면: time summary, Skill reuse, Newtake project asset list. |
| [28:16](https://www.youtube.com/watch?v=Wbrye-4mEuE&t=1696s)–28:51 | narrator / UI 설명 | beginner template workflow 소개; incentive는 영상 시점 claim. 화면: Newtake tutorial / templates 화면과 credit offer. |

## Raw sources 위치

`C:/Users/pxh7y/orca/workspaces/ai-native-shortform-editor-media/Wbrye-4mEuE/`의 `source.ko-orig.json3`, `subtitles-normalized.json`, `whisper.json`, `comparison-candidates.json`, `audio.wav`를 내부 분석에 사용했습니다. Raw full text는 repo 문서에 복제하지 않았습니다. `comparison-candidates.json`은 timestamp overlap에 따른 review 후보이며 WER / correctness 판정이 아닙니다.
