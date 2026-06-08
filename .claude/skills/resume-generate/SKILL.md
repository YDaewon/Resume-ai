# resume-generate 스킬

## 트리거
- "자기소개서 작성해줘"
- "자소서 써줘"
- "자기소개서 도와줘"
- /resume-generate

---

## 사전 준비: run_id 생성

1. `Glob(pattern="_workspace/*/01_user_data.json")` 실행
2. 반환된 경로에서 오늘 날짜와 일치하는 폴더 중 가장 큰 NNN 파악
3. run_id 확정: `YYYY-MM-DD-NNN` (예: `2026-06-08-001`)
4. 이후 모든 산출물은 `_workspace/{run_id}/` 하위에 저장
5. **경험 입력 확인**: 경험은 모든 run이 공유하는 `_workspace/experience/*.md`에서 읽는다.
   비어 있으면 사용자에게 경험 파일 작성을 요청한다.

---

## 파이프라인

`기업 분석 → 주제 선별 → 작성 → 윤문 → 검토`

### Step 1 — resume-collector 호출

[resume-collector] 에이전트 실행
- 멀티턴 인터뷰로 **기업/직무 정보 + 문항**을 수집 (경험은 experience/ 폴더 입력으로 대체)
- 완료 조건: `_workspace/{run_id}/01_user_data.json` 저장 확인
  (`Glob`으로 파일 존재 확인 후 `Read`로 내용 검증)
- JSON에 `job_info`, `questions`가 있어야 다음 단계 진입

---

### Step 2 — resume-company-analyst 호출 (기업 분석)

[resume-company-analyst] 에이전트 실행
- 입력: `01_user_data.json`의 `job_info`
- 완료 확인: `_workspace/{run_id}/company_analysis.md` 저장

---

### Step 3 — resume-topic-selector 호출 (주제 선별)

[resume-topic-selector] 에이전트 실행
- 입력: `_workspace/experience/*.md` + `01_user_data.json`(문항) + `company_analysis.md`
- 출력: `_workspace/{run_id}/topic_map.json` — 문항별 배정 소재 (중복 없음)
- 경험 수 < 문항 수면 부족분을 사용자에게 알리고 보충 요청

---

### Step 4 — resume-writer 반복 호출 (작성)

`topic_map.json`의 `assignments` 순회:
- 각 문항마다 [resume-writer] 에이전트 호출 (section_number 전달)
- 각 writer는 배정된 경험 소재만 사용 (중복은 Step 3에서 차단됨)
- 저장 확인: `_workspace/{run_id}/02_section_{NN}.md`

모든 문항 완료 후 통합:
- `Read`로 `02_section_01.md` ~ `02_section_NN.md` 순서대로 읽기
- 하나로 합쳐 `Write`로 `_workspace/{run_id}/03_combined.md` 저장

---

### Step 5 — resume-polisher 호출 (윤문)

[resume-polisher] 에이전트 실행
- 입력: `03_combined.md` + `job_info` (회사명, 직무, 자격요건)
- 완료 확인: `_workspace/{run_id}/04_polished.md` 저장

---

### Step 6 — resume-reviewer 호출 (검토)

[resume-reviewer] 에이전트 실행
- 입력: `04_polished.md` + `01_user_data.json`
- 완료 확인: `_workspace/{run_id}/05_review.json` + `final.md` 저장

---

### Step 7 — 품질 판정

`Read`로 `05_review.json` 읽어 `overall_grade` 확인:

```
A / B  → final.md 경로 사용자에게 반환 (완료)
C      → [resume-polisher] 재호출 (revise_target 전달), 최대 2회 총
         → 재호출 후 [resume-reviewer] 다시 실행
D      → 사용자에게 05_review.json 의견 전달 + hold 선언
```

---

## 완료 메시지

```
자기소개서 작성이 완료되었습니다.
품질 등급: {overall_grade}
최종본: _workspace/{run_id}/final.md
```

---

## 파일 접근 규칙

| 작업 | 방법 |
|---|---|
| 파일 존재 확인 | `Glob` 도구 |
| 파일 읽기 | `Read` 도구 |
| 파일 저장 | `Write` 도구 |
| Bash ls / cat | 금지 |
