# resumeai — 자기소개서 작성 AI 하네스

## 프로젝트 개요

지원자가 경험을 파일로 입력하면, 기업 분석 → 주제 선별 → 작성 → 윤문 → 검토의 파이프라인으로 자기소개서를 완성하는 Claude Code 하네스. 주제 선별 단계가 문항별 소재를 중복 없이 배정한다.

## 철칙

1. **사실 불변 (Fidelity First)** — 지원자가 말한 경험·수치·날짜·회사명은 100% 원문 보존. 임의 추가·수정 금지.
2. **글자수 준수** — 각 문항의 글자수 제한을 모든 단계(작성·윤문·검토)에서 유지.
3. **근거 기반 작성** — STAR 기법 적용 시 지원자의 실제 경험에서만 근거를 찾음. 없는 내용 창작 금지.
4. **장르 유지** — 공식 문서 톤(자기소개서)을 에세이·블로그·구어체로 바꾸지 않음.

## 디렉토리 구조

```
resumeai/
├── CLAUDE.md                          # 본 파일 — 프로젝트 가이드
├── .claude/
│   ├── agents/                        # 6인 에이전트 정의
│   │   ├── resume-collector.md        # 인터뷰어 (기업/직무 + 문항 수집)
│   │   ├── resume-company-analyst.md  # 기업 분석가
│   │   ├── resume-topic-selector.md   # 주제 선별가 (소재 중복 방지)
│   │   ├── resume-writer.md           # 초안 작성가
│   │   ├── resume-polisher.md         # 윤문가
│   │   └── resume-reviewer.md         # 검토관
│   └── skills/
│       └── resume-generate/
│           ├── SKILL.md               # 오케스트레이터 (파이프라인 흐름)
│           └── references/
│               ├── quality-criteria.md    # 품질 기준 SSOT
│               ├── writing-playbook.md    # 문항 유형별 작성 레시피
│               └── job-fit-matrix.md      # 직무별 어필 포인트
├── _workspace/                        # 런타임 산출물
│   ├── experience/                    # ★ 공용 입력: 경험 소스 (*.md) — 모든 run이 공유
│   └── {YYYY-MM-DD-NNN}/              # run별 격리 산출물
│       ├── 01_user_data.json          # collector 출력 (기업/직무 + 문항)
│       ├── company_analysis.md        # company-analyst 출력
│       ├── topic_map.json             # topic-selector 출력 (문항↔소재 배정)
│       ├── 02_section_01.md           # writer 출력 (문항별)
│       ├── 02_section_02.md
│       ├── 03_combined.md             # 전체 통합본
│       ├── 04_polished.md             # polisher 출력
│       ├── 05_review.json             # reviewer 검토 결과
│       └── final.md                   # 최종 산출물
```

## 파이프라인

```
사용자: experience/ 폴더에 경험 파일 입력
    ↓
[resume-collector] — 기업/직무 + 문항 수집 → 01_user_data.json
    ↓
[resume-company-analyst] — 기업/직무 분석 → company_analysis.md
    ↓
[resume-topic-selector] — 문항별 소재 중복 없이 배정 → topic_map.json
    ↓
[resume-writer] × 문항 수 — 배정 소재로 작성 → 02_section_N.md
→ 통합 → 03_combined.md
    ↓
[resume-polisher] — 문체·논리 윤문 → 04_polished.md
    ↓
[resume-reviewer] — 7항 검토 → 05_review.json + final.md
    ↓
오케스트레이터 판정
    ├─ A/B → final.md 반환 (완료)
    ├─ C   → polisher 재호출 (최대 2회)
    └─ D   → hold + 사람 검토 권고
```

## 6인 에이전트 팀

1. **resume-collector** — 인터뷰어. 기업/직무·문항을 멀티턴 대화로 수집 (경험은 experience/ 폴더 입력).
2. **resume-company-analyst** — 기업 분석가. 직무 요구 역량·어필 포인트 정리.
3. **resume-topic-selector** — 주제 선별가. 경험 풀에서 문항별 소재를 중복 없이 배정.
4. **resume-writer** — 초안 작성가. 배정 소재로 STAR 3단 구성 작성, 문항별 독립 호출, 글자수 엄수.
5. **resume-polisher** — 윤문가. 문체 통일·논리 흐름·어휘 향상. 원문 사실 불변.
6. **resume-reviewer** — 검토관. 7항 체크리스트. 검토 의견 + 최종본 분리 출력.

## 품질 등급

- **A**: 7항 모두 통과, 글자수 준수, 차별화 포인트 명확
- **B**: 1~2항 경미한 미흡 — 수락 (사용자 검토 권고)
- **C**: 3항 이상 미흡 또는 글자수 위반 — polisher 재호출
- **D**: 구조적 문제 (사실 오류, 직무 불일치) — 사람 검토

## 파일 시스템 접근 규칙

에이전트가 파일에 접근할 때는 전용 도구를 우선 사용한다.
Bash `ls`·`cat`은 OS·경로 형식에 따라 동작이 달라 예측 불가한 오류를 일으킨다.

| 작업 | 올바른 방법 | 피할 방법 |
|---|---|---|
| 파일 존재 확인 | `Glob` 도구 | `Bash ls` |
| 디렉토리 목록 | `Glob` 패턴 매칭 | `Bash ls` |
| 파일 읽기 | `Read` 도구 | `Bash cat / head` |
| 파일 쓰기·편집 | `Write` / `Edit` 도구 | `Bash` 리다이렉션 |

## run_id 생성 규칙

`Glob(pattern="_workspace/*/01_user_data.json")`으로 기존 폴더 확인 후
오늘 날짜 + 시퀀스 조합. 형식: `YYYY-MM-DD-NNN` (예: `2026-06-08-001`)

## 사용 방법

```
# Claude Code 실행 후
자기소개서 작성해줘
```

## 주요 금기

- 지원자가 말하지 않은 경험·수치 창작 금지.
- 글자수 제한 임의 초과 금지.
- 회사명·직무명·날짜 임의 수정 금지.
- 초안 없이 윤문 단계 진행 금지.
