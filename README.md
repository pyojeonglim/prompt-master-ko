한국어 · [English](README.en.md)

> **원본 출처 (Original Repository)**: [nidhinjs/prompt-master](https://github.com/nidhinjs/prompt-master) (License: MIT)

# 🧠 어떤 AI 도구든 통하는 프롬프트를 써 주는 스킬 — 30+ AI 도구 프로필·14개 템플릿·37개 실패 패턴 (Prompt Master 한국어판)

![](https://i.postimg.cc/kG03s7tk/prompt-banner.png)

<br/>

어떤 AI 도구든 통하는 **정확한 프롬프트** 작성 전용 Claude 스킬. 토큰·크레딧 낭비 0, 맥락과 기억을 끝까지 유지합니다. 한 번에 받았어야 할 답을 받으려고 다시 묻고 또 묻는 일이 없어집니다.

**지원 도구:** Claude, ChatGPT, Codex, Grok, Gemini, o1/o3, MiniMax, Cursor, Claude Code, GitHub Copilot, Windsurf, Bolt, v0, Lovable, Devin, Perplexity, Midjourney, DALL-E, Stable Diffusion, ComfyUI, Sora, Runway, ElevenLabs, Zapier, Make, 그리고 SKILL.md를 읽는 모든 AI 도구.

---

## 🚀 설치

### 추천 — Claude.ai (브라우저)

1. 이 저장소를 ZIP으로 다운로드
2. `claude.ai → 사이드바 → Plugins → Skills → Add a skill → Upload the ZIP file`

### 또는 Claude Code 스킬 폴더에 직접 클론 (덜 권장)

```bash
mkdir -p ~/.claude/skills
git clone https://github.com/pyojeonglim/prompt-master-ko.git ~/.claude/skills/prompt-master
```

### 어느 에이전트든 — skills CLI

```bash
npx skills add pyojeonglim/prompt-master-ko
```

> 한국어판 저장소 기준 명령입니다. 원본 영문판은 `nidhinjs/prompt-master`입니다.

## 🔥 이 스킬이 해결하는 문제

AI 사용자는 누구나 같은 방식으로 크레딧을 낭비합니다.

> 애매한 프롬프트를 쓴다 → 엉뚱한 답을 받는다 → 다시 묻는다 → 조금 나아진다 → 또 묻는다 → 네 번째에야 원하던 답을 받는다

API 호출 세 번을 허공에 날린 셈입니다. 하루에 프롬프트 50개를 쓴다면 이것은 실제 돈과 실제 시간이 빠져나가는 일입니다.

### 핵심 통찰

> "최고의 프롬프트는 가장 긴 프롬프트가 아니라, 모든 단어가 제 몫을 하는 프롬프트다."

대부분의 "프롬프트 생성기"는 프롬프트를 길게 만들지만, 이 스킬은 프롬프트를 **더 날카롭게** 만듭니다.

---

## 🎯 사용법

Claude에게 자연스럽게 말하면 스킬이 켜집니다.

```
Write me a prompt for Cursor to refactor my auth module
```

```
I need a prompt for Claude Code to build a REST API — ask me what you need to know
```

```
Here's a bad prompt I wrote for GPT-4o, fix it: [paste prompt]
```

```
Generate a Midjourney prompt for a cyberpunk city at night
```

```
I have a reference image — help me write a prompt to edit just the head angle
```

```
Break this prompt down and adapt it for Stable Diffusion
```

직접 호출할 수도 있습니다.

```
/prompt-master

I want to ask Claude Code to build a todo app with React and Supabase
```

한국어로 요청해도 됩니다. 예를 들면 "Claude Code로 React+Supabase 할 일 앱을 만들 프롬프트 써 줘", "내가 쓴 GPT 프롬프트가 별론데 고쳐 줘: [프롬프트 붙여넣기]", "밤에 비 오는 사이버펑크 도시 미드저니 프롬프트 뽑아 줘"처럼 말하면 됩니다.

---

## 작동 방식

Prompt Master는 요청마다 정해진 파이프라인을 돌립니다.

1. **대상 도구 감지** — 프롬프트가 어느 AI 시스템용인지 파악하고 알맞은 방식으로 조용히 라우팅
2. **의도 9요소 추출** — 작업, 입력, 출력, 제약, 맥락, 대상, 기억, 성공 기준, 예시
3. **표적 질문** — 결정적인 정보가 빠졌을 때만 최대 3개, 그 이상은 묻지 않음
4. **맞는 프레임워크로 라우팅** — 알맞은 프롬프트 구조를 자동으로 고르고 적용하되 사용자에게 이름은 보여 주지 않음
5. **안전한 기법만 적용** — 역할 부여, 퓨샷 예시, XML 구조, 근거 고정, 필요할 때 기억 블록
6. **모델 최신성 확인** — "최신" 여부에 답이 달린 요청이면 공식 문서 기준으로 모델과 제어 옵션을 확인
7. **토큰 효율 감사** — 출력을 바꾸지 않는 단어는 전부 걷어 냄
8. **프롬프트 전달** — 복사해 붙일 수 있는 깔끔한 블록 하나와 한 줄 전략 메모

---

## 전체 예시 #1 — 이미지 프롬프트 생성

### 사용자 입력
```
Write me a midjourney prompt for a realistic samurai standing in the rain at night
```

### 생성된 프롬프트
```
lone samurai standing in heavy rain at night, traditional armor, 
neon reflections on wet cobblestone street, cinematic lighting, 
dramatic shadows, fog, ultra detailed, photorealistic, 
shallow depth of field --ar 16:9 --v 6 --style raw

negative: blurry, low quality, watermark, cartoon, anime, extra limbs
```
**🎯 대상:** Midjourney · **⚡ 프레임워크:** Visual Descriptor · **💰 토큰:** 가벼움(~60) · **💡 전략:** 줄글 대신 쉼표로 구분한 묘사어, 조명과 분위기를 앞에 고정, 화면비와 버전을 못 박고, 네거티브 프롬프트로 스타일 이탈을 막음.

---

## 전체 예시 #2 — 코딩 프롬프트 생성

### 사용자 입력
```
Build a claude code prompt for a landing page for a business 
dashboard that looks and feels exactly like notion - smooth animations, 
clean ui
```

### 생성된 프롬프트
```
Objective:
Build a fully detailed, production-quality static landing page for a 
business dashboard product. Design must match Notion's exact aesthetic — 
clean, minimal, typographic, with smooth animations throughout.

Stack:
Single HTML file with embedded CSS and vanilla JS. No frameworks. 
No external dependencies except Google Fonts (Inter).

Design Spec — match these exactly:
- Background: #ffffff
- Primary text: #1a1a1a
- Secondary text: #6b7280
- Border color: #e5e7eb
- Accent: #000000
- Font: Inter, weights 400 / 500 / 600 / 700
- Base spacing unit: 8px
- Border radius: 6px on cards, 4px on buttons
- Box shadows: 0 1px 3px rgba(0,0,0,0.08) only — no dramatic shadows
- Buttons: black fill, white text, no border radius above 6px

Sections to build in order:
1. Navbar — logo left, nav links center, "Get started free" CTA right. 
   Sticky on scroll, adds subtle border-bottom on scroll with JS.
2. Hero — large left-aligned heading (max 3 lines), subtext, two CTAs 
   (primary black + secondary outlined), hero screenshot mockup 
   placeholder (gray rounded card, 16:9 ratio).
3. Logos bar — "Trusted by teams at..." with 5 placeholder company names 
   in muted gray, centered.
4. Features — 3-column grid. Each card: icon (use emoji), bold title, 
   2-line description. Hover state: border darkens to #d1d5db, 
   translateY(-2px), transition 200ms ease.
5. How it works — alternating left/right layout, 3 steps. Number badge, 
   heading, description, placeholder screenshot card.
6. Pricing — 2 tiers side by side. Free tier: outlined card. Pro tier: 
   black background, white text, "Most popular" badge. List 4 features 
   each with checkmarks.
7. CTA banner — full-width dark section, centered heading, subtext, 
   single CTA button.
8. Footer — 4-column links, copyright line, minimal.

Animations — implement all of these:
- Fade-in + translateY(20px) to translateY(0) on scroll for every section, 
  using IntersectionObserver. Threshold 0.15. Duration 500ms ease-out.
- Staggered animation on feature cards: 100ms delay between each card.
- Navbar CTA button: background transitions from black to #333 on hover, 
  200ms ease.
- Hero CTA primary: same hover transition. Secondary: background goes from 
  transparent to #f3f4f6 on hover.
- Smooth scroll on all anchor links.
- Navbar border-bottom fades in on scroll past 60px using JS scroll event.

Constraints:
- Single file only — all CSS and JS embedded, no external files
- No dependencies except Google Fonts via CDN link tag
- All placeholder images replaced with styled gray div elements
- Must be pixel-perfect at 375px mobile and 1440px desktop
- No CSS frameworks, no utility classes from external sources

Done When:
- All 8 sections render correctly at both breakpoints
- All animations trigger on scroll without layout shift
- Navbar sticks and border appears on scroll
- Hover states work on all interactive elements
- Opens in browser with zero console errors
```
**🎯 대상:** Claude Code · **💰 토큰:** 보통(~380) · **💡 전략:** "Notion 느낌"이라는 모호한 미적 표현을 정확한 16진수 색상과 픽셀 값으로 바꿔, Claude Code가 잘못 추측할 여지를 없앰. 애니메이션도 정확한 타이밍·방식·트리거까지 정의해 해석이 필요 없게 함.

---

## 🤝 어떤 AI 도구와도 작동

Prompt Master는 20개 넘는 도구의 프로필을 갖고 있습니다. 목록에 없는 도구라도 **보편 지문(Universal Fingerprint)** — 질문 4개로 처음 보는 AI 시스템용 프롬프트도 품질 있게 씁니다.

<details>
<summary><h3> 도구 프로필 30개 넘게 보기 </h3></summary>

| 도구 | 분류 | Prompt Master가 고치는 것 |
|------|----------|--------------------------|
| **Claude 5 / 최신 Claude** | 추론·에이전트 LLM | 모델에 맞는 노력 수준, 범위, XML 구조, 위임 제어 |
| **ChatGPT / OpenAI GPT 모델** | 추론·에이전트 LLM | GPT-6 Luna·GPT-6.1 Sol·GPT-6 Astra·GPT-5.6 호환, 군더더기 없는 계약과 검증된 제어 옵션 |
| **Codex** | 코딩 에이전트 | 파일 범위, 승인 경계, 검증, 범위가 제한된 서브에이전트 |
| **Grok 4.6** | 추론·에이전트 LLM | 검색 근거 고정, 추론 노력, 도구, 캐시, 정지 조건 |
| **Gemini 2.x** | 추론 LLM | 근거 고정, 인용 규칙, 형식 고정 |
| **o3 / o4-mini** | 사고형 LLM | 짧고 깔끔한 지시만 — CoT는 절대 넣지 않음(내부에서 알아서 사고) |
| **Ollama** | 로컬 LLM | 어떤 모델이 올라와 있는지 묻고, Modelfile에 넣을 시스템 프롬프트 포함 |
| **Qwen 2.5 / Qwen3** | 오픈 웨이트 LLM | 채팅 템플릿 형식, 사고 모드와 비사고 모드 구분 |
| **로컬 모델(Llama, Mistral)** | 오픈 웨이트 LLM | 더 짧은 프롬프트, 단순한 구조, 복잡한 중첩 금지 |
| **DeepSeek-R1** | 추론 LLM | 짧고 깔끔한 지시, CoT 제거, 필요하면 사고 출력 억제 |
| **MiniMax (M3 / M2.7)** | 추론 LLM | temperature 제한, 사고 태그 제어, 구조화 출력 최적화 |
| **Claude Code** | 에이전트형 AI | 정지 조건, 파일 범위, 체크포인트 출력 |
| **Cursor / Windsurf** | IDE AI | 파일 경로, 함수 이름, 건드리지 말 목록, 순차 프롬프트 안내 |
| **Cline (구 Claude Dev)** | 에이전트형 IDE | 파일 범위, 승인 관문, 정지 조건, 작업 분해 |
| **GitHub Copilot** | 자동완성 AI | 정확한 함수 계약을 독스트링으로 |
| **Antigravity** | 에이전트형 IDE | 과제 기반 프롬프팅, Artifact 검증, 자율성 수준 |
| **Bolt / v0 / Lovable** | 풀스택 생성기 | 스택 명세, 버전, 스캐폴드하지 말 것 |
| **Figma Make** | 풀스택 생성기 | 컴포넌트 이름 참조, 프레임→코드 범위 |
| **Google Stitch** | 풀스택 생성기 | 구현보다 인터페이스 목표, Material Design 3 명세 |
| **Devin / SWE-agent** | 자율 에이전트 | 시작 상태, 목표 상태, 정지 조건 |
| **Manus** | 자율 에이전트 | 과업 성과 중심, 권한 범위, 기억 고정 |
| **OpenAI Computer Use** | 컴퓨터 사용 에이전트 | 화면 상태, 허용 앱, 되돌릴 수 없는 동작 전 중지 |
| **Perplexity Computer** | 컴퓨터 사용 에이전트 | 결과물 우선 프롬프팅, 범위가 정해진 권한, 검증 단계 |
| **OpenClaw** | 컴퓨터 사용 에이전트 | 대화 정밀도, 영구 기억, 보안 제약 |
| **Perplexity / SearchGPT** | 검색 AI | 모드 명세: 검색 vs 분석 vs 비교 |
| **Midjourney** | 이미지 AI | 쉼표 구분 묘사어, 파라미터, 네거티브 프롬프트 |
| **DALL-E 3** | 이미지 AI | 줄글 묘사, 텍스트 제외 — 생성과 편집 구분 |
| **Stable Diffusion** | 이미지 AI | 가중치 문법 `(word:1.3)`, CFG guidance, 필수 네거티브 프롬프트 |
| **SeeDream** | 이미지 AI | 화풍 먼저, 분위기·공기 묘사어, 네거티브 프롬프트 |
| **ComfyUI** | 이미지 AI | 포지티브/네거티브 노드 분리, 체크포인트별 문법 |
| **Meshy / Tripo / Rodin** | 3D AI | 스타일 + 내보내기 형식 + 폴리곤 예산 + 리깅 요구 |
| **BlenderGPT** | 3D AI | Python 스크립트 출력, Blender 버전, 씬 맥락 |
| **Unity AI** | 3D·게임 AI | 코드보다 게임 장르, 플랫폼 타깃, 메커닉 설명 |
| **Sora / Runway** | 영상 AI | 카메라 움직임, 길이, 컷 스타일 |
| **LTX / Dream Machine / Kling** | 영상 AI | 영화적 언어, 움직임 강도, 스타일 레퍼런스 |
| **ElevenLabs** | 음성 AI | 감정, 속도, 강조, 발화 속도 |
| **Zapier / Make / n8n** | 워크플로 자동화 | 트리거 앱 + 이벤트, 액션 앱 + 필드 매핑 |

</details>

---

## 📐 프롬프트 템플릿 14개 (자동 선택)

Prompt Master는 작업마다 알맞은 구조를 스스로 골라 조용히 라우팅합니다. 사용자는 프레임워크 이름이 아니라 프롬프트만 보게 됩니다.

<details>
<summary><h3> 템플릿 14개 보기 </h3></summary>

| 템플릿 | 잘 맞는 일 |
|----------|----------|
| **RTF** (Role, Task, Format) | 빠른 원샷 작업 |
| **CO-STAR** (Context, Objective, Style, Tone, Audience, Response) | 전문 문서, 리포트, 비즈니스 글쓰기 |
| **RISEN** (Role, Instructions, Steps, End Goal, Narrowing) | 복잡한 다단계 프로젝트 |
| **CRISPE** (Capacity, Role, Insight, Statement, Personality, Experiment) | 창작, 브랜드 보이스, 반복 개선 콘텐츠 |
| **Auditable Reasoning** | 검증 가능한 수학·논리·디버깅·분석 — 숨은 추론 요청 없이 |
| **Few-Shot** | 일관된 구조화 출력, 패턴 복제 |
| **File-Scope Template** | Cursor, Windsurf, Copilot — 코드 편집 AI 전부 |
| **ReAct + Stop Conditions** | Claude Code, Devin, AutoGPT — 자율 에이전트 전부 |
| **Visual Descriptor** | Midjourney, DALL-E, Stable Diffusion, Sora — 이미지·영상 생성 |
| **Reference Image Editing** | 기존 이미지 편집 — 편집과 생성을 자동으로 구분 |
| **ComfyUI** | 노드 기반 이미지 워크플로 — 체크포인트별 포지티브/네거티브 분리 |
| **Prompt Decompiler** | 기존 프롬프트를 분해·변환·단순화·분할 |
| **Current Claude Task Brief** | 최신 Claude 모델의 복잡·다단계·에이전트 작업 |
| **OpenAI Task Brief** | ChatGPT·Codex·API의 복잡한 작업, GPT-6 안내와 GPT-5.6 호환 병행 |

</details>

---

## 🛡️ 안전한 기법 5가지 — 필요할 때만

Prompt Master는 효과가 믿을 만하고 범위가 정해진 기법만 씁니다. 환각이나 예측 불가한 출력을 부르는 방법(Tree of Thought, Graph of Thought, Universal Self-Consistency, 프롬프트 체이닝)은 명시적으로 배제합니다.

| 기법 | 하는 일 |
|-----------|-------------|
| **역할 부여(Role Assignment)** | 구체적인 전문가 정체성을 주어 답의 깊이와 어휘를 맞춤 |
| **퓨샷 예시(Few-Shot Examples)** | 지시보다 형식 일관성이 중요할 때 예시 2~5개 추가 |
| **XML 구조 태그** | Claude 계열 도구가 안정적으로 파싱하는 XML로 섹션을 감쌈 |
| **근거 고정(Grounding Anchors)** | 사실·인용 작업에 환각 방지 규칙 추가 |
| **검증 가능한 추론(Auditable Reasoning)** | 숨은 추론을 요구하지 않고 결론·가정·근거·검증을 요청 |

---

## 🚫 크레딧을 태우는 패턴 37가지 (전후 예시 포함)

<details>
<summary><h3> 작업 패턴 (7) </h3></summary>

| # | 패턴 | 전 | 후 |
|---|---------|--------|-------|
| 1 | **모호한 작업 동사** | "help me with my code" | "Refactor `getUserData()` to use async/await and handle null returns" |
| 2 | **한 프롬프트에 무관한 작업** | "fix login and write a sales email" | 결과나 검토 지점이 다르면 분리, 수용 기준을 공유하는 관련 작업은 함께 |
| 3 | **성공 기준 없음** | "make it better" | "Done when function passes existing unit tests and handles null input" |
| 4 | **에이전트에 과도한 재량** | "do whatever it takes" | 허용 동작 목록과 금지 동작 목록을 명시 |
| 5 | **감정적인 작업 설명** | "it's totally broken, fix everything" | "Throws uncaught TypeError on line 43 when `user` is null" |
| 6 | **전체를 한 번에 만들기** | "build my entire app" | 프롬프트 1(뼈대), 프롬프트 2(기능), 프롬프트 3(다듬기)로 분할 |
| 7 | **암묵적 참조** | "now add the other thing we discussed" | 작업 전체를 매번 다시 적기 — "아까 그거"라고 가리키지 않음 |

</details>

<details>
<summary><h3> 맥락 패턴 (6) </h3></summary>

### 맥락 패턴

| # | 패턴 | 전 | 후 |
|---|---------|--------|-------|
| 8 | **이전 지식 가정** | "continue where we left off" | 이전 결정을 모두 담은 기억 블록 포함 |
| 9 | **프로젝트 맥락 없음** | "write a cover letter" | "PM role at B2B fintech, 2yr SWE experience, shipped 3 features as tech lead" |
| 10 | **잊힌 기술 스택** | 새 프롬프트가 이전 기술 선택과 모순 | 기억 블록에 확정된 스택을 항상 포함 |
| 11 | **환각 초대** | "what do experts say about X?" | "Cite only sources you are certain of. If uncertain, say so." |
| 12 | **대상 독자 미정의** | "write something for users" | "Non-technical B2B buyers, no coding knowledge, decision-maker level" |
| 13 | **이전 실패 언급 없음** | (빈칸) | "I already tried X and it failed because Y. Do not suggest X." |

</details>

<details>
<summary><h3> 형식 패턴 (6) </h3></summary>

| # | 패턴 | 전 | 후 |
|---|---------|--------|-------|
| 14 | **출력 형식 누락** | "explain this concept" | "3 bullet points, each under 20 words, one-sentence summary at top" |
| 15 | **길이 암묵적** | "write a summary" | "Write a summary in exactly 3 sentences" |
| 16 | **도메인 관점 누락** | 도메인 맥락 없는 전문 작업 | 결과가 달라질 때만 전문가 역할 추가 |
| 17 | **모호한 미적 형용사** | "make it look professional" | "Monochrome palette, 16px base font, 24px line height, no decorative elements" |
| 18 | **네거티브 프롬프트 없음(이미지 AI)** | "a portrait of a woman" | 추가: "no watermark, no blur, no extra fingers, no distortion, no text" |
| 19 | **Midjourney에 줄글 프롬프트** | 서술형 문장 전체 | "subject, style, mood, lighting, --ar 16:9 --v 6" |

</details>

<details>
<summary><h3> 범위 패턴 (6) </h3></summary>

| # | 패턴 | 전 | 후 |
|---|---------|--------|-------|
| 20 | **범위 경계 없음** | "fix my app" | "Fix only login form validation in `src/auth.js`. Touch nothing else." |
| 21 | **스택 제약 없음** | "build a React component" | "React 18, TypeScript strict, no external libraries, Tailwind only" |
| 22 | **에이전트 종료 조건 없음** | "build the whole feature" | 명시적 정지 조건 + 의미 있는 마일스톤과 검증 증거 |
| 23 | **IDE AI에 파일 경로 없음** | "update the login function" | "Update `handleLogin()` in `src/pages/Login.tsx` only" |
| 24 | **도구에 안 맞는 템플릿** | Cursor에 GPT식 줄글 사용 | 경로와 범위를 넣은 File-Scope Template로 변환 |
| 25 | **코드베이스 전체 붙여넣기** | 프롬프트마다 저장소 전체 맥락 | 관련 함수와 파일만 범위 한정 |

</details>

<details>
<summary><h3> 추론 패턴 (5) </h3></summary>

| # | 패턴 | 전 | 후 |
|---|---------|--------|-------|
| 26 | **논리 작업에 감사 계약 없음** | "which approach is better?" | 추천, 가정, 기준, 근거, 검증을 요청 |
| 27 | **숨은 추론 요구** | "show your chain of thought" | 대신 간결한 근거, 증거, 검증을 요청 |
| 28 | **세션 간 기억 기대** | "you already know my project" | 새 세션마다 기억 블록을 다시 제공 |
| 29 | **이전 작업과 모순** | 새 프롬프트가 앞선 구조를 무시 | 확정된 결정을 기억 블록에 포함 |
| 30 | **사실 작업에 근거 규칙 없음** | "summarize what experts say about X" | 검증 가능한 출처와 불확실성 명시를 요구 |

</details>

<details>
<summary><h3> 에이전트 패턴 (7) </h3></summary>

| # | 패턴 | 전 | 후 |
|---|---------|--------|-------|
| 31 | **시작 상태 없음** | "build me a REST API" | "Empty Node.js project, Express installed, `src/app.js` exists" |
| 32 | **목표 상태 없음** | "add authentication" | "`/src/middleware/auth.js` with JWT verify. `POST /login` and `POST /register` in `/src/routes/auth.js`" |
| 33 | **조용한 에이전트** | 진행 출력 없음 | "Report meaningful milestones, blockers, and final verification results" |
| 34 | **파일시스템 제한 없음** | 파일 제한 없음 | "Only edit files inside `src/`. Do not touch `package.json`, `.env`, or any config file." |
| 35 | **사람 검토 트리거 없음** | 에이전트가 다 결정 | "Stop and ask before: deleting any file, adding any dependency, or touching the database schema" |
| 36 | **에이전트형 모델의 모호한 첫 턴** | 범위·파일·기준 없이 "fix the auth bug" | 결과, 맥락, 범위, 경계, 수용 기준을 앞에 몰아 배치 |
| 37 | **긴 세션의 맥락 부패** | 반복 수정으로 낡은 가정이 맥락에 남음 | 무관한 작업은 새로 시작하거나 현재 결정과 상태 중심으로 맥락을 압축 |

</details>

---

## 🧠 기억 블록 시스템

대화에 이력이 있으면 Prompt Master는 이전 결정을 뽑아 기억 블록(Memory Block)으로 앞에 붙입니다. AI가 앞선 결정과 모순되지 않게 하기 위해서입니다.

```
## Memory (Carry Forward from Previous Context)
- Stack: React 18 + TypeScript + Supabase
- Auth uses JWT stored in httpOnly cookies, not localStorage
- Component naming convention: PascalCase, no default exports
- Design system: Tailwind only, no custom CSS files
- Architecture: no Redux, context API only
```

긴 세션에서 가장 큰 개선 효과가 나는 부분입니다. 다시 묻느라 버리는 토큰은 대부분 AI가 이미 정한 것을 잊어버려서 생깁니다.

---

## ℹ️ 버전 기록

- **1.8.0** — 최신 모델 반영. Claude Fable 5·Opus 5·Sonnet 5, GPT-5.6 Sol/Terra/Luna, Codex, Grok 4.6 라우팅 추가. 숨은 사고 연쇄 요청을 검증 가능한 추론으로 바꾸고, 현재 적응형 사고 모델에 맞게 Claude 작업 브리프를 일반화.
- **1.7.0** — Opus 4.8 호환. Claude 4.x 라우팅을 버전 인식형으로(4.6/4.7/4.8), Opus 4.8 기본 프로필 추가, Opus 4.7은 라벨 유지. 노력 수준 안내의 하드코딩 제거(도구가 관리). 템플릿 M과 패턴 36이 4.7·4.8을 포괄. patterns.md의 자투리 문구 수정.
- **1.6.0** — Opus 4.7 대응. 템플릿 M(Opus 4.7 Task Brief) 추가. Claude·Claude Code 라우팅을 문자 그대로 따르는 성향, 적응형 사고, xhigh 노력, 세션 위생에 맞게 갱신. 패턴 36~37 추가.
- **1.5.0** — 도구 라우팅 확대. 에이전트형 AI·3D 모델 AI 라우팅 추가. description 189자로 수정. 출력에서 토큰 추정 제거. 지시 계층과 카피라이팅 플레이스홀더 추가.
- **1.4.0** — 참조 이미지 편집 감지, ComfyUI 지원, Prompt Decompiler 모드 추가. Claude Code에서 올바르게 호출되도록 트리거 설명 수정. references 폴더에 템플릿 3개 추가.
- **1.3.0** — PAC2026 위치 구조(30/55/15)로 재구축. 사용자에게 프레임워크를 고르게 하던 것을 조용한 라우팅으로 대체. references 폴더 도입.
- **1.2.0** — 어텐션 구조에 맞게 재구성. 환각을 부르는 기법(ToT, GoT, USC, 프롬프트 체이닝) 제거. 템플릿과 패턴을 references 폴더로 분리.
- **1.1.0** — 도구 범위 확대, 기억 블록 시스템 추가, 크레딧 태우는 패턴 35개.
- **1.0.0** — 최초 공개.

---

## 📄 라이선스

MIT — 자세한 내용은 [LICENSE](LICENSE)를 보세요.

---

## 🇰🇷 한국어판 안내

- 번역 범위: `README.md`(이 문서)와 `SKILL.md`. 원문은 각각 `README.en.md`, `SKILL.en.md`로 그대로 보존했습니다.
- `references/templates.md`와 `references/patterns.md`는 원문 그대로(영문)입니다. 스킬이 필요할 때만 읽어 들입니다.
- `SKILL.md`는 원문의 구조(섹션 순서, 모델별 라우팅 표, 검증 목록)와 모델·도구 식별자를 그대로 유지하고 지시 문장만 한국어로 옮겼습니다. frontmatter의 `description`은 원문을 유지하고 한국어 요약을 덧붙였습니다.
- 예시의 프롬프트 블록은 실제 영어 프롬프트 예시이므로 원문 그대로 두었습니다.

---

## ⭐ Star History

[![Star History Chart](https://star-history.dera.page/svg?repos=nidhinjs/prompt-master&type=Date)](https://star-history.dera.page/#nidhinjs/prompt-master&Date)

---
