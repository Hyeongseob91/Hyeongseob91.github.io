# Personal Academic Homepage - Claude Code Instructions

## Project Overview
김형섭(Hyeong-seob Kim, Harrison)의 개인 홈페이지 (GitHub Pages 배포).
al-folio 스타일의 영문 academic 페이지가 메인이며, 포지셔닝은
"연구를 기반으로 사회 시스템을 AX 전환하는 FDE Lead & Founder" (2026-12-24, Braincrew 직함 변경 반영).

## Tech Stack
- Vanilla HTML/CSS (JavaScript 없음)
- 공용 스타일시트 `academic.css` (al-folio 스타일, Roboto + Roboto Slab + Pretendard)
- BEM 네이밍 (`about__bio`, `entries__role`, `pub__link`, `proj__title` 등)

## File Structure
```
├── index.html          # 메인 academic 홈 (영문): about, publications, talks, experience, education
├── cv.html             # CV (영문): 상세 경력 불릿 + Selected Projects + Hackathons + Awards + Certifications
│                       #   "Download PDF" 버튼 = window.print() (print CSS는 academic.css에 정의)
├── academic.css        # 공용 스타일 (index + cv, print 스타일 포함; detail-* 블록은 상세 페이지용으로 남아 있음)
├── images/profile.jpg  # 프로필 사진
├── .nojekyll
```
구 카드형 포트폴리오 자산(styles.css, scripts.js, 구 프로젝트 상세 페이지 12개와 project.css/js,
images/aboutme·companies·navigation, 프로젝트 이미지, wigtn/, docs/)과 Soundmind 프로젝트 자료
(projects/soundmind.html, 스크린샷, cv의 Selected Projects 항목)는 2026-11-21에 삭제했다
(사용자 지시). 필요하면 git 이력에서 되살린다. 현재 페이지가 참조하지 않는 파일은 저장소에 두지 않는다.

