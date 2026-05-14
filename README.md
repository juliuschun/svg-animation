# svg-animation

Claude Code용 **애니메이션 SVG 인포그래픽 생성 스킬**.
시네마틱한 다크 톤, 순차 페이드인, 패시브 루프 — 순수 SVG (`<animate>` / `<animateTransform>`) 만 사용해서 GitHub README 에서도 그대로 돈다. JS·CSS keyframe 없음.

```
"AI 에이전트 스택을 SVG 애니메이션으로 그려줘"
       ↓
Concept → Storyboard → SVG → 파일
```

## 설치 — 학생용 30초 안내

Claude Code 가 깔려 있다면, 새 세션에서 아래 한 줄을 그대로 붙여넣으면 됩니다.

```
이 GitHub repo 를 ~/.claude/skills/svg-animation/ 로 클론해줘:
https://github.com/juliuschun/svg-animation
```

Claude 가 알아서 git clone 을 실행하고, 다음부터 `/svg-animation` 으로 호출 가능합니다.

수동으로 깔려면:

```bash
git clone https://github.com/juliuschun/svg-animation ~/.claude/skills/svg-animation
```

설치 후 Claude Code 를 재시작 (또는 새 세션 시작) 하면 스킬이 자동 인식됩니다.

## 사용 방법

`/svg-animation` 호출 후 그리고 싶은 컨셉을 던지면 됩니다.

```
/svg-animation 멀티 에이전트가 협업하는 모습을 도시 야경 메타포로
```

또는 그냥 자연어로:

```
"agentic stack 을 SVG 애니메이션으로 시각화해줘"
"문제 상황 — 데이터 사일로를 SVG 로 그려줘"
```

스킬 발동 시 흐름:

1. **References 먼저 읽기** — `references/` 안 4개 SVG (agentic-stack / meta-skill / problem-skill-sprawl / problem-team-sharing) 의 미학과 애니메이션 패턴을 흡수
2. **Storyboard** — 등장 순서·메타포·컬러 토큰 결정
3. **SVG 생성** — 800×600 viewBox, 투명 배경, Inter/JetBrains Mono, 글로우 필터, 순차 페이드인 + 패시브 루프
4. **파일 저장** — 결과 SVG 를 사용자 워크스페이스에 떨어뜨림

## 스킬 구성

| 파일 | 역할 |
|---|---|
| `SKILL.md` | 스킬 본문 — 컬러 팔레트, 폰트, 애니메이션 패턴, 품질 체크리스트 |
| `references/agentic-stack.svg` | Bottom-up 레이어 스택 + 에너지 빔 메타포 |
| `references/meta-skill.svg` | Lock/unlock → branching tree 메타포 |
| `references/problem-skill-sprawl.svg` | 흩어진 카오스 + 경고 배지 |
| `references/problem-team-sharing.svg` | 사일로 컬럼 + 차단된 라인 |

References SVG 는 **그대로 GitHub README 에 임베드 가능** — 별도 도구 불필요.

## 결과 예시

`references/` 의 SVG 들을 그대로 열어보면 톤을 바로 느낄 수 있습니다. 모든 결과물은:

- 다크 배경 위 (또는 투명 배경) 사이안·퍼플·앰버 글로우
- Inter / JetBrains Mono 한글·영문 혼용
- 등장 시 6-12초 fade-in 시퀀스, 이후 무한 패시브 루프 (호흡·반짝임·미세 회전)
- 약 250-330줄 짜리 단일 SVG 파일 (15-20KB)

## NOT for

- 단순 정적 다이어그램 → Mermaid (`mermaid` 코드블록) 사용
- 차트·데이터 시각화 → `chart` 코드블록 사용
- 인터랙티브 UI → React/HTML 직접 작성

## 만든 사람

[Julius Chun](https://github.com/juliuschun) · moat ai · 2026.

이 스킬은 [doomoolmori/internal-skills](https://github.com/juliuschun) 사내 라이브러리에서 추출한 공개판입니다. 자유롭게 가져다 쓰시고, 개선하면 PR 환영합니다.

## 라이선스

MIT — `LICENSE` 참조.
