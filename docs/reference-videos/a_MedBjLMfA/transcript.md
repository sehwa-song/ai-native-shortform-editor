# Timestamp 분석 요약 — 17만 만들어 준 최고의 클로드 편집 스킬 10개 #claude

이 파일은 full transcript가 아닙니다. URL로 제공된 영상의 전문과 번역 전문은 재게시할 수 없어, 전체 구간을 따라가는 분석 요약으로 대체했습니다. Original narration은 Korean 중심이고, English excerpt가 있는 구간도 Korean content summary만 제공합니다. 발화의 원문을 확인하려면 source player를 사용하세요.

[YouTube source](https://www.youtube.com/watch?v=a_MedBjLMfA) · [Video analysis](README.md)

## Source / ASR 비교

- Primary analysis: YouTube `ko-orig` auto subtitles. Manual subtitles 없음. `ko`도 수집했으나 `ko-orig`를 기준으로 삼았습니다.
- Auto subtitles: 2개 non-empty events. Caption display intervals의 합집합 2.75s / 15.614s. 이는 transcript accuracy나 실제 speech coverage가 아닙니다.
- Independent ASR: faster-whisper 1.2.1 / large-v3 / cuda, logical GPU index 1 (physical GPU 미확인), float16; language auto → `nn` (0.613). VAD on, beam size 5, word timestamps on; inference 2.1s.
- ASR: 0 segments, segment intervals 합집합 0.00s. Word timestamps는 ASR 추정치이며 WhisperX forced alignment 결과가 아닙니다.
- Diarization은 수행하지 않았습니다. Narrator / inserted speaker 구분은 visual / content context 기반이며 개별 voice identity를 검증하지 않았습니다.
- PyAV 19 `metadata_errors` incompatibility로 최초 inference가 실패했습니다. ffmpeg의 16kHz mono PCM16을 NumPy float32로 읽어 input decoding 경로를 우회한 뒤 재실행했습니다.

### 5초 이상 비어 있는 구간

아래는 interval coverage의 공백입니다. Music / playback / silence / caption omission이 섞이므로 공백 자체가 recognition failure를 뜻하지 않습니다.

| Source | Gap ranges |
| --- | --- |
| ko-orig auto | 00:00–00:11 |
| Whisper | 00:00–00:15 |

### 확인된 차이와 한계

- Whisper VAD 이후 speech segments가 0개입니다. 자동 language detection은 nn / 0.613으로 나왔지만 music 중심 input의 language 판정으로 해석하지 않았습니다.
- YouTube auto에는 11.79초의 music label과 14.88초의 짧은 발화 후보가 있습니다. Whisper에는 대응 발화가 없어 마지막 발화는 [불명확]으로 남겼습니다.
- 핵심 tool 목록은 화면 text에서 읽었습니다. Auto subtitles나 ASR만 사용하면 이 영상의 핵심 내용을 놓칩니다.

## Timestamp별 분석 요약

문장 단위 전사가 아닌 section별 paraphrase입니다. `Speaker / context`는 정확한 speaker diarization label이 아닙니다.

| Start–end | Speaker / context | Korean 분석 요약 |
| --- | --- | --- |
| [00:00](https://www.youtube.com/watch?v=a_MedBjLMfA&t=0s)–00:01 | music / overlay (speech 미확인) | 성과 숫자와 무료 tool 목록으로 attention 유도; 성과 인과관계 미검증. 화면: 작업실의 person / monitor, 큰 숫자와 무료 Skills headline. |
| [00:01](https://www.youtube.com/watch?v=a_MedBjLMfA&t=1s)–00:02 | music / overlay (speech 미확인) | 여러 style로 자동 편집한다는 소개. 화면: Ghost-editor sample grid. |
| [00:02](https://www.youtube.com/watch?v=a_MedBjLMfA&t=2s)–00:03 | music / overlay (speech 미확인) | motion graphics용 Skills 묶음이라는 소개. 화면: Motion-skills motion graphic samples. |
| [00:03](https://www.youtube.com/watch?v=a_MedBjLMfA&t=3s)–00:05 | music / overlay (speech 미확인) | trim, captions, audio level 작업 자동화 소개. 화면: ffmpeg-skill editor / terminal screenshot. |
| [00:05](https://www.youtube.com/watch?v=a_MedBjLMfA&t=5s)–00:06 | music / overlay (speech 미확인) | reference motion graphics 재현을 지원한다는 소개. 화면: MotionClone before/after examples. |
| [00:06](https://www.youtube.com/watch?v=a_MedBjLMfA&t=6s)–00:07 | music / overlay (speech 미확인) | YouTube 내용을 이해하는 Skill이라는 소개. 화면: Claude-youtube YouTube card. |
| [00:07](https://www.youtube.com/watch?v=a_MedBjLMfA&t=7s)–00:08 | music / overlay (speech 미확인) | viral video의 frame 분석과 재현을 지원한다는 소개. 화면: Rea-video 반복 sample frames. |
| [00:08](https://www.youtube.com/watch?v=a_MedBjLMfA&t=8s)–00:10 | music / overlay (speech 미확인) | cut, motion graphics, sound effects를 다루는 AI editor라는 소개. 화면: Hyperframes sample catalog. |
| [00:10](https://www.youtube.com/watch?v=a_MedBjLMfA&t=10s)–00:11 | music / overlay (speech 미확인) | 3D camera / object rendering을 지원한다는 소개. 화면: Threejs-skills globe / dashboard. |
| [00:11](https://www.youtube.com/watch?v=a_MedBjLMfA&t=11s)–00:12 | music / overlay (speech 미확인) | research, assets, editing, final output 자동화를 소개. 화면: OpenMontage cinematic sample images. |
| [00:12](https://www.youtube.com/watch?v=a_MedBjLMfA&t=12s)–00:13 | music / overlay (speech 미확인) | editing Skills collection 소개. 화면: Awesome claude video skills catalog. |
| [00:13](https://www.youtube.com/watch?v=a_MedBjLMfA&t=13s)–00:15 | music / overlay (speech 미확인) | comment를 통한 guide 전달 유도. 화면: comment keyword와 DM 안내 overlay. |

## Raw sources 위치

`C:/Users/pxh7y/orca/workspaces/ai-native-shortform-editor-media/a_MedBjLMfA/`의 `source.ko-orig.json3`, `subtitles-normalized.json`, `whisper.json`, `comparison-candidates.json`, `audio.wav`를 내부 분석에 사용했습니다. Raw full text는 repo 문서에 복제하지 않았습니다. `comparison-candidates.json`은 timestamp overlap에 따른 review 후보이며 WER / correctness 판정이 아닙니다.
