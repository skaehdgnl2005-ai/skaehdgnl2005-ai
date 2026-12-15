# 남동휘 — 결과물로 증명하는 개발자·창업가

> Political science & business major who ships. Everything below is a working artifact with its own verification: tests, gates, measurements, or real users.

정치외교·경영을 전공했고, 아이디어를 직접 만들어 검증합니다. 고려대 멋쟁이사자처럼 부대표. 맞춤형 동화책으로 수요 검증을 마치고 시장 진입을 준비 중입니다.

이 계정의 저장소는 네 가지 축으로 읽으면 됩니다. 제품은 저장소 하나씩, 소형 실험·스킬·하네스는 성격별로 묶은 저장소(`ai-experiments`, `claude-skills`, `agent-harnesses`) 안의 폴더입니다. 각 저장소 README는 같은 구조(무엇을 / 왜 / 어떻게 검증했나 / 실행 / 상태)로 쓰여 있고, 숫자는 코드와 문서에서 확인된 것만 적었습니다.

---

## 1. 배포·운영까지 간 제품 `shipped-products`

| 저장소 | 무엇 | 검증 |
|---|---|---|
| [mylecture-1](https://github.com/skaehdgnl2005-ai/mylecture-1) · [live](https://mylecture-1.vercel.app) | 중학생 학급용 "10년 뒤의 나" AI 그림 생성 수업 웹앱. Postgres가 큐이자 분당 레이트리미터 | 실제 프로덕션 30명 교실 시뮬레이션: 그림 60/60, 5xx·타임아웃 0건(요청 7,100건), Vitest + Playwright |
| [book_site](https://github.com/skaehdgnl2005-ai/book_site) | 그림책 제작소 — 맞춤 동화책 커머스. TossPayments 결제, Prisma/RLS, 되돌릴 수 없는 동작은 사람 승인 토큰 필수 | 테스트 98파일(단위 43 + E2E 56), GitHub Actions CI, features 91/92 |
| [storytale](https://github.com/skaehdgnl2005-ai/storytale) | 아동발달 가드레일 안에서 만드는 개인화 그림책 생성 (FastAPI + RN 모노레포). 4층 AI 파이프라인, 프롬프트 8종 버전 관리 | pytest 50파일, CI, 품질 게이트 G1~G3.5 계획/결과 문서 쌍 |
| [denda-app](https://github.com/skaehdgnl2005-ai/denda-app) | 된다 — 시간 투표·장소 선택·예약을 한 번에 잡는 RN 앱. 카카오 OIDC, 네이버 지도, 에브리타임 OCR, 캘린더 동기화 | 테스트 163파일 + Maestro 실기기 e2e 4종, Supabase 마이그레이션 24 + Edge Function 10, EAS 3채널 |
| [ittae](https://github.com/skaehdgnl2005-ai/ittae) | 모임 — 시간 투표·게스트 초대 링크·Google 캘린더 연동 소셜 스케줄링 웹앱 (Next.js 16, Vercel) | Vitest 9파일, RLS 누락 자동 차단 스크립트, 하네스 훅 자체 테스트 |
| [voicepin-speech-aid](https://github.com/skaehdgnl2005-ai/voicepin-speech-aid) | 말결 — 파킨슨병 구음장애 발화를 인식·복원해 또렷한 TTS로 대신 말해주는 접근성 웹앱 (국민대 해커톤) | 목소리별 F0 폭 실측으로 감정 기능 폐기 결정, iPhone 실기기 지연 3.5~4.9초 |
| [lost_item_MCP](https://github.com/skaehdgnl2005-ai/lost_item_MCP) | 분실물 레이더 — 경찰청 습득물 공공데이터 2종(경찰서·지하철/철도/공항/대학)을 전수 조회하고 매일 아침 새 후보를 감시하는 Vooy MCP 서버·레시피 (고려대 SUPERWEEK × Hashed 해커톤) | Before 단독 웹 검색 19분 38초·435단계 실측 → MCP 4도구 단일 전수 조회, check.py(--public) 통과 및 Vooy 실기기 앱·매일 9시 예약 검증 |
| [mymap-app](https://github.com/skaehdgnl2005-ai/mymap-app) | SNS에서 본 장소를 공유 한 번으로 저장하는 개인 큐레이션 지도 (Expo + Mapbox 커스텀 스타일) | Phase 게이트 방법론, 수동 스모크 (자동화 테스트 없음) |
| [fifty-one-percent](https://github.com/skaehdgnl2005-ai/fifty-one-percent) | 51% — 다수의 선택을 예측하는 O/X 퀴즈 대전 게임 (Expo + Supabase) | Jest 51/51 |
| [framecut](https://github.com/skaehdgnl2005-ai/framecut) | FrameCut — 영상을 프레임 단위로 넘기며 이미지를 저장하고 구간을 자르는 로컬 데스크톱 앱 (Electron + React 19 + ffmpeg) | 합성 영상 7종(23.976~240fps)의 전 프레임을 원본과 대조하는 테스트 7/7 — 이 대조로 1프레임 밀림 버그를 찾아 수정 |
| [africa-map-quiz](https://github.com/skaehdgnl2005-ai/africa-map-quiz) · [live](https://africa-quiz-app-2026.web.app) | 지도에서 아프리카 54개국을 맞히는 한/영 퀴즈 (React 19 + d3-geo, Firebase) | 국가·지도 데이터 교차 검증 54/54 (UI 테스트 없음) |
| [멋쟁이사자처럼 고려대 공식 사이트](https://likelion-ku.vercel.app/) | 학회 공식 사이트 — 제작자로 선정되어 개발·배포 | 운영 중 |

## 2. 실사용자가 있는 도메인 도구 `domain-tools`

현직 회계사의 업무를 옆에서 관찰해 도메인 지식을 코드와 프롬프트로 성문화한 도구들입니다. 회계 Claude 스킬 2종은 [claude-skills](https://github.com/skaehdgnl2005-ai/claude-skills) 저장소에 함께 있습니다.

| 저장소 | 무엇 | 검증 |
|---|---|---|
| [krx-price-extractor](https://github.com/skaehdgnl2005-ai/krx-price-extractor) | 공공데이터 API로 상장사 일별 주가를 감사조서용 엑셀로 추출. API 함정(하드 컷오프, 지수명 부분일치)을 config에 성문화, 비개발자용 .bat 배포 | 테스트 585개 통과, 오프라인 픽스처 + 함정 픽스처 |
| [cb-embedded-derivative-model](https://github.com/skaehdgnl2005-ai/cb-embedded-derivative-model) | 리픽싱 전환사채 내재파생상품 공정가치 모델 (Tsiveriotis–Fernandes + FSGM + LSMC) → 24시트 Excel 평가 워크북, IFRS 9/13 공시·감사조서까지 | NumPy ↔ formulas ↔ LibreOffice 삼중 교차검증 |Δ|≈1e-10, 게이트 27/27, pytest 76 |
| [icfr-flowchart-skill](https://github.com/skaehdgnl2005-ai/claude-skills/tree/main/icfr-flowchart) | 업무기술서 → 내부회계관리제도 플로우차트(Mermaid + 제출용 pptx) Claude 스킬. 정답지 5종을 역공학한 판정 규칙 | 적대적 검증 스펙(기본값 FAIL, python-pptx 단정) |
| [korean-cpa-advisor-skill](https://github.com/skaehdgnl2005-ai/claude-skills/tree/main/korean-cpa-advisor) | 한국 회계사 실무 질문에 검증 가능한 답만 내놓게 하는 Claude 스킬 | 스킬 유무 A/B 7회, 사실 주장 12건 웹 검증, 자체 오류 6건 적발 |

## 3. 검증 가능한 AI 출력 `verifiable-ai`

LLM과 생성 모델의 출력을 "느낌"이 아니라 데이터로 고르고 계측한 기록입니다. 소형 실험 5종은 [ai-experiments](https://github.com/skaehdgnl2005-ai/ai-experiments) 저장소 하나에 폴더로 모았습니다.

| 저장소 | 무엇 | 결과 |
|---|---|---|
| [mcm-sync-space](https://github.com/skaehdgnl2005-ai/mcm-sync-space) | 셀카 1장으로 시착 화보를 만드는 O2O 해커톤 데모. 이미지 생성 벤더 베이크오프 하네스(예산 캡·재개·블라인드 채점 갤러리) | R1~R8 라운드 결정 기록, 최종 선택 근거는 품질 동률 + 지연 p95 16.4초 |
| [llm-harness-model-benchmark](https://github.com/skaehdgnl2005-ai/ai-experiments/tree/main/llm-harness-model-benchmark) | 하네스를 바이트 단위로 고정하고 모델만 바꿔 4개 사이트를 빌드시킨 통제 실험. 시각·코드 심사 패널 상호 눈가림 | Opus 221/240 vs Sonnet 167/240 — 차이는 미감이 아니라 명세 준수와 자기검증 |
| [self-refine-convergence](https://github.com/skaehdgnl2005-ai/ai-experiments/tree/main/self-refine-convergence) | LLM 자기정련 루프가 정말 수렴하는지 라운드별 계측 | 수렴 약 1.9라운드, 길이 +16.6% (length creep) |
| [image-experiment-lab](https://github.com/skaehdgnl2005-ai/ai-experiments/tree/main/image-experiment-lab) | 그림책 이미지 가설을 정량 지표로 돌리는 로컬 실험대 — 정체성 블라인드 평정, 배경 ΔE2000/SSIM, 저가 VLM 판정기 캐치율 | 키 없이 Mock 모델로 전체 루프 점검, 실행마다 비용 기록 |
| [watercolor-character-poc](https://github.com/skaehdgnl2005-ai/ai-experiments/tree/main/watercolor-character-poc) | 얼굴 사진 → 그림책 수채화 캐릭터 변환 POC. 모델을 env 한 줄로 교체, 3단 얼굴 게이트 폴백 | 모델별 단가표 (자동화 테스트 없음) |
| [ai-learning](https://github.com/skaehdgnl2005-ai/ai-learning) · [live](https://skaehdgnl2005-ai.github.io/ai-learning/) | AI 동작 원리를 눈으로 보는 무의존 JS 시각화 — micrograd 자동미분 재구현 | node --test 20개, GitHub Pages |
| [micrograd-lecture-notes-ko](https://github.com/skaehdgnl2005-ai/ai-experiments/tree/main/micrograd-lecture-notes-ko) | Karpathy micrograd 강의 한국어 구조화 노트 + EARS 명세 | 위 시각화 도구의 출발점 |
| [생성 AI 프롬프트 스킬 3종](https://github.com/skaehdgnl2005-ai/claude-skills#생성-ai-프롬프트-가이드) | Kling 3.0 Omni(영상) · Nano Banana 2(이미지) · Suno v6(음악) 프롬프트를 원래 의도를 지키며 다듬는 Claude 스킬 | 공식 문서 근거와 확인하지 못한 기능을 구분해 기록 (생성 성능은 미검증) |

## 4. AI 코딩 에이전트 운영 설계 `agent-harness`

위 제품들을 혼자서 일관되게 만들 수 있었던 이유입니다. 규칙·훅·스킬로 에이전트를 운영하고, 하네스 자체를 계측해 튜닝했습니다. 독립 하네스 2종은 [agent-harnesses](https://github.com/skaehdgnl2005-ai/agent-harnesses) 저장소에 있습니다.

| 저장소 | 무엇 | 근거 |
|---|---|---|
| [fable-harness](https://github.com/skaehdgnl2005-ai/agent-harnesses/tree/main/fable-harness) | 한국어 지시·안정성·짧은 개입을 목표로 한 Claude Code 하네스. 기존 하네스 2종을 계측해 설계 원칙을 도출 | 편집당 5~30초 typecheck 병목, 40일간 저정보 파일 445개 실측 → 검사 4계층 배치, 훅 테스트 13/13 |
| [landing-page-harness](https://github.com/skaehdgnl2005-ai/agent-harnesses/tree/main/landing-page-harness) | 랜딩페이지 기획→구현→측정→개선 루프. 기획서 없는 페이지 편집을 훅이 차단 | 훅 3개·스킬 5개, 쿠키리스 6KB 트래커 → Sheets → 대시보드 |
| [denda-app](https://github.com/skaehdgnl2005-ai/denda-app) / [ittae](https://github.com/skaehdgnl2005-ai/ittae) / [book_site](https://github.com/skaehdgnl2005-ai/book_site) | 제품 안의 `.claude/` 하네스: 규칙·스킬·훅·리뷰 에이전트 계층, 결정 번호 참조(D1~D44), 하네스 준비도 스코어카드 | 훅 자체 테스트, 하드 게이트 8/8 |

---

**연락**: skaehdgnl2005@gmail.com