## Content Rules
- **직책 표기**: index About의 현재 직책 목록은 "Current positions" 라벨 아래 괄호 없이 한 줄씩:
  Founder & CEO at WIGTN / FDE Lead at Braincrew / Qwen Ambassador (2026-11-21, RAPIDS LAB 줄 제거;
  2026-12-24, Qwen Ambassador 줄 추가와 Braincrew 직함 변경). 회사 설명은 bio 문단이 담당한다.
  **Braincrew 직함은 "FDE Lead"** (사용자 지시 2026-12-24; 사내 직함 FDE Team Lead를 짧게 쓴 것).
  "FDE Team Lead"·"Head of FDE"·"Forward Deployed Engineering Lead" 같은 변형은 쓰지 않는다. FDE의 풀이는 bio 첫 문단에서
  "lead the forward deployed engineering team"으로 한 번만 한다. 경력 표기(2026-12-24 사용자 선택): cv Braincrew 항목은
  기간 칸을 입사일 기준 "Apr 2026 - Present"로 두고 역할 줄을 둘로 나눈다: "FDE Lead (Dec 2026 - Present)" /
  "AI Research Engineer, Research Engineering Team (Apr 2026 - Dec 2026)". index 경력은 직책 한 줄 "FDE Lead"만.
  4월부터 FDE Lead였던 것처럼 읽히게 이전 직함을 지우지 않는다.
  **Qwen Ambassador는 본인 직함이다** (2026-12-17 Qwen Team(Alibaba) 선정 메일). Qwen Team이 부여한 직함이라
  Current positions에 두지만 고용이 아니므로 Work experience에는 넣지 않고, cv는 **Community** 섹션에만 둔다
  (기간 "Dec 2026 - Present", 소속 줄 "Qwen Team, Alibaba", 불릿 "One of about 100 ambassadors worldwide as of Dec 2026.").
  인원 근거는 2026-12-24 Discord @Qwen Ambassador 역할 목록 99명이다(비공식 수치라 "about"과 기준월을 붙인다; 사용자 지시).
  공식 인원이 공개되면 그 숫자로 바꾼다. "Selected from thousands of applicants" 같은 선정 메일 상투 문구는 쓰지 않는다
  (사용자 판단 2026-12-24). Dev/Event 유형은 확인되지 않았으므로 쓰지 않는다. "Global" 같은
  공식 명칭에 없는 수식어는 쓰지 않는다. 활동 실적은 실제로 생긴 뒤에
  불릿으로 추가한다. 아래 LangChain 앰버서더(Braincrew 대표)와 섞어 쓰지 않는다. Braincrew = "a deep-tech AI company in South Korea
  led by Korea's LangChain Global Ambassador". 앰버서더는 **Braincrew 대표**이지 본인이 아니다: "home to",
  "with" 등 본인이 앰버서더로 읽힐 수 있는 표현 금지, "led by"로 대표에게 귀속시킨다.
  "LangChain Global Partner" 표현 금지 (공식 파트너 계약 없음).
  WIGTN = "an AI company in Korea" (WIGTN 공식 태그라인의 축약형, WIGTN 쪽에서 2026-10-22 통일).
  "AI research and engineering company"는 폐기. cv 역할 줄은 index와 같이 "Founder & CEO"만 쓴다 (사용자 지시 2026-11-21, 회사 설명 꼬리 제거).
  Work experience의 현재 소속 둘에는 기간 칸 아래 `.entries__status` 라벨: Braincrew "Full-time" /
  WIGTN "Self-employed" (LinkedIn 고용 유형 어휘, 2026-09-26).
  "Part-time"·"independent" 표현 금지 (대표를 시간제로 읽히게 함). 과거 경력에는 라벨 없음.
  Work experience 순서(index·cv 동일, 위에서부터): 현재 소속은 **Braincrew → WIGTN**
  (사용자 지시 2026-09-27; 시작일 역순과도 일치), 그 아래 과거 경력은 시작일 역순.
  RAPIDS LAB (MODULABS)은 Current positions와 Work experience에 두지 않는다 (사용자 지시 2026-11-21):
  계약이나 직책 부여가 없는 랩 활동이라 경력 항목이 아니다. GPU AutoML 연구(GUAM)의 소속은
  Modulabs RAPIDS LAB이고 WIGTN은 후원사다(채택 시 1저자 참가비 지원, 포스터에 후원 로고).
  따라서 GUAM을 WIGTN의 연구로 쓰지 않는다: WIGTN 경력 불릿과 bio의 WIGTN 연구 범위(NLP, speech AI)에
  GPU AutoML을 넣지 않는다. GUAM은 결과 확정 뒤 Selected Projects나 Publications에 올리고, 소속은
  그 항목 안에서 "Modulabs RAPIDS LAB"으로 적는다.
  WIGTN 경력 불릿은 연구 → AX 실행(Braincrew delivery partnership, 2026-09 계약) → 오픈소스 순.
  WIGTN 항목에는 최종 고객사(Hyundai Motor, SK 계열)를 쓰지 않는다: 그 계약 당사자는 Braincrew이고
  WIGTN의 레퍼런스는 Braincrew다. 고객사 실명은 Braincrew 첫 불릿에만 둔다.
  고객사는 **계약 주체**로 쓴다: "Hyundai AutoEver (Hyundai Motor Group)" (계약은 오토에버, 실사용자는
  현대차 연구소이나 위임 관계이므로 그룹명만 괄호로; 연구소 실명 금지), SK hynix, SK AX, SK Telecom.
  Braincrew 2~4번 불릿은 도메인·설계 패턴·스택·역할까지만: 고객사와 설계의 1:1 대응, 내부 시스템명,
  수치, 일정, 협력사, 망 구성, 인명 금지 (2026-09-27).
- **IWSLT 표기**: "IWSLT 2026 (co-located with ACL 2026)" — 발표는 IWSLT 소속, ACL은 개최 맥락.
  섹션명은 "Talks" (항목 1건이라 분리 불필요; 진짜 keynote급 초청이 생기면 그때 분리).
  성격은 항목별 괄호 표기: 제목 끝 "(Invited)" + venue 줄 "Oral Session II, IWSLT 2026 ...".
  조직위 발의 편성이므로 (Invited)는 정확하나, 프로그램 공식 Invited Talk는 Bansal·Carpuat
  2건뿐이므로 "Invited Talks"/"Invited Talk"/"Keynote"/"Invited Speaker" 라벨 금지.
- **Publications**: accepted 논문만 등재 (in-prep 금지). Paper 링크는 ACL Anthology.
  게재 완료면 venue 줄은 "In Proceedings of ..." (not "accepted to"). 게재된 항목은 venue 아래
  `.pub__links`(Paper = Anthology, 공개 repo는 Code)를 두고, 교신저자 각주는 그 아래 항목 맨 끝에 둔다.
  RCPS(EMNLP 2026 Industry Track)는 2026-10-24 Anthology 게재 반영(2026.emnlp-industry.90, Code =
  wigtn/WigtnOCR-RADP).
  Non-archival 워크숍 논문도 Publications에 등재. venue 줄은 호스트 학회를 앞에 두고 끝에
  ", non-archival."을 붙인다: "Accepted to the NeurIPS 2026 Workshop on Trust-AI-Eval (TAE),
  non-archival." (MDI 항목). 발표 형식(poster/oral)과 워크숍 부제는 쓰지 않는다. Anthology가
  없으므로 Paper 링크는 학회 공식 페이지(MDI = https://neurips.cc/virtual/2026/178307,
  Code = wigtn/mdi-llm-judge, 2026-11-21 반영). 워크숍 항목이 2건 이상 쌓이면 소제목 분리를 검토한다.
