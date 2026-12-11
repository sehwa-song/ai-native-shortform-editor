# Timestamp 분석 요약 — 채널 4개 편집자의 정리 방법 (feat. 용량 1/10로 만드는 기능)

이 파일은 full transcript가 아닙니다. URL로 제공된 영상의 전문과 번역 전문은 재게시할 수 없어, 전체 구간을 따라가는 분석 요약으로 대체했습니다. Original narration은 Korean 중심이고, English excerpt가 있는 구간도 Korean content summary만 제공합니다. 발화의 원문을 확인하려면 source player를 사용하세요.

[YouTube source](https://www.youtube.com/watch?v=UthXRCRqGgA) · [Video analysis](README.md)

## Source / ASR 비교

- Primary analysis: YouTube `ko-orig` auto subtitles. Manual subtitles 없음. `ko`도 수집했으나 `ko-orig`를 기준으로 삼았습니다.
- Auto subtitles: 276개 non-empty events. Caption display intervals의 합집합 666.47s / 668.514s. 이는 transcript accuracy나 실제 speech coverage가 아닙니다.
- Independent ASR: faster-whisper 1.2.1 / large-v3 / cuda, logical GPU index 1 (physical GPU 미확인), float16; language auto → `ko` (0.999). VAD on, beam size 5, word timestamps on; inference 61.2s.
- ASR: 164 segments, segment intervals 합집합 600.20s. Word timestamps는 ASR 추정치이며 WhisperX forced alignment 결과가 아닙니다.
- Diarization은 수행하지 않았습니다. Narrator / inserted speaker 구분은 visual / content context 기반이며 개별 voice identity를 검증하지 않았습니다.
- PyAV 19 `metadata_errors` incompatibility로 최초 inference가 실패했습니다. ffmpeg의 16kHz mono PCM16을 NumPy float32로 읽어 input decoding 경로를 우회한 뒤 재실행했습니다.

### 5초 이상 비어 있는 구간

아래는 interval coverage의 공백입니다. Music / playback / silence / caption omission이 섞이므로 공백 자체가 recognition failure를 뜻하지 않습니다.

| Source | Gap ranges |
| --- | --- |
| ko-orig auto | 없음 |
| Whisper | 10:29–11:08 |

### 확인된 차이와 한계

- 04:39–04:51의 menu / option 명칭은 auto subtitles의 음차가 부정확하고 Whisper도 proxy 등의 spelling을 완전히 복원하지 못했습니다. 화면 dialog의 English labels를 feature table의 기준으로 삼았습니다.
- Whisper의 07:53.78–08:00.06에는 비슷한 문장의 반복 segments와 0.02초짜리 segment가 있어 ASR artifact 후보로 표시했습니다. 원문처럼 복제하지 않고 retention 설명으로만 요약했습니다.
- 10:31 이후는 music / café outro입니다. Auto가 끝부분에 짧은 발화 후보를 만들었지만 Whisper의 마지막 speech는 약 10:29.82입니다. 끝부분 voice의 정확한 단어는 [불명확]이며 요약에서 전사하지 않았습니다.
- 두 source의 segment 길이와 경계가 다릅니다. Timestamp overlap 비교는 review 후보를 찾는 용도이며 WER 또는 correctness 점수가 아닙니다.

## Timestamp별 분석 요약

문장 단위 전사가 아닌 section별 paraphrase입니다. `Speaker / context`는 정확한 speaker diarization label이 아닙니다.

| Start–end | Speaker / context | Korean 분석 요약 |
| --- | --- | --- |
| [00:00](https://www.youtube.com/watch?v=UthXRCRqGgA&t=0s)–00:36 | narrator / UI 설명 | source 검색과 storage 문제를 먼저 예고. 화면: bookshelf B-roll와 presenter의 storage 문제 preview. |
| [00:36](https://www.youtube.com/watch?v=UthXRCRqGgA&t=36s)–01:56 | narrator / UI 설명 | 여러 channel의 편집 경험으로 workflow 설명. 화면: presenter, topic badge. |
| [01:56](https://www.youtube.com/watch?v=UthXRCRqGgA&t=116s)–02:23 | narrator / UI 설명 | container와 source group, output project의 구분. 화면: Library / Event / Project concept graphic. |
| [02:23](https://www.youtube.com/watch?v=UthXRCRqGgA&t=143s)–03:50 | narrator / UI 또는 output playback | topic별 Library 분리 방식을 선호. 화면: presenter와 bookshelf / topic graphic. |
| [03:50](https://www.youtube.com/watch?v=UthXRCRqGgA&t=230s)–04:35 | narrator / UI 설명 | 많은 imported source와 generated data가 storage 부담을 만듦. 화면: source folder / bookshelf 비유와 presenter. |
| [04:35](https://www.youtube.com/watch?v=UthXRCRqGgA&t=275s)–04:54 | narrator / UI 또는 output playback | render / optimized / proxy 등의 generated media 삭제 UI. 화면: Final Cut File menu와 Delete Generated Library Files dialog. |
| [04:54](https://www.youtube.com/watch?v=UthXRCRqGgA&t=294s)–05:31 | narrator / UI 설명 | 필요한 generated data는 다시 만들 수 있다는 설명. 화면: presenter 및 deletion options 재표시. |
| [05:31](https://www.youtube.com/watch?v=UthXRCRqGgA&t=331s)–06:21 | narrator / UI 또는 output playback | 일반적으로 topic별 Library, 필요하면 여러 Projects 허용. 화면: Final Cut Library sidebar와 여러 Projects example. |
| [06:21](https://www.youtube.com/watch?v=UthXRCRqGgA&t=381s)–06:57 | narrator / UI 설명 | Library와 original / one-off assets를 묶어 archive. 화면: presenter, folder packaging 설명. |
| [06:57](https://www.youtube.com/watch?v=UthXRCRqGgA&t=417s)–08:00 | narrator / UI 설명 | 자기 content와 branded content의 보관 기간을 다르게 운영. 화면: presenter와 retention text. |
| [08:00](https://www.youtube.com/watch?v=UthXRCRqGgA&t=480s)–08:29 | narrator / UI 설명 | client source는 더 오래 보관한다는 개인 방침. 화면: client archive 설명. |
| [08:29](https://www.youtube.com/watch?v=UthXRCRqGgA&t=509s)–08:58 | narrator / UI 또는 output playback | 작업용 / archive용 storage 역할 구분. 화면: HDD / SSD two-column graphic. |
| [08:58](https://www.youtube.com/watch?v=UthXRCRqGgA&t=538s)–09:32 | narrator / UI 설명 | 재사용 가능 source의 retention은 별도로 판단. 화면: vlog source 보관 설명. |
| [09:32](https://www.youtube.com/watch?v=UthXRCRqGgA&t=572s)–10:31 | narrator / UI 설명 | 개인 workflow 공유 요청; 보편적 정답으로 주장하지 않음. 화면: presenter의 마무리 및 comment 요청. |
| [10:31](https://www.youtube.com/watch?v=UthXRCRqGgA&t=631s)–11:08 | music / B-roll | endcard background; 추가 editing feature 시연 없음. 화면: dimmed café / vlog footage. |

## Raw sources 위치

`C:/Users/pxh7y/orca/workspaces/ai-native-shortform-editor-media/UthXRCRqGgA/`의 `source.ko-orig.json3`, `subtitles-normalized.json`, `whisper.json`, `comparison-candidates.json`, `audio.wav`를 내부 분석에 사용했습니다. Raw full text는 repo 문서에 복제하지 않았습니다. `comparison-candidates.json`은 timestamp overlap에 따른 review 후보이며 WER / correctness 판정이 아닙니다.
