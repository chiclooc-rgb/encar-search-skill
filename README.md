# encar-search skill

엔카 중고차 매물을 자연어 조건으로 검색하고, 성능점검·보험이력·옵션·가격표를 함께 검토해 추천 후보를 정리하는 에이전트용 스킬입니다.

## 포함 파일

- `SKILL.md`: Claude/Codex 계열 에이전트용 스킬 지침
- `skill.yaml`: Gemini 계열 에이전트용 스킬 요약

## 사용 전 준비

이 스킬은 별도의 실행 프로젝트가 필요합니다. `SKILL.md`의 기준 프로젝트 경로를 본인 환경에 맞게 수정하거나, 같은 구조의 엔카 검색기 프로젝트를 준비한 뒤 사용합니다.

핵심 스크립트 예시는 다음과 같습니다.

- `encar_search.py`
- `encar_diagnosis.py`
- `encar_wizard.py`
- `encar_models.py`

## 주의

- 엔카 공식 공개 API가 아니라 웹 프론트엔드가 호출하는 API를 이용하는 방식입니다.
- 엔드포인트 구조는 언제든 바뀔 수 있습니다.
- 호출량은 과하지 않게 유지합니다.
- 결과는 구매 판단 보조용이며, 최종 차량 구매 전에는 보험이력·성능점검부·현장 상태를 직접 확인해야 합니다.

## 설치 예시

Codex 기준:

```powershell
git clone https://github.com/chiclooc-rgb/encar-search-skill.git
New-Item -ItemType Junction -Path "$env:USERPROFILE\\.codex\\skills\\encar-search" -Target ".\\encar-search-skill"
```

기존 `agent-shared-skills` 방식으로 관리한다면 이 레포의 파일을 `agent-shared-skills/encar-search/`에 반영한 뒤 각 에이전트 스킬 폴더에 symlink 또는 junction으로 연결합니다.
