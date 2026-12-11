# Reference video analysis


3개 reference의 전체 구간을 검토하고 **52 sections, 58 feature entries, 52 compressed captures**로 정리했습니다. 목적은 [Project README](../../README.md)의 P0 / P1 / P2와 다음 product direction을 논의할 근거를 만드는 것입니다. 제품 구현이나 direction을 확정한 문서는 아닙니다.

## Video index

| Video | Source / Upload / Duration | Analysis | Captures |
| --- | --- | --- | --- |
| V1 — Claude editing Skills short | [YouTube](https://www.youtube.com/watch?v=a_MedBjLMfA) · 오웬 \| 게으른 빌더 · 2026-12-10 · 00:16 | [Analysis / features](a_MedBjLMfA/README.md) · [Timestamp 요약](a_MedBjLMfA/transcript.md) · [labels.json](a_MedBjLMfA/labels.json) | 12 |
| V2 — Final Cut source / storage 관리 | [YouTube](https://www.youtube.com/watch?v=UthXRCRqGgA) · 가치 크는 전인턴 · 2025-01-16 · 11:09 | [Analysis / features](UthXRCRqGgA/README.md) · [Timestamp 요약](UthXRCRqGgA/transcript.md) · [labels.json](UthXRCRqGgA/labels.json) | 15 |
| V3 — Claude / Newtake editing experiment | [YouTube](https://www.youtube.com/watch?v=Wbrye-4mEuE) · 디자인하는AI · 2026-12-03 · 28:52 | [Analysis / features](Wbrye-4mEuE/README.md) · [Timestamp 요약](Wbrye-4mEuE/transcript.md) · [labels.json](Wbrye-4mEuE/labels.json) | 25 |

**V1:** Music 중심의 short가 10개 Skills / tools를 빠른 numbered overlays로 소개합니다. 핵심 정보가 화면 text에 있어 subtitles / ASR만으로는 tool 목록을 알 수 없습니다. 실행 과정 없는 promotional samples를 feature 검증으로 오해하지 않도록 모두 claim으로 분류했습니다.

**V2:** Library / Event / Project, topic별 project organization, generated-media cleanup, archive / retention을 설명합니다. 실제 Final Cut dialog와 options는 확인되지만 제목의 storage 감소 비율은 전후 측정으로 입증되지 않습니다. 우리 제품의 source / derived asset / project 구조를 검토할 때 참고할 수 있습니다.

**V3:** Single prompt, branding research, reusable style library와 Newtake assets를 차례로 적용합니다. 편집 품질은 static style guide만으로 완성되지 않았고, motion / timing specification, human selection, low-resolution preview와 targeted feedback을 거치며 개선됩니다. Creator의 결과 비교를 관찰했으며 해당 tools를 직접 실행한 benchmark는 아닙니다.

[Synthesis](synthesis.md)에서 feature matrix, 공통 패턴, P0/P1/P2 매핑, gaps / open questions와 **3개 candidate directions의 pros / cons**를 비교할 수 있습니다.

## 제작 방법과 Evidence 범위

수집일은 **2026-12-11 KST**입니다. Upload dates / titles / channels / views / description / chapters는 YouTube가 yt-dlp에 반환한 metadata를 사용했습니다. Views는 해당 시점 snapshot입니다. Video와 description에 등장한 pricing, 무료 정책, credit offer, model 명칭은 현재 product specification으로 검증하지 않았습니다.

1. **Acquisition:** `yt-dlp --skip-download --dump-json`으로 세 source metadata를 확보했습니다. 최초 version 2026.08.19에서 2026.12.06으로 update한 뒤 MP4 / auto subtitles / info JSON을 받았습니다. JavaScript challenge warning은 있었으나 media download는 모두 성공했습니다. Bot check, sign-in, 403으로 막힌 source가 없어 alternative player client, browser cookies, ego-browser / Aside fallback을 실행하지 않았습니다.
2. **Subtitles:** Manual track는 세 영상 모두 없었습니다. `ko-orig` auto를 primary text evidence로 사용했고 `ko`도 보관했습니다. V3에는 `en-orig` alternate track도 있었으나 Korean 원 narration과 동일한 manual transcript가 아닙니다.
3. **Independent ASR:** ffmpeg로 mono PCM16 / 16kHz WAV를 만들고 `faster-whisper 1.2.1`, `large-v3`, language auto, VAD, beam size 5, word timestamps를 사용했습니다. CUDA logical index 1 / float16으로 실행했으나 UUID·PCI mapping을 이 run에 기록하지 않아 **physical GPU가 3090인지는 미확인**입니다. 별도 UUID-pinned [3090 benchmark](../background/rtx3090-usage.md#실제-benchmark)와 구분합니다. 처음 발생한 PyAV 19 input-decoding incompatibility는 NumPy audio array를 직접 입력해 해결했습니다. **WhisperX는 이번 분석에 실행하지 않았습니다.**
4. **Visual review:** `ffmpeg select='gt(scene,0.3)'`와 `showinfo`로 transition 후보와 timestamp를 기록했습니다. V1은 1초, V2는 15초, V3는 20초 간격의 내부 review frames를 생성해 147개 frames / 14개 contact sheets를 확인하고, feature별 targeted frames를 추가했습니다. 이것은 영상 전체를 frame-by-frame 수동 확인했다는 뜻이 아닙니다.
5. **Labeling:** Auto subtitles 전체와 visual review / targeted captures를 대조해 semantic sections를 나눴습니다. 실제 MP4 duration 끝까지 빈 구간 없이 포함합니다. README tables와 `labels.json.sections` / `features`는 같은 reviewed data에서 만들었습니다.
6. **Captures:** Scene candidates와 feature timestamps를 참고해 JPEG를 선별했습니다. Width 최대 1280 px, Pillow quality 80, per-video 최대 25개입니다. 이미지는 UI / output 분석의 제한된 evidence로 사용하며 raw media나 full-resolution frame dumps는 repo에 없습니다.

### Transcript 제공 범위

`transcript.md`는 **full transcript가 아닌 timestamp별 Korean 분석 요약**입니다. URL로 제공된 저작물의 전사 전문 / 번역 전문은 재게시할 수 없어 이 형태로 대체했습니다. 세 영상 모두 재배포를 허용하는 license가 확인되지 않았고, V2 description에는 secondary use 제한도 있습니다. Original speech는 source player에서 확인할 수 있습니다.

Source 비교에서는 실제 ASR의 language / segment count / interval gaps와 확인한 오류를 기록했습니다. Auto captions와 Whisper 어느 쪽도 정답으로 가정하지 않습니다. Caption display coverage, ASR segment coverage, word-timestamp estimate는 각각 다른 값이며 accuracy / WER / forced-alignment 성능을 뜻하지 않습니다. 불명확한 voice는 `[불명확]`, 검증하지 못한 해석은 `[추정]`으로 표시합니다.

### Observation과 Product 검증의 구분

| Label | 뜻 |
| --- | --- |
| `shown` | 이 영상 안에 UI / 결과가 보임. 분석자가 product를 직접 실행했다는 뜻은 아님 |
| `claimed` | 설명 / copy는 있으나 그 기능의 실제 작동 / 정확도는 확인되지 않음 |
| `explained` | concept / 개인 workflow 설명 |

Scene-change rate는 각각 **38.43 / 6.46 / 2.88 events/min**입니다. Overlay replacement, graphic transition, crop / zoom을 camera cuts와 구분하지 못하므로 **[추정] cut-rate proxy**로만 기록합니다. V1에서 눈으로 분류한 card transitions 11회는 detector events 10회와 다릅니다. V3의 long tutorial 전체와 그 안의 shortform outputs도 별도 분석 단위입니다.

## Files / 재현 경로

Repo 안에는 이 문서, synthesis, video별 README / timestamp 요약 / labels와 compressed JPEG만 있습니다.

Raw evidence root:

`C:/Users/pxh7y/orca/workspaces/ai-native-shortform-editor-media/<video_id>/`

| File / directory | 내용 |
| --- | --- |
| `metadata.json` | 최초 dump-json의 video별 JSON |
| `source.info.json` | download 시점 전체 metadata, description, chapters, subtitles / format 정보 |
| `source.mp4`, `audio.wav`, `probe.json` | source media, ASR용 PCM, 실제 stream / duration |
| `source.ko-orig.json3`, `source.ko.json3` | YouTube automatic captions |
| `source.en-orig.json3` | V3 alternate English auto track |
| `subtitles-normalized.json`, `whisper.json` | 내부 source 비교용 text / word-timestamp evidence |
| `comparison-candidates.json` | segment-overlap 기반 review 후보; accuracy score 아님 |
| `scene-detection.log`, `analysis.json` | scene threshold / candidate timestamps / 계산된 rate |
| `review-frames/`, `contact-*.jpg`, `target-*.png` | 내부 visual review 자료. repo에는 복제하지 않음 |

작업용 scripts는 media root의 `analyze_media.py`, `run_whisper.py`, `editorial_data.py`, `build_docs.py`에 있습니다. Scripts / caches / raw full text는 Git 대상이 아닙니다. `build_docs.py`는 video별 문서를 reviewed data에서 재생성하며, synthesis / index는 수작업으로 작성했습니다. 재생성 전에 scripts와 의도된 변경을 검토하세요.

핵심 commands 예시 (PowerShell; 실제 output은 모두 external media folder 지정):

```powershell
python -m yt_dlp --skip-download --dump-json --no-playlist 'https://youtu.be/<video_id>'

python -m yt_dlp --js-runtimes node --no-playlist --write-info-json `
  --write-subs --write-auto-subs --sub-langs 'ko.*,en-orig' --sub-format json3 `
  -f 'bv[height<=1080][ext=mp4]+ba[language^=ko]/bv[height<=1080]+ba/b[height<=1080]' `
  --merge-output-format mp4 `
  -o 'C:/Users/pxh7y/orca/workspaces/ai-native-shortform-editor-media/%(id)s/source.%(ext)s' `
  'https://youtu.be/<video_id>'

ffmpeg -i '<external-video-folder>/source.mp4' `
  -vf "select='gt(scene,0.3)',showinfo" -an -fps_mode vfr -f null -

ffmpeg -i '<external-video-folder>/source.mp4' -vn -ar 16000 -ac 1 `
  '<external-video-folder>/audio.wav'
```

Raw JSON / log 저장은 작업용 Python scripts에서 UTF-8로 수행했습니다. Windows PowerShell `>`의 UTF-16 output은 최초 dump-json 분리 시 UTF-8로 정규화했습니다. GPU별 index는 이 machine에서 관찰한 값이며 다른 machine에서는 확인 후 지정해야 합니다.

## 검증 / 남은 제한

- Section의 연속 coverage, valid JSON, feature / capture references, 142개 local Markdown links, JPEG format / width / quality / count, repo 내 raw-media 부재를 검증했습니다. 52개 JPEG 합계는 약 4.4 MB이며 정확한 수치는 [_tasks/01_progress.md](../../_tasks/01_progress.md)에 기록했습니다. 검증 script와 결과 JSON은 external media root의 `validate_docs.py` / `validation-report.json`에 있습니다.
- Full transcript / full translation은 제공하지 않습니다. 현재 style 분석은 source 관찰과 독립 ASR에 근거하며, 모든 cut / easing / caption offset의 수동 frame-level 측정을 포함하지 않습니다.
- Product website의 현재 기능 / 가격, source repository의 코드 관계 / license, 실제 AI tool의 성공률은 조사 범위 밖입니다. 특히 V1의 10개 이름을 같은 이름의 GitHub repository와 임의로 연결하지 않았습니다.
- 초기 분석은 commit `04770d0`에, background 조사는 `390aaae`에 있습니다. 이번 red-team 수정은 working tree에만 남기며 commit / push / remote 접근을 하지 않습니다.
