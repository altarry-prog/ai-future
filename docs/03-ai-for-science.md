# AI 과학자: AI가 연구를 스스로 수행하다

OpenAI가 제시한 AGI 5단계 중 4단계 '혁신가(Innovators)'에 가장 가까운 흐름입니다.

## 1. 2026년 Nature 게재 연구

| 시스템 | 개발 | 게재 | 내용 |
|---|---|---|---|
| **The AI Scientist** (v2) | Lu et al. (UBC 제프 클룬 연구실 등) | Nature, 2026.3 | 아이디어 → 코드 → 실험 → 그림 → 논문 → 자동 심사까지 연구 전 과정 자동화. 사람이 준 실험 틀 없이 연구 방향만으로 시작. AI가 쓴 논문이 사람 동료심사를 통과한 사례도 보고됨. 현재는 컴퓨터과학 분야만 가능 |
| **Co-Scientist** | Google (Gottweis et al.) | Nature, 2026.5.19 | Gemini 기반 다중 에이전트. 가설을 만들고 비판하며 토너먼트식으로 발전시킴 |
| 과학 발견 자동화 다중 에이전트 | Ghareeb et al. | Nature, 2026.5.19 | 가설 생성·실험 설계·데이터 분석을 여러 전문 에이전트가 나눠 맡음 |

- 한계: 아이디어가 덜 다듬어지거나 인용을 잘못 다는 경우가 있음
- Nature 사설 제목: "AI는 사람 없이 좋은 과학을 할 수 없다" — 두 팀 모두 과학자가 항상 과정에 참여하도록 설계했다고 강조

## 2. 기업 모델의 과학 성과

- Anthropic은 Fable 5.1 출시 때 모델이 만든 과학 결과 3건을 공개했습니다(GPU 최적화, 기존 사진으로 만든 고해상도 금성 지도 등).
- Google Gemini 3 Deep Think: 수학 논문의 미묘한 논리 오류를 찾아냄(럿거스대 사례), 듀크대 반도체 소재 연구에 활용
- OpenAI GPT-6 Rosalind Research (2026.10.30): 연구용 모델
- Google Cogentic (2026.12.18): Gemini 기반 다중 에이전트로 수학 증명 탐색. 전문가 확인 또는 Lean 4 검증을 거쳤다고 밝혔으나 논문은 동료 심사 전
- Anthropic Claude Conjectures (2026.12.17): AI가 찾은 생물학 가설 수백 건 공개, 검증에 최대 1억 달러 지원. 대부분 실험 확인 전
- OpenAI (2026.12.18): 사내 연구에서 에이전트의 설계 결정이 4~11월 16배로 증가. 연구자가 에이전트의 작업을 확신하지 못한 경우가 43%
- OpenAI (2026.12.19): 버치–스위너턴다이어 추측의 계수 부분을 증명했다는 896쪽 사전 논문 공개. **독립 전문가 검증 전인 주장**
- Anthropic (2026.12.21): 사내 AI 연구의 약 51%가 자동화 4단계에 도달(2월 1% 미만). 사람 평가로 검증하지 않은 예비 수치
- OpenAI (2026.12.22): 추론이 들어가는 모든 연구 작업에 승인된 안전성 입증 문서를 요구. 9~11월 모델 출력 중단이 적어도 41번
- Mistral Discovery (2026.12.22): 과학 연구 전담팀 출범, CERN과 물리 모델 학습 의향서
- Anthropic·데이비드 조던 (2026.12.23): Claude로 양자위상수학 주요 정리 385개를 Lean으로 형식화, 약 7,700만 줄. **수학자의 심사를 거치지 않은 상태**
- 익명 깃허브 계정 (2026.12.29): 랭글랜즈 상호성 등을 증명했다는 Lean 코드 1,816만 줄 공개. MIT 점검 8개 항목 중 5개 통과. **정의가 맞는지 수학자의 확인이 남았고, 논문과 작성자 정보가 없음**
- OpenAI 수학 에이전트 (2026.12.31 보도): '텐서 기하'라는 새 방법으로 리만 가설을 증명했다고 주장. **일부만 Lean으로 점검됐고 동료 심사 전**
- Moonshot AI (2026.12.30): 'Kimi 생명과학 플러그인' 초기판 공개. 전문 기능 약 20개와 PubMed·ChEMBL 등 데이터베이스 10여 곳 연결. 틀린 결론을 낼 수 있다고 회사가 안내
- OpenAI (2026.12.31): AI가 쓴 수학·물리 논문 55편 추가 공개. '우주 검열 가설' 반례 주장 포함. 27편만 Lean 목록에 있고 **동료 심사를 마친 기록은 확인되지 않음**

## 3. 개방형 움직임

- 하버드 지트닉 연구실 'Open AI Scientists' 학술 이니셔티브 (2026.3.21)
- 영국 ARIA: "AI 과학자가 정말 지식을 발견할 수 있나"라는 질문을 공개 논의 (2026.6.5)
- 과기정통부 '과학 AI-Lab' (2026.12.23): 가설 설정부터 논문 초안까지 돕는 연구용 AI 플랫폼. 2027년 상반기 정식 서비스 목표
- 과기정통부 'K-문샷 AI 과학자' 이행안 (2026.12.30): 2029년 협업 → 2032년 사람 감독 아래 AI 주도 → 2035년 자율 연구 목표. 2027년 759억 원 투입

