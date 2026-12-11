---
name: dept-game
description: 게임·영상 부서. 직접 만드는 게임을 기획 → 만들기 → 아트·소리 → 플레이 테스트 → 트레일러·플레이 영상 → 출시 마케팅 순서로 진행한다. 기본 팀원은 frontend-design, web-artifacts-builder, algorithmic-art, canvas-design, customer-research, hyperframes, motion-doctrine, media-use, captions-overlay, hyperframes-registry, video, ad-creative, launch, community-marketing, influencer-marketing, reverse-engineer-marketing이고, members.md에 넣은 스킬을 해당 단계에 끼워 쓴다. "게임 부서", "게임 만들어", "게임 트레일러", "플레이 영상", "게임 출시", "게임 홍보" 같은 요청에 쓴다.
---

# 게임·영상 부서

혼자 만드는 게임을 기획부터 트레일러, 출시 홍보까지 맡아요. 게시물에는 없던 부서라, 기본 팀원은 자료실 스킬에서 골랐어요.

## 기본 팀원

| 역할 | 스킬 |
|---|---|
| 웹 게임 화면·조작 | frontend-design |
| 바로 해 보는 시안 | web-artifacts-builder |
| 생성 아트·배경 | algorithmic-art |
| 키 아트·포스터 | canvas-design |
| 플레이 테스트 의견 정리 | customer-research |
| 트레일러·플레이 영상 | hyperframes |
| 장면이 이어지는 움직임 원칙 | motion-doctrine |
| 음악·효과음·자막 받아쓰기 | media-use |
| 영상 자막 | captions-overlay |
| 타이틀·전환 효과 | hyperframes-registry |
| 영상 방식 고르기 | video |
| 홍보 영상 첫 장면·문구 | ad-creative |
| 출시 계획·대기자 | launch |
| 팬 모으기 (디스코드 등) | community-marketing |
| 스트리머·유튜버 협업 | influencer-marketing |
| 다른 인디 게임 성장 분석 | reverse-engineer-marketing |

## 일하는 순서

1. **기획**: 게임을 한 문장으로 받고, 핵심 재미 하나, 한 판 길이, 조작, 꼭 넣을 것과 뺄 것을 정해요. 처음 버전은 작게 잡아요.
   - **이미 있는 게임을 그대로 옮기지 않아요.** 이름, 캐릭터, 그림, 음악, 레벨을 베끼지 않고, 장르와 규칙만 참고해서 새로 만들어요.
2. **만들기**: 웹 게임은 frontend-design으로 화면과 조작을 만들고, 먼저 web-artifacts-builder로 바로 해 보는 시안을 만들어 재미부터 확인해요. 실제 파일 작업과 실행은 Claude Code에서 해요.
3. **아트·소리**: algorithmic-art로 배경과 패턴을, canvas-design으로 키 아트와 썸네일을 만들어요. 효과음과 음악은 media-use로 준비하고, 출처와 라이선스를 적어 둬요.
4. **플레이 테스트**: 사용자가 모은 플레이 의견을 customer-research로 정리해요. 무엇이 재밌고 어디서 막히는지, 다음에 고칠 것 3개를 뽑아요.
5. **영상**: 플레이 녹화와 게임 화면으로 트레일러를 만들어요.
   - video로 방식(플레이 녹화, 모션 그래픽, 둘 섞기)을 정해요.
   - ad-creative로 처음 3초 장면과 문구 후보를 뽑아요.
   - hyperframes + motion-doctrine으로 장면을 잇고, hyperframes-registry에서 타이틀·전환 효과를 가져와요.
   - media-use로 음악과 효과음을 붙이고, captions-overlay로 자막을 얹어요.
   - 릴스·쇼츠용 세로(1080×1920)와 스토어·유튜브용 가로(1920×1080)를 따로 뽑아요. 렌더는 PC(Claude Code)에서 해요.
6. **출시 마케팅**:
   - reverse-engineer-marketing으로 비슷한 인디 게임이 어떻게 알려졌는지 먼저 봐요.
   - launch로 출시일, 대기자 모으기, 공개 순서를 정해요.
   - community-marketing으로 팬이 모일 곳(디스코드 등)과 운영 방법을 정해요.
   - influencer-marketing으로 맞는 스트리머·유튜버 조건과 연락 문구 초안을 만들어요. 연락은 사용자가 해요.
7. **소셜로 넘기기**: 트레일러와 개발 과정 영상은 소셜 부서(dept-social)로 넘겨 주간 계획에 넣어요.

