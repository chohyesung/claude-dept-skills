# 개발 부서 추가 팀원

부서 스킬이 일을 시작할 때 이 표를 읽고, 적힌 단계에 그 스킬을 끼워 써요. 줄을 지우면 그 스킬은 안 써요.
- 단계: SKILL.md '일하는 순서'의 번호·이름, 또는 맨 앞 / 마무리 / 필요할 때
- 어떻게: 앞에 / 뒤에 / 대신 / 같이

| 단계 | 스킬 | 어떻게 | 메모 |
|---|---|---|---|
| 1 요구사항 | grilling | 같이 | 만들 것을 질문으로 좁히기 (grill-me는 사용자가 직접 부를 때만 돼서 이걸 써요) |
| 4 구현 | karpathy-guidelines | 같이 | 필요한 곳만 고치고 요청에 없는 기능은 넣지 않기 |
| 8 보안 | security-audit | 같이 | 로그인·결제·개인정보가 있을 때, 내 코드에만 |
| 10 인계 | handoff | 같이 | 대화가 길어지면 결정 사항과 다음 할 일 정리. 사용자가 /handoff 로 직접 불러요 |
| 맨 앞 | /rtk (Claude Code 프로그램) | 같이 | 긴 명령 결과를 줄여 넘겨 입력 토큰 60~90% 절약. 한 번만 설치: winget install rtk-ai.rtk → rtk init -g → Claude Code 다시 켜기 |
| 맨 앞 | /serena (Claude Code 연결) | 같이 | 코드 전체 대신 필요한 부분만 찾아 읽기. 설치는 Claude Code에 "https://github.com/oraios/serena 를 설치하고 연결해 줘" |
| 4 구현 | /ponytail (Claude Code 플러그인) | 같이 | 필요한 만큼만 코드 짜기. /plugin marketplace add DietrichGebert/ponytail → /plugin install ponytail@ponytail, 강도는 /ponytail lite·full·ultra |
| 한도 끝났을 때 | /codex (Claude Code 플러그인) | 대신 | 챗GPT 계정(무료도 됨)으로 하던 대화를 Codex로 넘기기: /codex:transfer → 같은 폴더 터미널에서 codex resume. 설치: /plugin marketplace add openai/codex-plugin-cc → /plugin install codex@openai-codex → /codex:setup |
| 한도 끝났을 때 | /free-claude-code (Claude Code) | 대신 | 화면은 Claude Code 그대로, 답하는 모델만 무료로 바꾸기. NVIDIA NIM 무료 키 필요. github.com/Alishahryar1/free-claude-code README대로 |
| 4 구현 | /context7 (Claude Code 연결) | 같이 | 라이브러리 최신 문서 확인. 설치: claude mcp add context7 -- npx -y @upstash/context7-mcp, 요청 끝에 use context7 |
| 6 직접 확인 | /playwright (Claude Code 연결) | 같이 | 브라우저를 직접 열어 눌러 보며 확인 (Microsoft, Apache-2.0). 설치: claude mcp add playwright npx @playwright/mcp@latest 또는 /plugin install playwright@claude-plugins-official |
| 2 설계 | /egm (Claude Code 플러그인) | 뒤에 | 설계서를 대화 맥락 없는 새 검토자들이 읽기 전용으로 다시 검토해 빠진 점 찾기 (Google, Apache-2.0). 설치: claude plugin marketplace add google/elephant-goldfish-model → claude plugin install egm@egm. 토큰이 평소보다 많이 들어요 |
| 7 완료 검증 | code-reviewer | 앞에 | 바뀐 코드를 맞는지·보안·고치기 쉬운지·성능 순으로 리뷰. 막는 문제/고칠 것/사소한 것으로. Claude Code면 같은 이름 에이전트에게 맡겨 맥락 없이 보게 해요 |
| 7 완료 검증 | reality-checker | 같이 | '다 됐어요' 전에 기본값 '아직 멀었음'으로 두고 화면 캡처·실행 결과 증거로 판정. 출시 전에. Claude Code면 같은 이름 에이전트에게 맡겨요 |
| 4 구현 | /modern-web-guidance (Claude Code 플러그인) | 같이 | 웹 화면·CSS·브라우저 JS를 짤 때 최신 웹 표준 가이드를 먼저 찾아봐요 (Google Chrome, Apache-2.0). 설치: claude plugin install modern-web-guidance@claude-plugins-official |
