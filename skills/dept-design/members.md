# 디자인 부서 추가 팀원

부서 스킬이 일을 시작할 때 이 표를 읽고, 적힌 단계에 그 스킬을 끼워 써요. 줄을 지우면 그 스킬은 안 써요.
- 단계: SKILL.md '일하는 순서'의 번호·이름, 또는 맨 앞 / 마무리 / 필요할 때
- 어떻게: 앞에 / 뒤에 / 대신 / 같이

| 단계 | 스킬 | 어떻게 | 메모 |
|---|---|---|---|
| 1 규칙 | theme-factory | 같이 | 테마를 빠르게 통일할 때 |
| 3 만들기 | logo-design | 같이 | 로고를 만들 때 (시안 3개 → 작게·흑백 비교 → 키트) |
| 4 다듬기 | improve-animations | 같이 | 버튼·팝업·화면 전환 움직임 |
| 4 다듬기 | emil-design-eng | 같이 | 움직임·디테일 원칙 |
| 마무리 | hallmark | 뒤에 | AI 티 나는 패턴 진단 |
| 마무리 | unslop | 뒤에 | AI 티 지우기 (문구는 그대로) |
| 마무리 | web-design-guidelines | 뒤에 | 글자 대비·버튼 크기·포커스 점검 |
| 0 구조 | site-architecture | 앞에 | 홈페이지면 페이지 구성·메뉴부터 |
| 3 만들기 | copywriting | 앞에 | 화면에 들어갈 소개 문구가 없을 때 |
| 마무리 | copy-editing | 뒤에 | 화면 문구 다듬기 (사용자가 원할 때만) |
| 마무리 | impeccable | 뒤에 | polish로 한 번 더 (Claude Code) |
| 필요할 때 | ai-seo | 같이 | 포트폴리오가 AI 답변에 인용되게 구조 잡기 |
| 필요할 때 | schema | 같이 | 작품 정보를 검색 결과에 표시 |
| 마무리 | /playwright (Claude Code 연결) | 뒤에 | 완성 화면을 브라우저로 열어 깨진 곳·모바일 화면 확인 (Microsoft, Apache-2.0) |
| 마무리 | accessibility-auditor | 같이 | 웹·앱 화면 접근성(WCAG 2.2 AA): 키보드만으로 쓸 수 있는지, 색 대비, 버튼 이름. 스크린 리더 확인은 직접. Claude Code면 같은 이름 에이전트에게 맡겨요 |
| 1 규칙 | extract-design-system | 앞에 | 마음에 드는 공개 사이트 주소를 주면 색·글꼴·간격·모서리·그림자를 디자인 토큰 파일로 뽑아 출발점으로 써요 (MIT). Claude Code 전용: npx로 크롬을 받아 실행해요 |
| 1 규칙 | design-md (참고 자료) | 같이 | Stripe·Linear·Apple 등 유명 사이트의 디자인 규칙 파일(DESIGN.md)을 getdesign.md에서 받아 같이 주면 그 규칙을 기준으로 해요 (VoltAgent/awesome-design-md, MIT). 스킬이 아니라 파일이에요 |
| 2 방향 | oil-ui | 같이 | 서로 다른 방향 3개를 한 화면에 나란히 비교하는 HTML을 만들어 고르게 해요. 다 만든 화면은 캡처로 시각 위계를 다듬어요 (MIT). 비교 페이지 생성은 Python 3.10 이상 |
| 3 만들기 | html-wireframe | 앞에 | 색 없이 정보 순서·메뉴·흐름만 보는 와이어프레임 HTML로 구조부터 확인해요 (Effective HTML, MIT). 이름을 불러야 작동해요 |
| 3 만들기 | html-prototype | 같이 | 와이어프레임 다음, 실제처럼 눌러 보는 시안 HTML (Effective HTML, MIT). 이름을 불러야 작동해요 |
| 3 만들기 | /modern-web-guidance (Claude Code 플러그인) | 같이 | 웹 화면 코드를 짜기 전에 최신 웹 표준(모달·다크 모드·스크롤 애니메이션·이미지 최적화·접근성)을 찾아보고 옛날 방식 코드를 줄여요 (Google Chrome, Apache-2.0). 설치: claude plugin install modern-web-guidance@claude-plugins-official |