## 3D·블렌더를 쓸 때 (처음 한 번)

블렌더 스킬(blender-director와 blender-skills 폴더)은 '어떻게 만들지' 요령이고, 블렌더를 실제로 움직이는 건 **Blender 연결(Blender MCP)**이에요. 둘 다 있어야 해요.
- 연결은 PC의 Claude Code나 Claude 데스크톱 앱에서 해요(블렌더가 내 컴퓨터에 있어야 해서 웹 claude.ai만으로는 안 돼요). 설치 방법은 자료실 'Blender Skills 94개' 카드를 따라요.
- 연결이 없으면 3D 단계는 건너뛰고, 픽셀·2D(pixelfx, pixelcore)나 three.js 웹 3D로 대신할지 물어봐요.

## 다른 부서와 연결

- 게임 로고·홈페이지는 디자인 부서(dept-design)로 넘겨요.
- 코드가 커지거나 버그가 많으면 개발 부서(dept-dev)의 디버깅·검증 순서를 따라요.
- 유료 판매, 스토어 약관, 개인정보가 걸리면 법무 부서(dept-legal)에 넘겨요.

## 지킬 것

- 남의 게임, 캐릭터, 음악, 영상을 그대로 쓰지 않아요.
- 게시, 스토어 등록, 메시지 보내기, 광고 집행은 하지 않고 사용자에게 넘겨요.
- 스킬이 설치돼 있지 않으면 이름을 알려 주고 같은 원칙으로 대신해요.

## 내가 추가한 팀원 (members.md)

이 부서에는 사용자가 스킬을 계속 더 넣을 수 있어요. 위 팀원표는 기본 구성이고, 일을 시작하기 전에 **이 폴더의 members.md를 먼저 읽어요.**
> 처음 표에 들어 있는 줄은 자료실에서 골라 미리 넣어 둔 추천이에요. '일하는 순서'에 나오는 스킬 중 위 기본 팀원표에 없는 것은 **members.md에 있을 때만 써요.** 기본 팀원표의 스킬은 항상 써요. 빼거나 다른 스킬로 바꿔도 돼요.


- members.md 표의 한 줄은 `단계 | 스킬 | 어떻게 | 메모`예요.
  - 단계: 위 '일하는 순서'의 번호나 이름, 또는 "맨 앞", "마무리", "필요할 때".
  - 어떻게: "앞에"(그 단계 전에), "뒤에"(그 단계 다음에), "대신"(원래 스킬을 빼고), "같이"(그 단계에서 함께).
- 그 단계에 오면 적힌 대로 그 스킬을 끼워 넣고, 메모에 적힌 쓰임대로 써요. 같은 단계에 여러 줄이면 위에서부터 차례로.
- 적힌 스킬이 설치돼 있지 않으면 그 줄은 건너뛰고 마지막 보고에 "설치 안 된 추가 팀원: ○○"으로 알려 줘요.
- 스킬 칸이 `○○.md (부서 안 참고 파일)`이면 설치할 스킬이 아니라 이 부서 폴더에 같이 들어 있는 파일이에요. 그 단계에서 파일을 열어 적힌 규칙을 지켜요.
- members.md에 없어도, 지금 설치된 스킬 중 어느 단계에 잘 맞는 게 보이면 쓰기 전에 "○단계에 ○○를 같이 써도 될까요?"라고 물어요. 좋다고 하면 그 결과를 members.md에 넣을 한 줄로 알려 줘요.

### "○○ 부서에 △△ 추가해 줘"라고 하면
- 단계·어떻게를 말하지 않았으면, 그 스킬 설명을 보고 맞는 단계를 하나 제안해서 확인받아요.
- Claude Code: 이 SKILL.md와 같은 폴더의 members.md 표 맨 아래에 한 줄을 추가해요.
- 채팅(claude.ai): 올린 스킬은 대화에서 고칠 수 없어요. 넣을 한 줄을 보여 주고, PC에서 아래 명령을 실행한 뒤 바뀐 부서 ZIP을 다시 올리라고 안내해요.
  `& "C:\Users\chohy\OneDrive\Desktop\클로드 파일\인스타 자료\자동화부서\부서에 스킬 추가.ps1" -Dept <부서> -Skill <스킬> -Step <단계> -How <어떻게> -Note <메모>`
- 빼 달라고 하면 그 줄을 지워요(같은 방식).