- **저자 역할 표기**: 1저자는 저자 목록 첫 위치 + 본인 이름 볼드로만 표시 (별도 마커 금지).
  교신저자는 이름 뒤 위첨자 `*`(`<sup aria-label="corresponding author">`) + 항목 말미(venue 아래)에
  "* Corresponding author" 각주 (RCPS 항목에 적용됨; 본인 이름은 저자 목록 2번째 —
  카메라레디 확정 순서).
- **Research interests (index 한 줄 + cv 섹션 동일 문구)**: 프레임은 "AI problems enterprise clients struggle with
  in production" (기업 고객의 pain point에서 출발하는 연구, FDE형 독자를 겨냥), 뒤에 논문·연구와 1:1 대응하는
  주제어만 나열: real-time speech translation(WIGVO), document parsing for retrieval(RCPS), LLM-judge
  evaluation(MDI), GPU-accelerated machine learning(Modulabs RAPIDS LAB의 GUAM 연구; 본인 관심사로만 적는다). 실무 항목(production ML deployment)이나
  bio가 담당하는 서사(legacy systems)는 넣지 않는다 (2026-09-27). 논문이 늘면 주제어를 추가·교체.
- **About bio 톤**: 커리어 전환 서사(건축공학 → AI) 유지. 논문·학회명 등 성과 나열은 bio에 넣지 않는다
  (publications 섹션이 담당). 슬로건형 첫 문장 금지.
  구조(2026-09-26 확정): 3문단. ① Braincrew 소속과 하는 일 → ② WIGTN 정체(연구+AX 실행) → ③ 전환 서사.
  1인칭은 "I am" (축약형 "I'm" 금지: academic 페이지 톤 유지).
  WIGTN은 사업자 등록된 회사: "company"로 표기, "group"·"independent research group" 표현 금지.
- **수치는 논문 확정치와 일치**: WIGVO는 "zero echo loops across 147 completed real calls"
  (155 시도 - 8 실패 = 147; "148"이나 "field tests" 표현 금지).
- **em-dash(—) 사용 금지**: 콜론이나 마침표로 대체. 프로젝트 제목 구분자도 콜론.
- **메인은 간결하게**: 프로젝트 상세·경력 불릿은 cv.html에만. 메인 experience는 직책 한 줄.
- **CV 섹션 순서**: Interests → Publications → Talks → Experience → Projects → Hackathons →
  Education → Honors → Community → Certifications (연구 시그널 우선; Community는 2026-12-24 추가).
- **이메일 아이콘**: 표준 `mailto:harrison@wigtn.com` (Gmail compose URL 금지).
- 제거된 것들 (재도입 금지): K-Digital Training 항목, toy projects, Tech Report(reports/),
  한국어 메인 페이지, 구 영문 미러 포트폴리오(`en/`, 2026-11-21 삭제), "To appear"/"upcoming" 등 시한성 표기는 시점 지나면 즉시 제거.

## 새 콘텐츠 추가 패턴
- **논문**: index + cv 양쪽 publications에 `.pub` 항목 (Paper 링크 = Anthology).
- **프로젝트**: `cv.html`의 Selected Projects에 `.proj` 항목 — meta 라벨 + 제목 +
  1-2줄 설명 + 외부 링크 배지(`.pub__links`). 상세 설명 페이지는 기본적으로 만들지 않는다.
  Selected Projects는 연구·프로덕트급만 둔다 (현재 WigtnOCR; GUAM은 결과 확정 시 추가). Soundmind 프로젝트 항목과
  상세 페이지는 다시 넣지 않는다 (사용자 지시 2026-11-21; Soundmind 경력 항목은 유지).
  해커톤은 별도 **Hackathons** 섹션에 같은 `.proj` 마크업으로, meta = 행사명(+ 수상), 설명 1-2줄.
  오픈소스 개발 도구(WIGTN-Coding, LLM Loadtester)는 항목을 만들지 않고 WIGTN 경력 불릿에
  링크로 언급한다 (2026-09-26 재구성: 핵심 프로젝트 희석 방지).
  예외: 리서치 서사가 필요한 대형 프로젝트는 `projects/<name>.html` 상세 페이지를 만든다 —
  academic.css의 `detail-*` 블록 재사용, 영문, JavaScript 없음, em-dash 금지,
  CV 항목에 `Details` 배지로 연결. (현재 상세 페이지 없음)

## 배포
main 브랜치 push = GitHub Pages 배포. 커밋은 Conventional Commits (영어).