## 4. 앞으로의 쟁점

- 발견의 병목이 실험실에서 **전문가의 데이터 검증**으로 옮겨 갈 것이라는 전망(JMIR)
- 누가 저자이고 누가 책임지는가
- AI가 만든 논문이 쏟아질 때 학술 정보의 신뢰를 어떻게 지킬 것인가 → **도서관의 검증·큐레이션 역할이 커지는 지점**

## 출처

- UBC, AI Scientist (2026.3.27): https://science.ubc.ca/news/2026-03/new-ai-scientist-conducts-its-own-research
- UBC CS: https://www.cs.ubc.ca/news/2026/03/ai-scientist
- Vector Institute, AI Scientist 해설: https://vectorinstitute.ai/?p=26786
- Nature Asia 보도자료 (2026.5.20): https://www.natureasia.com/en/info/press-releases/detail/9330
- Nature Asia 일본어판(논문 서지): https://www.natureasia.com/ja-jp/nature/pr-highlights/15543
- EurekAlert, AI 과학자 시대: https://www.eurekalert.org/news-releases/1140758
- ARIA: https://aria.org.uk/insights/can-an-ai-scientist-really-discover-knowledge
- Zitnik Lab, Open AI Scientists: https://zitniklab.hms.harvard.edu/2026/03/21/OpenAIScientists
- JMIR (2026): https://www.jmir.org/2026/1/e114408
- TechCrunch, Fable 5.1 과학 결과: https://techcrunch.com/2026/09/01/anthropics-new-fable-release-is-cheaper-less-restrictive/
- Google Research, Cogentic (2026.12.18): https://research.google/blog/mathematical-proof-discovery-with-gemini/
- Anthropic, Claude Conjectures (2026.12.17): https://www.anthropic.com/conjectures
- OpenAI, 사람 감독 측정 (2026.12.18): https://openai.com/index/human-oversight-of-ai-research/
- OfficeChai, OpenAI, 버치–스위너턴다이어 추측의 계수 부분을 증명했다고 주장 — 검증 전 (2026.12.19): https://officechai.com/ai/openai-birch-and-swinnerton-dyer-rank-conjecture/
- OfficeChai, Anthropic, 사내 AI 연구의 약 51%가 자동화 4단계에 도달했다고 발표 (2026.12.21): https://officechai.com/ai/median-anthropic-researcher-now-spends-23k-on-ai-agents-per-day-90th-percentile-spends-252k/
- OpenAI, OpenAI, 추론이 들어가는 모든 연구 작업에 안전성 입증 문서 의무화 (2026.12.22): https://openai.com/index/openai-safety-cases-update/
- MLQ.ai, Mistral, 과학 연구팀 'Mistral Discovery' 출범 — CERN과 물리 모델 협력 (2026.12.22): https://mlq.ai/news/mistral-launches-discovery-science-team-with-cern-asml-and-samsung/
- 데일리안, 과기정통부, 연구용 AI 플랫폼 '과학 AI-Lab' 핵심 기능 구현 — 2027년 상반기 정식 서비스 목표 (2026.12.23): https://www.dailian.co.kr/news/view/1731140/%EA%B3%BC%EA%B8%B0%EC%A0%95%ED%86%B5%EB%B6%80-%E2%80%98%EA%B3%BC%ED%95%99-AI-Lab%E2%80%99-%ED%95%B5%EC%8B%AC-2026
- MLQ.ai, Anthropic과 수학자, Claude로 쓴 양자위상수학 증명 자료집 공개 — 약 7,700만 줄 (2026.12.23): https://mlq.ai/news/claude-agents-write-77-million-lines-of-lean-to-formalize-quantum-topology/
- MLQ.ai, 익명 랭글랜즈 증명 주장 (2026.12.29): https://mlq.ai/news/anonymous-lean-upload-claims-langlands-proof-as-mit-checks-pass-5-of-8/
- 서울경제 영문판, K-문샷 AI 과학자 이행안 (2026.12.30): https://en.sedaily.com/business/2026/12/30/korea-targets-fully-autonomous-ai-scientist-by-2035
- TechCrunch, AI가 만든 낯선 수학 (2026.12.31): https://techcrunch.com/2026/12/31/ai-is-coming-up-with-math-that-even-experts-find-strange
- N Globe, Kimi 생명과학 플러그인 (2026.12.31): https://nglobenews.com/en/article/china-moonshot-kimi-life-science-plugin-20-skills-biomedical-databases-2026-12-30
- Kingy AI, OpenAI 논문 55편 점검 (2027.1.1): https://kingy.ai/blog/openai-new-years-eve-math-papers/

## 업데이트 기록

- 2026-12-18: 최초 작성
- 2026-12-22: Cogentic, Claude Conjectures, OpenAI 감독 연구 추가
- 2026-12-23: OpenAI BSD 추측 증명 주장 추가 / 오후: Anthropic 연구 자동화 수치, OpenAI 안전성 입증 문서, Mistral Discovery, 과학 AI-Lab 추가
- 2026-12-25: 양자위상수학 증명 자료집 추가
- 2026-12-30: 익명 랭글랜즈 증명 주장 추가
- 2027-01-01: K-문샷 AI 과학자 이행안 추가 / 오전: OpenAI 수학 에이전트 보도 추가 / 저녁: Kimi 생명과학 플러그인 추가
- 2027-01-02: OpenAI 논문 55편 추가
