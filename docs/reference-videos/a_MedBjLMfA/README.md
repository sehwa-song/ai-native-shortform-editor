# 17만 만들어 준 최고의 클로드 편집 스킬 10개 #claude


[YouTube source](https://www.youtube.com/watch?v=a_MedBjLMfA) · [Timestamp 요약 / source 비교](transcript.md) · [Machine-readable labels](labels.json) · [Cross-video synthesis](../synthesis.md)

Claude에 연결해 사용할 수 있다는 10개 editing Skills / tools를 15.61초의 listicle로 소개합니다. 짧은 background shot 위에 tool별 promotional image와 benefit copy를 교체합니다. 실제 input → command → output 실행 과정은 없으므로 이 영상은 기능 검증보다 discovery와 shortform 구성의 reference입니다.

## Metadata

| Field | 확인 결과 |
| --- | --- |
| Channel | 오웬  /  게으른 빌더 |
| Upload date | 2026-12-10 |
| Duration | YouTube 00:16 / ffprobe 15.614s |
| Views | 20,239 — 2026-12-11 수집 snapshot |
| Source format | 608×1080, 30/1 fps; format 788+251 |
| Language | Korean 중심 |
| Subtitles | manual 없음 / ko-orig auto 사용 |
| License | metadata license=null; 재배포 허락 확인되지 않음 |
| Description 요약 | Pinned comment 확인과 subscription을 요청합니다. 개별 Skill repository URL이나 installation instructions는 description에 없습니다. |
| Raw evidence | repo 밖 `C:/Users/pxh7y/orca/workspaces/ai-native-shortform-editor-media/a_MedBjLMfA/` |

Description 전문, raw metadata, media, subtitles, ASR는 위 external folder에 보관했습니다. 본 문서의 title은 원문이고 나머지 설명은 분석자의 요약입니다. Views, offer, pricing 관련 언급은 수집 / 영상 시점 정보입니다.

Chapters: source metadata에 없음. 아래 sections는 분석자가 나눴습니다.

## 전체 Section labeling

시간은 실제 MP4의 시작 기준, end-exclusive입니다. Section 경계는 semantic boundary이며 모든 cut을 열거한 shot list가 아닙니다. 마지막 end까지 빈 구간 없이 포함합니다.

| ID / Start–end | Type | On-screen / Subject | Editing technique | Key claim / 해석 |
| --- | --- | --- | --- | --- |
| S01 00:00.000–00:01.333 | hook | 작업실의 person / monitor, 큰 숫자와 무료 Skills headline / person + overlay | continuous background shot, yellow/white bold text | 성과 숫자와 무료 tool 목록으로 attention 유도; 성과 인과관계 미검증 |
| S02 00:01.333–00:02.600 | feature | Ghost-editor sample grid / product montage | hard overlay replacement | 여러 style로 자동 편집한다는 소개 |
| S03 00:02.600–00:03.933 | feature | Motion-skills motion graphic samples / product montage | numbered title + sample overlay | motion graphics용 Skills 묶음이라는 소개 |
| S04 00:03.933–00:05.200 | feature | ffmpeg-skill editor / terminal screenshot / UI image | hard overlay replacement | trim, captions, audio level 작업 자동화 소개 |
| S05 00:05.200–00:06.467 | feature | MotionClone before/after examples / product montage | stacked sample images | reference motion graphics 재현을 지원한다는 소개 |
| S06 00:06.467–00:07.667 | feature | Claude-youtube YouTube card / product image | title + large overlay | YouTube 내용을 이해하는 Skill이라는 소개 |
| S07 00:07.667–00:08.867 | feature | Rea-video 반복 sample frames / product montage | multi-frame comparison | viral video의 frame 분석과 재현을 지원한다는 소개 |
| S08 00:08.867–00:10.067 | feature | Hyperframes sample catalog / product montage | sample catalog overlay | cut, motion graphics, sound effects를 다루는 AI editor라는 소개 |
| S09 00:10.067–00:11.300 | feature | Threejs-skills globe / dashboard / product image | title + screenshot | 3D camera / object rendering을 지원한다는 소개 |
| S10 00:11.300–00:12.567 | feature | OpenMontage cinematic sample images / product montage | two-image overlay | research, assets, editing, final output 자동화를 소개 |
| S11 00:12.567–00:13.767 | feature | Awesome claude video skills catalog / catalog | numbered title + grid | editing Skills collection 소개 |
| S12 00:13.767–00:15.614 | CTA | comment keyword와 DM 안내 overlay / person + overlay | large central text | comment를 통한 guide 전달 유도 |

## Feature inventory와 Evidence captures

`shown`: 영상 안에서 UI / output 확인. `claimed`: 설명 또는 copy로만 소개. `explained`: concept / 개인 workflow. `shown`도 이 분석에서 product를 직접 실행했다는 뜻은 아닙니다. 같은 capture를 여러 feature의 context로 재사용하며, 실행 장면이 없는 항목은 그 한계를 명시합니다.

| ID / Feature | 하는 일 / UI | Timestamp | Evidence / 한계 | Capture |
| --- | --- | --- | --- | --- |
| F01 Ghost-editor | 19개 style로 자동 편집한다고 소개<br>UI: style sample thumbnail grid | [00:01](https://www.youtube.com/watch?v=a_MedBjLMfA&t=1s) | **claimed**<br>영상 속 수치와 지원 style은 실제 실행으로 확인하지 않음 | ![Ghost-editor](captures/0001900-ghost-editor.jpg) |
| F02 Motion-skills | motion graphics 제작에 쓸 19개 Skills 묶음 소개<br>UI: motion sample collage | [00:03](https://www.youtube.com/watch?v=a_MedBjLMfA&t=3s) | **claimed**<br>개별 Skill 목록 / installation / output 생성 미확인 | ![Motion-skills](captures/0003200-motion-skills.jpg) |
| F03 ffmpeg-skill | 불필요 구간 trim, captions 삽입, audio level 조정을 소개<br>UI: dark editor + code panel image | [00:04](https://www.youtube.com/watch?v=a_MedBjLMfA&t=4s) | **claimed**<br>actual command나 전후 waveform은 보이지 않음 | ![ffmpeg-skill](captures/0004500-ffmpeg-skill.jpg) |
| F04 MotionClone | reference motion graphics를 다른 style로 재구성한다고 소개<br>UI: 여러 motion graphics sample | [00:05](https://www.youtube.com/watch?v=a_MedBjLMfA&t=5s) | **claimed**<br>reference URL 처리와 fidelity를 검증하지 않음 | ![MotionClone](captures/0005800-motionclone.jpg) |
| F05 Claude-youtube | YouTube 내용 이해를 지원한다고 소개<br>UI: YouTube thumbnail / card | [00:07](https://www.youtube.com/watch?v=a_MedBjLMfA&t=7s) | **claimed**<br>frame / audio / transcript 중 실제 ingestion source 불명확 | ![Claude-youtube](captures/0007000-claude-youtube.jpg) |
| F06 Rea-video | viral video를 frame 단위로 분석하고 비슷하게 만든다고 소개<br>UI: reference / product sample frames | [00:08](https://www.youtube.com/watch?v=a_MedBjLMfA&t=8s) | **claimed**<br>분석 schema와 재현 output 검증 없음 | ![Rea-video](captures/0008200-rea-video.jpg) |
| F07 Hyperframes | cut editing, motion graphics, sound effects를 묶어 소개<br>UI: editing examples catalog | [00:09](https://www.youtube.com/watch?v=a_MedBjLMfA&t=9s) | **claimed**<br>AI editor 작동 과정 미시연 | ![Hyperframes](captures/0009500-hyperframes.jpg) |
| F08 Threejs-skills | camera motion과 3D object rendering을 지원한다고 소개<br>UI: globe dashboard sample | [00:10](https://www.youtube.com/watch?v=a_MedBjLMfA&t=10s) | **claimed**<br>3D scene 편집 / export 미시연 | ![Threejs-skills](captures/0010700-threejs.jpg) |
| F09 OpenMontage | natural language로 research, asset collection, editing, output을 자동화한다고 소개<br>UI: cinematic sample images | [00:11](https://www.youtube.com/watch?v=a_MedBjLMfA&t=11s) | **claimed**<br>asset provenance, timeline, render 결과 검증 없음 | ![OpenMontage](captures/0011900-openmontage.jpg) |
| F10 Awesome claude video skills | 64개 editing Skills를 모았다고 소개<br>UI: category별 sample grid | [00:13](https://www.youtube.com/watch?v=a_MedBjLMfA&t=13s) | **claimed**<br>collection 크기와 링크 / license 미검증 | ![Awesome claude video skills](captures/0013100-awesome-skills.jpg) |

### Capture provenance

Feature timestamp는 narration / demonstration의 reference이고, 아래 capture timestamp가 실제 JPEG seek 시점입니다. Scene detector로 전환 후보를 찾은 다음 반복 / 흐린 frame을 피하도록 targeted seek를 사용했습니다.

| Capture | MP4 timestamp |
| --- | --- |
| [hook](captures/0000500-hook.jpg) | 00:00.500 |
| [ghost-editor](captures/0001900-ghost-editor.jpg) | 00:01.900 |
| [motion-skills](captures/0003200-motion-skills.jpg) | 00:03.200 |
| [ffmpeg-skill](captures/0004500-ffmpeg-skill.jpg) | 00:04.500 |
| [motionclone](captures/0005800-motionclone.jpg) | 00:05.800 |
| [claude-youtube](captures/0007000-claude-youtube.jpg) | 00:07.000 |
| [rea-video](captures/0008200-rea-video.jpg) | 00:08.200 |
| [hyperframes](captures/0009500-hyperframes.jpg) | 00:09.500 |
| [threejs](captures/0010700-threejs.jpg) | 00:10.700 |
| [openmontage](captures/0011900-openmontage.jpg) | 00:11.900 |
| [awesome-skills](captures/0013100-awesome-skills.jpg) | 00:13.100 |
| [cta](captures/0014400-cta.jpg) | 00:14.400 |

## 영상 자체의 Editing style

- Scene-change proxy: **10 events / 15.614s = 38.43 events/min**. `ffmpeg select=gt(scene,0.3)` 기준입니다. 실제 camera cut rate는 별도 manual shot count를 하지 않았으므로 **[추정] cut-rate proxy**로만 사용합니다.
- Visual card boundaries는 11회로 분류했습니다. 이는 42.27 overlay transitions/min이며 camera cuts/min과 다릅니다.
- Hook는 첫 frame부터 숫자 성과 + 무료 Skills + 목록 크기를 큰 text로 제시합니다. 첫 3초 안에 hook와 첫 tool, 두 번째 tool의 시작까지 들어옵니다.
- 608×1080, 30 fps의 vertical source입니다. 화면의 폭은 일반적인 1080×1920 source보다 작으므로 capture 확대가 detail을 복원하지는 않습니다.
- 대부분 약 1.2–1.3초마다 tool card가 바뀝니다. Yellow tool title, 작은 white benefit copy, 중앙의 screenshot / montage라는 hierarchy를 유지합니다. 말하는 narration보다 overlay text가 핵심 정보입니다.
- Background person shot은 이어지고 앞의 overlay만 교체됩니다. 따라서 overlay change 10회라는 detector 수치를 camera cut 10회로 해석하면 안 됩니다. Card 8→9의 경계는 detector에 잡히지 않아 visual sampling 기준 약 11.3초 [추정]입니다.
- Music 중심입니다. Auto subtitles가 music과 짧은 말만 인식하므로 화면의 10개 tool 설명을 transcript에서 복원할 수 없습니다. Speed ramp / 별도 transition effect는 검토 frames에서 확인되지 않았습니다.
- 제품 적용 [추정]: numbered list template, title/description/screenshot layers, beat에 맞춘 card replacement를 재사용 가능한 edit commands로 표현하기 좋습니다.

## Source와 불확실성

- 성과 숫자 17만의 metric / 단위는 명확하지 않습니다. 무료 여부, Skill별 지원 수량은 제작자의 claim이며 외부 product 검증을 하지 않았습니다.
- 영상에 표시된 tool spelling을 사용했습니다. 같은 이름의 repository와 동일한 tool인지 확인하지 않았습니다.
- Acquisition: yt-dlp 2026.12.06 직접 download 성공. 첫 metadata 추출은 2026.08.19였고 이후 update했습니다. JS challenge warning이 있었지만 media / subtitles download는 성공했습니다. player-client / cookie / browser fallback은 필요하지 않았습니다.
- Captures: 12 JPEG, width ≤1280 px, Pillow quality=80. Raw frames / MP4 / WAV / model cache는 repo 밖에만 있습니다.
- ASR result와 subtitles의 차이는 [transcript.md](transcript.md)에 별도로 기록했습니다.
