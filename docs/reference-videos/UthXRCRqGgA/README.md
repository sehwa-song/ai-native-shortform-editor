# 채널 4개 편집자의 정리 방법 (feat. 용량 1/10로 만드는 기능)


[YouTube source](https://www.youtube.com/watch?v=UthXRCRqGgA) · [Timestamp 요약 / source 비교](transcript.md) · [Machine-readable labels](labels.json) · [Cross-video synthesis](../synthesis.md)

Final Cut Pro에서 Library / Event / Project를 구분하고 topic별 Library와 delivery / archive folder를 관리하는 tutorial입니다. Generated media 삭제 dialog를 직접 보여 주지만 disk usage 전후 비교는 없습니다. 파일 관리와 재편집 가능성을 제품 설계에 연결할 근거가 되며, AI 편집이나 reference URL 분석을 시연하는 영상은 아닙니다.

## Metadata

| Field | 확인 결과 |
| --- | --- |
| Channel | 가치 크는 전인턴  |
| Upload date | 2025-01-16 |
| Duration | YouTube 11:09 / ffprobe 668.514s |
| Views | 5,176 — 2026-12-11 수집 snapshot |
| Source format | 1920×1080, 30/1 fps; format 137+251-1 |
| Language | Korean 중심 |
| Subtitles | manual 없음 / ko-orig auto 사용 |
| License | metadata license=null; 재배포 허락 확인되지 않음 |
| Description 요약 | Final Cut의 source / storage 관리 팁, Library·Event·Project 개념과 4개 channel 편집 경험을 안내합니다. 촬영 장비 affiliate links와 business contact가 있으며 download / secondary use 제한을 명시합니다. 개인 contact와 affiliate URL은 이 문서에 재게시하지 않습니다. |
| Raw evidence | repo 밖 `C:/Users/pxh7y/orca/workspaces/ai-native-shortform-editor-media/UthXRCRqGgA/` |

Description 전문, raw metadata, media, subtitles, ASR는 위 external folder에 보관했습니다. 본 문서의 title은 원문이고 나머지 설명은 분석자의 요약입니다. Views, offer, pricing 관련 언급은 수집 / 영상 시점 정보입니다.

Chapters: source metadata에 없음. 아래 sections는 분석자가 나눴습니다.

## 전체 Section labeling

시간은 실제 MP4의 시작 기준, end-exclusive입니다. Section 경계는 semantic boundary이며 모든 cut을 열거한 shot list가 아닙니다. 마지막 end까지 빈 구간 없이 포함합니다.

| ID / Start–end | Type | On-screen / Subject | Editing technique | Key claim / 해석 |
| --- | --- | --- | --- | --- |
| S01 00:00.000–00:36.400 | hook | bookshelf B-roll와 presenter의 storage 문제 preview / B-roll + person | rapid cuts, purple preview badge, green lower captions | source 검색과 storage 문제를 먼저 예고 |
| S02 00:36.400–01:56.600 | intro | presenter, topic badge / person | jump cuts, punch-in, lower captions | 여러 channel의 편집 경험으로 workflow 설명 |
| S03 01:56.600–02:23.600 | tutorial step | Library / Event / Project concept graphic / graphic | blurred background + icons + text | container와 source group, output project의 구분 |
| S04 02:23.600–03:50.167 | comparison | presenter와 bookshelf / topic graphic / person + B-roll | illustration inserts, punch-in | topic별 Library 분리 방식을 선호 |
| S05 03:50.167–04:35.600 | problem | source folder / bookshelf 비유와 presenter / person + B-roll | repeated metaphor, lower captions | 많은 imported source와 generated data가 storage 부담을 만듦 |
| S06 04:35.600–04:54.333 | demo | Final Cut File menu와 Delete Generated Library Files dialog / UI | screen capture enlarged, pointer, checkbox options | render / optimized / proxy 등의 generated media 삭제 UI |
| S07 04:54.333–05:31.120 | tutorial step | presenter 및 deletion options 재표시 / person + UI | UI insert, lower captions | 필요한 generated data는 다시 만들 수 있다는 설명 |
| S08 05:31.120–06:21.967 | demo | Final Cut Library sidebar와 여러 Projects example / UI + person | picture-in-picture, arrows / annotations | 일반적으로 topic별 Library, 필요하면 여러 Projects 허용 |
| S09 06:21.967–06:57.520 | tutorial step | presenter, folder packaging 설명 / person | talking head, chapter badge | Library와 original / one-off assets를 묶어 archive |
| S10 06:57.520–08:00.267 | tutorial step | presenter와 retention text / person + overlay | punch-in and large numeric callout | 자기 content와 branded content의 보관 기간을 다르게 운영 |
| S11 08:00.267–08:29.000 | tutorial step | client archive 설명 / person | continuous talking head, lower captions | client source는 더 오래 보관한다는 개인 방침 |
| S12 08:29.000–08:58.933 | comparison | HDD / SSD two-column graphic / graphic | blur background, icons, comparison table | 작업용 / archive용 storage 역할 구분 |
| S13 08:58.933–09:32.360 | tutorial step | vlog source 보관 설명 / person | jump cuts, lower captions | 재사용 가능 source의 retention은 별도로 판단 |
| S14 09:32.360–10:31.600 | CTA | presenter의 마무리 및 comment 요청 / person | talking head, wave, lower captions | 개인 workflow 공유 요청; 보편적 정답으로 주장하지 않음 |
| S15 10:31.600–11:08.514 | outro | dimmed café / vlog footage / B-roll | longer shots, music ending | endcard background; 추가 editing feature 시연 없음 |

## Feature inventory와 Evidence captures

`shown`: 영상 안에서 UI / output 확인. `claimed`: 설명 또는 copy로만 소개. `explained`: concept / 개인 workflow. `shown`도 이 분석에서 product를 직접 실행했다는 뜻은 아닙니다. 같은 capture를 여러 feature의 context로 재사용하며, 실행 장면이 없는 항목은 그 한계를 명시합니다.

| ID / Feature | 하는 일 / UI | Timestamp | Evidence / 한계 | Capture |
| --- | --- | --- | --- | --- |
| F01 Library / Event / Project hierarchy | Library, source grouping, output composition을 구분<br>UI: purple icons와 3개 concept labels | [02:06](https://www.youtube.com/watch?v=UthXRCRqGgA&t=126s), [02:21](https://www.youtube.com/watch?v=UthXRCRqGgA&t=141s) | **explained**<br>concept graphic이며 실제 object 생성 과정을 전부 보여 주지는 않음 | ![Library / Event / Project hierarchy](captures/0141000-hierarchy.jpg) |
| F02 Topic별 Library organization | topic마다 Library를 나눠 source와 storage 관리<br>UI: Final Cut sidebar example | [02:27](https://www.youtube.com/watch?v=UthXRCRqGgA&t=147s), [05:42](https://www.youtube.com/watch?v=UthXRCRqGgA&t=342s), [05:45](https://www.youtube.com/watch?v=UthXRCRqGgA&t=345s) | **shown**<br>단일 Library 방식보다 항상 빠르다는 benchmark는 없음 | ![Topic별 Library organization](captures/0345000-library-example.jpg) |
| F03 Multiple Projects in one Library | 같은 topic이면 여러 output project를 함께 유지<br>UI: expanded sidebar와 project list | [06:08](https://www.youtube.com/watch?v=UthXRCRqGgA&t=368s), [06:15](https://www.youtube.com/watch?v=UthXRCRqGgA&t=375s) | **shown**<br>예외 구조를 보여 주며 strict 1:1 제약을 주장하지 않음 | ![Multiple Projects in one Library](captures/0375000-multi-project.jpg) |
| F04 Folder import / shared sound assets | SFX folder를 통째로 가져오는 개인 workflow<br>UI: presenter 설명; 완전한 import dialog 없음 | [03:59](https://www.youtube.com/watch?v=UthXRCRqGgA&t=239s), [04:05](https://www.youtube.com/watch?v=UthXRCRqGgA&t=245s) | **claimed**<br>drag/drop 성공 전체 과정 미시연 | ![Folder import / shared sound assets](captures/0243000-source-folder.jpg) |
| F05 Autosave / edit history | cut과 effect 변경이 저장된다는 설명<br>UI: presenter 설명 | [00:20](https://www.youtube.com/watch?v=UthXRCRqGgA&t=20s), [01:30](https://www.youtube.com/watch?v=UthXRCRqGgA&t=90s), [04:18](https://www.youtube.com/watch?v=UthXRCRqGgA&t=258s) | **claimed**<br>history가 곧 generated render storage라는 설명은 기술적으로 검증하지 않음 | ![Autosave / edit history](captures/0054000-intro.jpg) |
| F06 Cut editing / SFX add-remove | cut과 sound effect 삽입·제거를 storage 설명의 예로 언급<br>UI: talking-head; 별도 편집 조작 없음 | [00:22](https://www.youtube.com/watch?v=UthXRCRqGgA&t=22s), [04:22](https://www.youtube.com/watch?v=UthXRCRqGgA&t=262s) | **claimed**<br>이 영상에서 해당 commands 실행을 보여 주지 않음 | ![Cut editing / SFX add-remove](captures/0054000-intro.jpg) |
| F07 Delete Generated Library Files | 선택한 Library의 generated media 정리 dialog 진입<br>UI: File menu → dialog | [04:40](https://www.youtube.com/watch?v=UthXRCRqGgA&t=280s), [04:45](https://www.youtube.com/watch?v=UthXRCRqGgA&t=285s) | **shown**<br>삭제 후 storage 수치 비교와 완료 상태는 미검증 | ![Delete Generated Library Files](captures/0280600-file-menu.jpg) |
| F08 Delete Render Files — Unused Only / All | render files 삭제 범위 선택<br>UI: checkbox 아래 radio buttons | [04:45](https://www.youtube.com/watch?v=UthXRCRqGgA&t=285s) | **shown**<br>Unused Only는 render files의 범위이며 unused originals 삭제를 뜻하지 않음 | ![Delete Render Files — Unused Only / All](captures/0285000-generated-media.jpg) |
| F09 Delete Optimized Media | optimized media 삭제 선택<br>UI: dialog checkbox | [04:45](https://www.youtube.com/watch?v=UthXRCRqGgA&t=285s), [05:05](https://www.youtube.com/watch?v=UthXRCRqGgA&t=305s) | **shown**<br>재생성 시간 / original relink 조건은 미측정 | ![Delete Optimized Media](captures/0285000-generated-media.jpg) |
| F10 Delete Proxy Media | proxy media 삭제 선택<br>UI: dialog checkbox | [04:45](https://www.youtube.com/watch?v=UthXRCRqGgA&t=285s), [05:05](https://www.youtube.com/watch?v=UthXRCRqGgA&t=305s) | **shown**<br>original media 가용성을 별도로 확인해야 함 | ![Delete Proxy Media](captures/0285000-generated-media.jpg) |
| F11 Delete Unused Magnetic Mask Files | unused mask generated files 삭제 선택<br>UI: dialog 마지막 checkbox | [04:45](https://www.youtube.com/watch?v=UthXRCRqGgA&t=285s), [05:05](https://www.youtube.com/watch?v=UthXRCRqGgA&t=305s) | **shown**<br>화면에는 보이지만 narration은 개별 option을 설명하지 않음 | ![Delete Unused Magnetic Mask Files](captures/0305500-cleanup-options.jpg) |
| F12 Generated data regeneration | 삭제한 generated data를 필요시 다시 생성한다고 설명<br>UI: presenter 설명 | [05:18](https://www.youtube.com/watch?v=UthXRCRqGgA&t=318s), [05:25](https://www.youtube.com/watch?v=UthXRCRqGgA&t=325s) | **claimed**<br>모든 source 보존이나 무손실 archive를 검증한 것은 아님 | ![Generated data regeneration](captures/0305500-cleanup-options.jpg) |
| F13 Delivery / archive folder | Library, original footage, one-off assets를 topic folder에 보관<br>UI: Finder folder / assets layout와 presenter 설명 | [06:32](https://www.youtube.com/watch?v=UthXRCRqGgA&t=392s), [06:38](https://www.youtube.com/watch?v=UthXRCRqGgA&t=398s), [06:53](https://www.youtube.com/watch?v=UthXRCRqGgA&t=413s) | **shown**<br>folder layout은 보이나 전체 packaging / copying / relink 시연은 없음 | ![Delivery / archive folder](captures/0398000-archive-folder.jpg) |
| F14 Shared BGM / SFX reuse | 이미 보관 중인 shared audio는 매번 복사하지 않는 방식<br>UI: presenter 설명 | [06:43](https://www.youtube.com/watch?v=UthXRCRqGgA&t=403s), [06:47](https://www.youtube.com/watch?v=UthXRCRqGgA&t=407s) | **claimed**<br>portable archive의 external dependency 누락 가능성은 별도 검토 필요 | ![Shared BGM / SFX reuse](captures/0398000-archive-folder.jpg) |
| F15 Retention policy | own upload, branded work, client work별 보관 기간 구분<br>UI: numeric text callout | [07:07](https://www.youtube.com/watch?v=UthXRCRqGgA&t=427s), [07:55](https://www.youtube.com/watch?v=UthXRCRqGgA&t=475s), [08:12](https://www.youtube.com/watch?v=UthXRCRqGgA&t=492s) | **explained**<br>개인 방침이며 제품의 기본 deletion policy로 옮기지 않음 | ![Retention policy](captures/0475000-retention.jpg) |
| F16 HDD / SSD storage split | 장기 archive와 working storage 용도 구분<br>UI: two-column infographic | [08:29](https://www.youtube.com/watch?v=UthXRCRqGgA&t=509s), [08:45](https://www.youtube.com/watch?v=UthXRCRqGgA&t=525s), [08:55](https://www.youtube.com/watch?v=UthXRCRqGgA&t=535s) | **explained**<br>가격 / 성능의 현재 product 비교는 수행하지 않음 | ![HDD / SSD storage split](captures/0525000-hdd-ssd.jpg) |
| F17 Vlog source reuse | 재사용 가능한 original footage의 장기 보관을 고려<br>UI: presenter 설명 | [09:01](https://www.youtube.com/watch?v=UthXRCRqGgA&t=541s), [09:17](https://www.youtube.com/watch?v=UthXRCRqGgA&t=557s) | **claimed**<br>automated reuse search 기능을 시연한 것은 아님 | ![Vlog source reuse](captures/0398000-archive-folder.jpg) |

### Capture provenance

Feature timestamp는 narration / demonstration의 reference이고, 아래 capture timestamp가 실제 JPEG seek 시점입니다. Scene detector로 전환 후보를 찾은 다음 반복 / 흐린 frame을 피하도록 targeted seek를 사용했습니다.

| Capture | MP4 timestamp |
| --- | --- |
| [hook](captures/0002000-hook.jpg) | 00:02.000 |
| [intro](captures/0054000-intro.jpg) | 00:54.000 |
| [hierarchy](captures/0141000-hierarchy.jpg) | 02:21.000 |
| [per-topic](captures/0154000-per-topic.jpg) | 02:34.000 |
| [library-analogy](captures/0195000-library-analogy.jpg) | 03:15.000 |
| [source-folder](captures/0243000-source-folder.jpg) | 04:03.000 |
| [file-menu](captures/0280600-file-menu.jpg) | 04:40.600 |
| [generated-media](captures/0285000-generated-media.jpg) | 04:45.000 |
| [cleanup-options](captures/0305500-cleanup-options.jpg) | 05:05.500 |
| [library-example](captures/0345000-library-example.jpg) | 05:45.000 |
| [multi-project](captures/0375000-multi-project.jpg) | 06:15.000 |
| [archive-folder](captures/0398000-archive-folder.jpg) | 06:38.000 |
| [retention](captures/0475000-retention.jpg) | 07:55.000 |
| [hdd-ssd](captures/0525000-hdd-ssd.jpg) | 08:45.000 |
| [endcard](captures/0650000-endcard.jpg) | 10:50.000 |

## 영상 자체의 Editing style

- Scene-change proxy: **72 events / 668.514s = 6.46 events/min**. `ffmpeg select=gt(scene,0.3)` 기준입니다. 실제 camera cut rate는 별도 manual shot count를 하지 않았으므로 **[추정] cut-rate proxy**로만 사용합니다.
- 첫 3초는 bookshelf B-roll와 question narration으로 source 탐색의 복잡성을 비유합니다. 처음 36.4초는 본문 일부를 앞당긴 preview이고, 인사는 그 뒤에 나옵니다.
- 16:9 talking head가 중심입니다. Purple chapter badge, green translucent lower-caption bar, white Korean text를 반복합니다. 강조할 때 punch-in과 별도 큰 text, icon / comparison graphic을 넣습니다.
- Bookshelf B-roll는 Library metaphor를 구체화합니다. UI demo는 약 04:35부터 dialog를 크게 확대하고 cursor로 options를 안내합니다. 실제 source editing 과정을 실시간으로 보여 주는 tutorial과는 구조가 다릅니다.
- Detector의 72 events / 6.46 per minute는 hard cut, punch-in, 큰 graphic replacement를 섞은 proxy입니다. 앞부분 preview와 설명 graphic 구간에 전환이 몰리고 뒤 retention 설명에는 talking head hold가 길어집니다.
- 마지막 약 36.9초는 dimmed vlog / café footage와 music입니다. Main tutorial의 pacing과 ending의 pacing을 분리해 비교해야 합니다. Speed change 수치는 측정하지 않았습니다.

## Source와 불확실성

- 제목의 1/10 storage 감소는 claim입니다. Before/after disk usage를 이 영상에서 확인할 수 없습니다.
- Generated media 삭제가 imported original source를 모두 정리한다는 뜻은 아닙니다. 영상의 설명과 화면의 Unused Only 범위를 구분했습니다.
- 원본 description은 download / secondary use 제한을 명시합니다. 본 문서는 비평·분석과 제한된 저해상도 evidence captures로 구성하며 full transcript / raw media를 repo에 재게시하지 않습니다.
- Acquisition: yt-dlp 2026.12.06 직접 download 성공. 첫 metadata 추출은 2026.08.19였고 이후 update했습니다. JS challenge warning이 있었지만 media / subtitles download는 성공했습니다. player-client / cookie / browser fallback은 필요하지 않았습니다.
- Captures: 15 JPEG, width ≤1280 px, Pillow quality=80. Raw frames / MP4 / WAV / model cache는 repo 밖에만 있습니다.
- ASR result와 subtitles의 차이는 [transcript.md](transcript.md)에 별도로 기록했습니다.
