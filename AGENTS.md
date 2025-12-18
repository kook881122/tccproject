📄 Shipping DB Q&A – Project Design Summary (for Codex)
1. 프로젝트 목적 (Purpose)
Google Spreadsheet를 출고 DB로 사용
사용자가 자연어 질문을 입력하면
출고 데이터 조회 / 집계 결과를 반환하는 웹 페이지 제공
체감 UX는 시중 LLM(ChatGPT)처럼 단순하고 빠르게
❗중요:
이 프로젝트는 정확한 DB 조회가 목적이며, LLM은 보조 수단이다.
2. 핵심 설계 원칙 (Very Important)
🔴 LLM 역할 최소화
LLM은 자연어 → 의도 요약(문장 1줄) 만 수행
❌ JSON 생성 금지
❌ 컬럼/연산자 판단 금지
❌ 규칙 기억 금지
🟢 모든 결정은 코드가 한다
담당자, 국가, 월, 상태, 집계 방식
전부 Rule-based parser로 처리
LLM 실패해도 시스템은 동작해야 함
