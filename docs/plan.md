# 구현 plan — ordered steps

Direction **A: natural-language rough-cut editor**를 먼저 완성한다. 각 step의 evidence가 통과한 뒤 다음으로 간다.
창업대회 평가는 문제·실현 가능성·성장·team·live demo를 포함한다. 기존 code 재사용은 허용된다.
행사 현장 RTX 3090 PC를 demo backend로 사용하고 pre-rendered cache/CPU fallback을 준비한다. Cloud는 선택 사항이다.

| Step / 상태 | Goal | Deliverable | Done when / evidence |
| --- | --- | --- | --- |
| **1 · 진행 중** | Source import부터 deterministic editing/export까지 core 구축 | Asset ID·seconds·revision contract, timeline/diff/dry-run/atomic apply/undo/redo, JSON persistence, Fastify API, minimal web shell, 9:16 draft/final MP4 | Invalid plan 무변경, split/trim·save/reload tests 통과. Generated source 2개로 실제 export 후 duration ±1 frame/clip, video+audio, dimensions 검증; NVENC/CPU 실제 경로 기록 |
| 2 · 대기 | 사용자 소유 source를 검토 가능한 speech 근거로 변환 | UUID-pinned ASR worker, word timing·hash/model/options cache, source→output caption remap, preview | 허가된 fixture 3개, 무음 source 포함. Korean 수기 CER·10 timing anchors와 offset 기록. Caption crop/줄바꿈/청취 확인; 실패 후 재개·cache invalidation 검증 |
| 3 · 대기 | 자연어 요청을 승인 가능한 edit plan으로 연결 | Whitelist planner, 요청→근거 구간→diff→승인→수정/undo→preview→MP4 loop | 두 번째 source 포함 3 fixtures E2E, 전체 decode·duration·A/V·caption 검수. Invalid/stale plan 거절. Core 실패 시 B/C와 VLM 실험 보류 |
| 4 · 대기 | 첫 사용자 문제와 개선 효과·성장 가설 검증 | Target/source 권리 inventory, equal-input manual/rule/agent 비교, 수정 시간·삭제 복구량·cost report | 정규화·sample·조건 공개, reviewer 목표 2명. 소수 sample을 통계적 우위로 주장하지 않음. Core 통과·수요 확인 후에만 B의 3–5 numeric parameter recipe 실험 |
| 5 · 대기 | 현장 3090 backend의 실패 recovery 완성 | Local queue·lease·timeout·idempotency, pre-rendered cache/CPU recovery, 선택적 cloud adapter | Worker 종료·network 단절·NVENC 실패를 실제 재현하고 완료 result·live/cache/fallback 표시 확인. Cloud는 실제 성공 전 준비 완료로 표시하지 않음 |
| 6 · 대기 | 설득력 있는 창업대회 demo와 발표 고정 | Problem/feasibility/growth/team 근거, demo script, operator runbook, baseline·한계·복구 artifact | 현장 또는 별도 PC/network에서 3회 rehearsal 성공 수·min/median/max 기록. 정확한 행사 일정·rubric·발표 시간을 채우고 live/cache 구분하여 시연 |

Step 1의 착수 상태를 위에 유지한다. 구현·검증 결과는 [Step 1 report](step1-verification.md)와 `_tasks/04_progress.md`에 별도 기록한다.
Owner·가용시간·첫 target·공개 source 권리는 team이 확정한다. 날짜별 일정은 사용하지 않는다.
