# resumeai — 자기소개서 작성 AI 하네스

지원자가 경험을 파일로 입력하면, **기업 분석 → 주제 선별 → 작성 → 윤문 → 검토** 파이프라인으로 자기소개서를 완성하는 Claude Code 하네스입니다. 핵심은 *사실 불변*(경험·수치·회사명 원문 보존)과 *소재 중복 없는 문항 배정*입니다.

---

## 1. 프로젝트 구성

```
resumeai/
├── README.md                          # 본 파일 — 사용 가이드
├── CLAUDE.md                          # 프로젝트 철칙·규칙 (Claude가 항상 읽음)
├── .claude/
│   ├── agents/                        # 6인 에이전트 정의
│   │   ├── resume-collector.md        # 기업/직무 + 문항 수집
│   │   ├── resume-company-analyst.md  # 기업 분석 (웹 조사)
│   │   ├── resume-topic-selector.md   # 문항별 소재 배정 (중복 방지)
│   │   ├── resume-writer.md           # 초안 작성 (3단 구성)
│   │   ├── resume-polisher.md         # 윤문
│   │   └── resume-reviewer.md         # 7항 검토 + 등급 판정
│   └── skills/
│       └── resume-generate/
│           ├── SKILL.md               # 오케스트레이터 (파이프라인 흐름)
│           └── references/
│               ├── quality-criteria.md    # 품질 기준 SSOT
│               ├── writing-playbook.md    # 문항 유형별 레시피
│               └── job-fit-matrix.md      # 직무별 어필 포인트
└── _workspace/
    ├── experience/                    # ★ 사용자 입력: 경험 소스 (*.md) — 공용
    └── {YYYY-MM-DD-NNN}/              # run별 산출물
        ├── 01_user_data.json          # collector  (기업/직무 + 문항)
        ├── company_analysis.md        # company-analyst
        ├── topic_map.json             # topic-selector (문항↔소재 배정)
        ├── 02_section_NN.md           # writer (문항별)
        ├── 03_combined.md             # 통합본
        ├── 04_polished.md             # polisher
        ├── 05_review.json             # reviewer 검토 결과
        └── final.md                   # 최종 산출물
```

---

## 2. 전체 사이클

```
[사용자] _workspace/experience/*.md 작성
        ↓
collector       → 01_user_data.json   (기업/직무 + 문항)
        ↓
company-analyst → company_analysis.md (직무 요구 역량·어필 포인트)
        ↓
topic-selector  → topic_map.json      (문항별 소재 중복 없이 배정)
        ↓
writer ×문항 수 → 02_section_NN.md     (배정 소재로 3단 구성 작성)
        → 통합 → 03_combined.md
        ↓
polisher        → 04_polished.md      (문체·논리 윤문, 사실 불변)
        ↓
reviewer        → 05_review.json + final.md  (7항 검토 + 등급)
        ↓
판정:  A/B → 완료   ·   C → 재윤문(최대 2회)   ·   D → 보류(사람 검토)
```

**단계별 입출력**

| 단계 | 에이전트 | 입력 | 출력 |
|---|---|---|---|
| 1 | resume-collector | 대화 | `01_user_data.json` |
| 2 | resume-company-analyst | `01_user_data.json` | `company_analysis.md` |
| 3 | resume-topic-selector | `experience/*.md` + 문항 + 기업분석 | `topic_map.json` |
| 4 | resume-writer (반복) | 문항 + 배정 소재 + 경험 원문 | `02_section_NN.md` → `03_combined.md` |
| 5 | resume-polisher | `03_combined.md` + 직무정보 | `04_polished.md` |
| 6 | resume-reviewer | `04_polished.md` + 경험 원본 | `05_review.json` + `final.md` |

**품질 등급**

- **A** — 7항 통과, 차별화 명확 → 수락
- **B** — 1~2항 경미한 미흡 → 수락(검토 권고)
- **C** — 3항 이상 미흡 또는 글자수 위반 → polisher 재호출(최대 2회)
- **D** — 구조적 문제(사실 오류·직무 불일치) → 보류 + 사람 검토

---

## 3. 사용자가 직접 건드려야 할 것

1. **경험 입력 (필수·핵심)**
   - `_workspace/experience/` 폴더에 경험을 **md 파일**로 작성
   - 경험 1건 = 파일 1개(자유 서술) 권장
   - 한 번 써두면 공용으로 모든 자소서 작성에 재사용됨
   - 여기에 적힌 사실만 사용됨 — **없는 내용은 창작되지 않음**

2. **인터뷰 응답**
   - 실행 시 collector가 묻는 **회사·직무·문항·글자수**에 답하기
   - (경험은 묻지 않음 — 이미 파일로 입력했으므로)

3. **결과 확인**
   - `_workspace/{run_id}/final.md` 가 최종본
   - 등급이 B/D면 `05_review.json`의 검토 의견 확인

> 직접 손대지 않아도 되는 것: 01_user_data.json, topic_map.json, 02~05 산출물 등은 파이프라인이 자동 생성.

---

## 4. 사용되는 스킬 / 에이전트

### 스킬
- **`resume-generate`** — 파이프라인 오케스트레이터.
  트리거: `"자기소개서 작성해줘"`, `"자소서 써줘"`, `/resume-generate`
  → run_id 생성부터 6개 에이전트 호출·통합·품질 판정까지 전체 흐름을 지휘.

### 에이전트 (서브에이전트 6인)
| 에이전트 | 역할 |
|---|---|
| resume-collector | 기업/직무·문항 수집 (경험은 파일 입력) |
| resume-company-analyst | 직무 요구 역량·어필 포인트 분석 |
| resume-topic-selector | 경험 풀에서 문항별 소재를 중복 없이 배정 |
| resume-writer | 배정 소재로 STAR 3단 구성 초안 작성 |
| resume-polisher | 문체·논리 윤문 (사실 불변) |
| resume-reviewer | 7항 검토 + 등급 판정, 최종본 분리 출력 |

### 참고 문서 (references)
- `quality-criteria.md` — 품질 기준 SSOT
- `writing-playbook.md` — 문항 유형별 작성 레시피, 8항목↔경험 매칭 참고
- `job-fit-matrix.md` — 직무별 어필 포인트

---

## 5. 사용 방법

```
# Claude Code 실행 후
자기소개서 작성해줘
```

사전에 `_workspace/experience/`에 경험 md 파일을 채워두는 것을 잊지 마세요.

---

## 철칙 (모든 단계 공통)

1. **사실 불변** — 경험·수치·날짜·회사명 100% 원문 보존, 창작 금지
2. **글자수 준수** — 문항 글자수 제한을 작성·윤문·검토 전 단계에서 유지
3. **근거 기반** — STAR 근거는 경험 파일에서만
4. **장르 유지** — 공식 문서 톤(자기소개서) 유지, 에세이·구어체 금지
