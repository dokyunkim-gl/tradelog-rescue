# 🚀 AI와 함께 만드는 창업 랜딩 페이지

> **Part 2 · GitHub Copilot Free + GitHub Codespaces + Copilot Space** 핸즈온 랩

| 항목 | 내용 |
|---|---|
| 소요 시간 | **45분** |
| 난이도 | 입문 ~ 초급 (React 경험이 없어도 됩니다. 코드는 Copilot과 함께 만듭니다) |
| 준비물 | GitHub 계정, 웹 브라우저, 창업 아이디어 하나 (없으면 샘플 아이디어 사용) |
| 사용 도구 | GitHub Copilot Free, GitHub Codespaces, Copilot Space, GitHub Pages |
| 사용 기술 | React + Vite (SPA), GitHub Actions |
| 결과물 | 내 창업 아이디어를 소개하는 **인터넷에 공개된 랜딩 페이지 URL** |

---

## 📖 시나리오

> 퇴근길 지하철에서 문득 떠오른 창업 아이디어. 투자자도, 개발자도, 디자이너도 아직 없습니다. 지금 있는 것은 **아이디어 한 줄, GitHub 계정, 그리고 AI**뿐입니다.
>
> 오늘의 목표는 **45분 안에 아이디어를 검증할 수 있는 랜딩 페이지를 세상에 공개하는 것**입니다.

### 🎯 미션

1. 창업 아이디어를 정리하고 **Copilot Space**와 대화하며 페이지의 구성과 문구를 구체화한다.
2. **Codespaces**에서 **React + Vite**로 프로토타입 SPA를 만든다.
3. **수정 단계**: 색상, 문구, 섹션을 고친다.
4. **기능 추가 단계**: 대기자 등록 폼을 붙인다.
5. **GitHub Pages**에 **자동 배포**를 구성해, 코드를 push하면 사이트가 갱신되게 한다.

---

## 🗺️ 실습 흐름과 시간 배분

| 단계 | 내용 | 시간 | 주로 쓰는 도구 |
|---|---|---|---|
| **Step 0** | 환경 준비: 저장소, Pages 설정, Codespaces | 3분 | GitHub, Codespaces |
| **Step 1** | 아이디어 정리 & Copilot Space 설정, 기획 대화 | 8분 | **Copilot Space** |
| **Step 2** | React + Vite 프로토타입 만들기 | 8분 | Codespaces, Copilot Chat |
| **Step 3** | 수정: 색상 · 문구 · 섹션 | 7분 | Copilot Chat |
| **Step 4** | 기능 추가: 대기자 등록 폼 | 8분 | Copilot Chat |
| **Step 5** | GitHub Pages 자동 배포 구성 | 8분 | GitHub Actions |
| **Step 6** | 배포 확인 & 마무리 | 3분 | GitHub Pages |
| | **합계** | **45분** | |

### 💡 시작 전에 꼭 읽어 주세요

- **Copilot Free는 채팅 횟수에 한도가 있습니다.** (월 약 50회 수준의 채팅 요청, 코드 자동완성 월 2,000회. 정책은 바뀔 수 있으니 [Copilot 플랜 문서](https://docs.github.com/ko/copilot/get-started/plans)를 확인하세요.) Copilot Space 질문도 채팅 한도를 씁니다. 이 랩은 **총 12~14회 질문**으로 끝나도록 설계했으니 **한 번에 구체적으로** 질문하세요. 한도가 모자라면 각 단계의 **"막혔나요?"** 영역의 참고 코드로 진행할 수 있습니다.
- **Public 저장소가 필요합니다.** GitHub Free 계정에서 GitHub Pages는 공개(Public) 저장소에서 사용할 수 있습니다. 비밀 정보는 넣지 마세요.
- **실제 이메일 수집이 아닙니다.** 이 랩의 대기자 폼은 **서버 없이 브라우저(localStorage)에만 저장**하는 프로토타입입니다. 테스트에는 가짜 이메일(예: `test@example.com`)을 쓰세요.
- Codespaces에는 월 무료 사용량이 있으니 **실습 후에는 Codespace를 중지**하세요.
- 화면 구성과 버튼 이름은 GitHub 업데이트로 조금 달라질 수 있습니다.

### 🧪 샘플 아이디어 (아이디어가 없다면 이걸로!)

> **한끼반찬**: 퇴근길 10분, 1인 가구를 위한 소포장 반찬 정기배송.
> - 타깃: 20~30대 1인 가구 직장인
> - 문제: 장보면 반은 버리고, 요리할 시간이 없고, 자꾸 라면만 먹는다
> - 해결: 1인분 소포장, 퇴근 시간 맞춤 배송, 주간 메뉴 선택

---

## Step 0. 환경 준비 (3분)

### 0-1. Copilot Free 활성화 확인 (Part 1 실습 진행한 경우 생략)

<https://github.com/settings/copilot> 에서 **Copilot Free**가 활성화되어 있는지 확인합니다. (Part 1에서 했다면 생략)

### 0-2. 새 저장소 만들기

1. <https://github.com/new> 로 이동합니다.
2. 다음과 같이 입력합니다.
   - **Repository name**: `my-landing` (영문 소문자와 하이픈 권장. 이 이름이 사이트 주소에 들어갑니다)
   - **Public** 선택
   - **Add README** 켜기
   - **Add .gitignore** Node 선택
3. **`Create repository`** 를 누릅니다.

### 0-3. GitHub Pages 배포 방식 미리 설정

1. 저장소의 **`Settings` → `Pages`** 로 이동합니다.
2. **Build and deployment → Source** 를 **`GitHub Actions`** 로 선택합니다. (선택하면 바로 저장됩니다)

> ⚠️ 이 설정을 빠뜨리면 Step 5에서 배포가 실패합니다. 지금 해 두세요.

### 0-4. Codespaces 열기

1. 저장소 화면의 **`<> Code` → `Codespaces` → `Create codespace on main`** 을 누릅니다.
2. 1~2분 후 브라우저에서 VS Code가 열립니다.
3. 하단 터미널(`` Ctrl + ` ``)에서 Node.js 버전을 확인합니다.

```bash
node -v
```

**v20.19 이상** (또는 v22.12 이상)이면 됩니다. 

4. 상단 Copilot 채팅 아이콘으로 **Chat 패널**을 열어 둡니다(필요한 경우 Copilot 로그인).

---

## Step 1. 아이디어 정리 & Copilot Space 설정 (8분)

코드를 짜기 전에 **무엇을, 누구에게, 어떻게 말할지**부터 정합니다. 이 기획 대화는 Copilot Space에서 합니다.

### 1-1. 아이디어 캔버스 작성 (2분)

Codespaces에서 `docs` 폴더를 만들고 `docs/idea.md` 파일을 새로 만들어 아래 템플릿을 채웁니다. (샘플 아이디어를 쓴다면 그대로 붙여넣으세요.)

```markdown
# 아이디어 캔버스

- 서비스 이름(가칭): 한끼반찬
- 한 줄 소개: 퇴근길 10분, 1인 가구를 위한 소포장 반찬 정기배송
- 타깃 고객: 20~30대 1인 가구 직장인
- 고객의 문제: 장보면 절반을 버리고, 요리할 시간이 없고, 자꾸 라면만 먹는다
- 우리의 해결책: 1인분 소포장 / 퇴근 시간 맞춤 배송 / 주간 메뉴 선택
- 이 페이지의 목표(CTA): 오픈 전 대기자 이메일 모으기
- 원하는 분위기: 따뜻하고 친근한, 집밥 느낌
```

터미널에서 저장소에 올립니다. (Space가 이 파일을 읽을 수 있게 하기 위해서입니다.)

```bash
git add docs/idea.md
git commit -m "docs: 아이디어 캔버스 추가"
git push
```

### 1-2. Copilot Space 만들기 (2분)

1. **새 브라우저 탭**에서 <https://github.com/copilot/spaces> 로 이동해 **`Create space`** 를 누릅니다.
2. **Name**: `landing page plan`, **Owner**: 내 계정
3. **`Add sources`** 로 방금 만든 **`my-landing` 저장소**(또는 `docs/idea.md` 파일)를 추가합니다.
4. **Instructions** 에 아래 내용을 붙여넣고 저장합니다.

```text
당신은 초기 스타트업의 랜딩 페이지를 기획하는 시니어 프로덕트 마케터 겸 카피라이터입니다.
- 근거는 docs/idea.md 의 아이디어 캔버스입니다. 캔버스에 없는 사실(가격, 수치, 고객 후기 등)을 지어내지 마세요.
- 답변은 한국어로, 짧고 구체적으로 작성하세요.
- 문구는 고객의 입장에서 쓰고, 과장 표현과 허위 수치는 피하세요.
- 랜딩 페이지는 React 단일 페이지(SPA)로 만들 예정이므로 섹션 단위로 제안하세요.
- 선택지를 제안할 때는 3안 이내로 하고, 각 안의 장단점을 한 줄로 덧붙이세요.
```

### 1-3. 기획 대화 (4분)

Space 채팅창에서 **순서대로** 질문합니다. (총 3~4회)

**질문 ① 가치 제안 다듬기**

```text
docs/idea.md 를 바탕으로 이 서비스의 핵심 가치 제안을 한 문장으로 정리하고,
첫 화면(히어로)에 쓸 헤드라인 3안과 서브 문구, 버튼 문구를 제안해줘.
```

**질문 ② 페이지 구성 설계**

```text
대기자 이메일 수집이 목표인 단일 페이지 랜딩 사이트의 섹션 구성을 제안해줘.
섹션 순서, 각 섹션의 목적, 들어갈 항목 수를 표로 정리해줘. 섹션은 6개 이내로 해줘.
```

**질문 ③ 명세서로 정리** (여기서 만든 결과물을 코드 단계에서 씁니다)

```text
지금까지 정한 내용을 docs/landing-spec.md 형식의 마크다운으로 정리해줘.
- 서비스 이름, 추천 대표 색상 1개(헥스 코드)와 분위기
- 섹션 순서
- 섹션별 실제 문구(제목, 설명, 카드 항목 등)
그대로 파일에 붙여넣어 쓸 수 있게 코드 블록 하나로 줘.
```

### 1-4. 명세서 저장

Space가 준 마크다운을 복사해 Codespaces에서 **`docs/landing-spec.md`** 파일로 저장합니다. 이 파일이 다음 단계에서 Copilot에게 줄 **설계도**입니다.

✅ **체크포인트**: `docs/landing-spec.md` 에 **섹션 순서와 섹션별 문구, 대표 색상**이 들어 있다.

<details>
<summary>🆘 막혔나요? (Space 사용이 어려울 때)</summary>

- Space에 저장소가 안 보이면 **Private 저장소 접근 권한**이나 Space 기능 활성화 여부를 확인하세요. 안 되면 Codespaces의 Copilot Chat에서 `#file:docs/idea.md` 를 붙여 같은 질문을 해도 됩니다.
- 한도가 모자라면 질문 ①~③을 **하나로 합쳐서** 한 번에 물어보세요.
- 섹션 구성의 기본형: **히어로 → 문제 → 해결 → 이용 방법 → 대기자 등록 → 푸터**. 이 구성으로 바로 Step 2로 넘어가도 됩니다.

</details>

---

## Step 2. React + Vite 프로토타입 만들기 (8분)

### 2-1. 프로젝트 만들기 (2분)

Codespaces 터미널에서 실행합니다. 저장소에 이미 파일이 있으므로 **임시 폴더에 만든 뒤 옮깁니다**.

```bash
npm create vite@latest tmp-app -- --template react --no-interactive
shopt -s dotglob
mv tmp-app/* .
rmdir tmp-app
npm install
```

> 💡 `README.md` 는 Vite 템플릿의 것으로 덮어써집니다. `docs/` 폴더는 그대로 유지됩니다.

개발 서버를 실행합니다.

```bash
npm run dev
```

우측 하단 알림의 **`Open in Browser`** 를 누르면(또는 **`PORTS`** 탭의 🌐 아이콘) Vite 기본 화면이 보입니다. 서버는 **계속 켜 둡니다.** 새 터미널은 터미널 우측 `+` 로 엽니다.

### 2-2. Copilot에게 랜딩 페이지 구현 요청 (4분)
1. 먼저 **`docs/landing-spec.md`**를 Codespaces에 가져오도록 pull을 실행합니다.
2. Copilot Chat 패널에서 아래처럼 요청합니다. `#file:` 로 설계도를 함께 줍니다.

```text
#file:docs/landing-spec.md #file:src/App.jsx
Vite 기본 템플릿 코드를 모두 지우고, 명세서의 섹션 순서대로 랜딩 페이지를 만들어줘.
- 파일: src/content.js, src/App.jsx, src/App.css, src/index.css
- 모든 문구는 src/content.js 에 객체로 모으고, 컴포넌트는 content.js 를 읽어서 그려줘
- 색상은 src/App.css 맨 위 :root 의 CSS 변수(--primary 등)로만 정의해줘
- 상단 고정 헤더(섹션으로 이동하는 링크), 모바일 반응형 포함
- 외부 라이브러리는 설치하지 말고, 대기자 등록 폼은 아직 만들지 마
- 사용하지 않는 기본 파일(src/assets 등)은 지워줘
```

### 2-3. 반영 & 확인 (2분)

1. Copilot이 제안한 코드를 각 파일에 반영합니다. (코드 블록 위 **`Apply in Editor`**, 또는 복사 후 붙여넣기. 반영 전에 diff를 읽어 보세요.)
2. 브라우저 탭이 **자동으로 새로고침**되며 랜딩 페이지가 나타나는지 확인합니다.
3. 터미널에서 오류가 없는지 확인합니다.

```bash
npm run build
```

`✓ built in ...` 가 나오면 성공입니다.

✅ **체크포인트**: 브라우저에 명세서 순서대로 섹션이 보이고, `npm run build` 가 성공한다.

<details>
<summary>🆘 막혔나요? 힌트와 참고 코드</summary>

- 화면이 하얗다면: 브라우저 개발자 도구(F12) Console의 빨간 오류를 복사해서 Copilot에게 `#file:src/App.jsx 이 오류를 고쳐줘` 로 요청하세요.
- 기본 스타일(`index.css`)이 남아 화면이 어색하다면: `src/index.css` 를 아래 내용으로 교체하세요.

```css
* { box-sizing: border-box; }
html { scroll-behavior: smooth; }
body {
  margin: 0;
  font-family: system-ui, 'Segoe UI', 'Apple SD Gothic Neo', 'Noto Sans KR', sans-serif;
  line-height: 1.6;
  color: var(--text);
  background: var(--bg);
}
```

- 전체 참고 완성본(운영자 제공 `landing-reference`)의 `src/` 폴더를 통째로 복사해서 진행해도 됩니다. 이 경우 문구는 Step 3에서 내 아이디어로 바꾸세요.

</details>

---

## Step 3. 수정 단계: 색상 · 문구 · 섹션 (7분)

프로토타입은 **고치기 쉬운 구조**여야 합니다. Step 2에서 문구를 `content.js`, 색을 CSS 변수로 모아 둔 이유가 여기에 있습니다. 세 가지를 차례로 고칩니다.

### 3-1. 색상 바꾸기 (2분)

코드를 직접 고칩니다. `src/App.css` 맨 위의 `:root` 에서 `--primary` 값을 바꿔 보세요. 저장하면 브라우저가 즉시 바뀝니다.

```css
:root {
  --primary: #2f9e44;       /* 예: 초록으로 */
  --primary-dark: #237a34;  /* 버튼에 마우스를 올렸을 때 */
}
```

더 큰 변화를 원하면 Copilot에게 요청하세요.

```text
#file:src/App.css
색상 변수만 바꿔서 전체 분위기를 "차분한 남색 + 연한 회색 배경" 으로 바꿔줘. 변수 이름은 유지해줘.
```

### 3-2. 문구 바꾸기 (2분)

Step 1에서 Space가 제안한 **헤드라인 3안** 중 다른 안으로 바꿔 봅니다. `src/content.js` 의 `hero.title` 을 수정하세요. 문구를 더 날카롭게 다듬고 싶다면:

```text
#file:src/content.js
hero 의 title 과 subtitle 을 더 짧고 임팩트 있게 다시 써줘. 3안을 주고, content.js 구조는 그대로 유지해줘.
```

### 3-3. 섹션 추가하기 (3분)

**자주 묻는 질문(FAQ)** 섹션을 추가합니다. (이미 FAQ를 만들었다면 **"사용 방법"** 또는 **"신뢰 요소"** 섹션 같은 다른 섹션을 추가하세요.)

```text
#file:src/App.jsx #file:src/content.js #file:src/App.css
"자주 묻는 질문(FAQ)" 섹션을 추가해줘.
- 질문과 답변 3개, 문구는 content.js 의 faq 항목으로 추가
- 클릭하면 펼쳐지는 아코디언 형태 (HTML details/summary 사용)
- 위치는 이용 방법 섹션 바로 뒤
- 헤더 메뉴에도 "자주 묻는 질문" 링크 추가
기존 코드는 최소한으로만 바꿔줘.
```

반영 후 헤더 메뉴를 눌러 해당 섹션으로 이동하는지 확인하세요.

✅ **체크포인트**: ① 대표 색이 바뀌었고 ② 헤드라인이 바뀌었고 ③ 새 섹션이 화면에 보이며 헤더 링크로 이동된다.

<details>
<summary>🆘 막혔나요? 힌트와 참고 코드</summary>

**FAQ 섹션 참고 코드**

```jsx
// src/App.jsx
function Faq() {
  const f = content.faq
  return (
    <section id="faq" className="section">
      <h2>{f.title}</h2>
      <div className="faq">
        {f.items.map((item) => (
          <details key={item.q}>
            <summary>{item.q}</summary>
            <p>{item.a}</p>
          </details>
        ))}
      </div>
    </section>
  )
}
```

```js
// src/content.js 에 추가
faq: {
  title: '자주 묻는 질문',
  items: [
    { q: '언제부터 이용할 수 있나요?', a: '현재 준비 중이며, 대기자로 등록하시면 오픈 소식을 가장 먼저 알려 드립니다.' },
    { q: '구독은 언제든 해지할 수 있나요?', a: '네, 약정 없이 언제든 중단할 수 있도록 설계하고 있습니다.' },
    { q: '배송 지역은 어디인가요?', a: '첫 오픈은 서울과 수도권 일부 지역입니다.' },
  ],
},
```

```css
/* src/App.css */
.faq details { margin-bottom: 12px; padding: 16px 20px; background: var(--surface); border: 1px solid var(--border); border-radius: 12px; }
.faq summary { cursor: pointer; font-weight: 700; }
.faq p { margin: 12px 0 0; color: var(--muted); }
```

`App()` 안의 `<Steps />` 다음 줄에 `<Faq />` 를 넣으면 됩니다.

</details>

---

## Step 4. 기능 추가: 대기자 등록 폼 (8분)

랜딩 페이지의 목표는 **관심 있는 사람의 연락처를 모으는 것**입니다. 이메일 입력 폼을 추가합니다.

### 요구사항

- 이메일 입력창 + 등록 버튼
- **형식 검증**: 올바른 이메일이 아니면 오류 문구 표시
- 성공 시 완료 문구 표시, 입력창 비우기
- 같은 이메일 중복 등록 방지
- 데이터는 **브라우저 localStorage에 저장** (서버 없음)
- 등록된 대기자 수 표시
- 헤더/히어로의 버튼을 누르면 폼으로 이동

### 4-1. Copilot에게 요청 (4분)

```text
#file:src/App.jsx #file:src/content.js #file:src/App.css
대기자 등록 폼 섹션(id="waitlist")을 추가해줘. 새 컴포넌트는 src/components/Waitlist.jsx 로 만들어줘.
- 이메일 입력창과 "등록하기" 버튼, 간단한 정규식으로 형식 검증
- 형식이 틀리면 content.js 의 waitlist.error 문구를, 성공하면 waitlist.done 문구를 표시
- 등록한 이메일은 localStorage 에 배열로 저장하고, 이미 있는 이메일은 중복 저장하지 마
- localStorage 읽기에 실패해도(JSON 오류 등) 앱이 깨지지 않게 try/catch 처리
- "이 브라우저에서 등록된 대기자: n명" 을 표시
- 문구는 모두 content.js 의 waitlist 항목으로 추가하고, 섹션은 FAQ 뒤(푸터 앞)에 배치
- 히어로의 버튼은 #waitlist 로 이동하게 해줘
외부 라이브러리는 쓰지 마.
```

### 4-2. 반영 & 동작 확인 (4분)

1. 코드를 반영하고 브라우저에서 아래를 **직접 테스트**합니다.

| 테스트 | 입력 | 기대 결과 |
|---|---|---|
| 잘못된 형식 | `abc` | 오류 문구 표시 |
| 정상 입력 | `test@example.com` | 완료 문구, 입력창 비워짐, 대기자 1명 |
| 중복 입력 | `test@example.com` 한 번 더 | 대기자 수 그대로 1명 |
| 새로고침 | F5 | 대기자 수가 유지됨 |

2. 저장된 값은 브라우저 개발자 도구 **Application → Local Storage** 에서 확인할 수 있습니다.

✅ **체크포인트**: 위 4가지 테스트가 모두 기대 결과대로 동작한다.

<details>
<summary>🆘 막혔나요? 힌트와 참고 코드</summary>

**힌트**: 중복 방지는 저장 전에 `list.includes(email)` 로 확인합니다. 새로고침 후에도 대기자 수가 유지되려면 `useState` 초기값을 localStorage에서 읽어야 합니다.

```jsx
// src/components/Waitlist.jsx
import { useState } from 'react'
import { content } from '../content.js'

const KEY = 'hankki-waitlist'
const EMAIL_RE = /^[^\s@]+@[^\s@]+\.[^\s@]+$/

function readList() {
  try {
    return JSON.parse(localStorage.getItem(KEY)) ?? []
  } catch {
    return []
  }
}

export default function Waitlist() {
  const t = content.waitlist
  const [email, setEmail] = useState('')
  const [status, setStatus] = useState('idle') // idle | error | done
  const [count, setCount] = useState(() => readList().length)

  function handleSubmit(e) {
    e.preventDefault()
    const value = email.trim()
    if (!EMAIL_RE.test(value)) {
      setStatus('error')
      return
    }
    const list = readList()
    if (!list.includes(value)) {
      list.push(value)
      localStorage.setItem(KEY, JSON.stringify(list))
    }
    setCount(list.length)
    setStatus('done')
    setEmail('')
  }

  return (
    <section id="waitlist" className="section waitlist">
      <h2>{t.title}</h2>
      <p>{t.desc}</p>
      <form onSubmit={handleSubmit} noValidate>
        <input
          type="email"
          value={email}
          onChange={(e) => setEmail(e.target.value)}
          placeholder={t.placeholder}
          aria-label="이메일 주소"
        />
        <button type="submit" className="btn">{t.button}</button>
      </form>
      {status === 'error' && <p className="msg error" role="alert">{t.error}</p>}
      {status === 'done' && <p className="msg ok" role="status">{t.done}</p>}
      <p className="count">이 브라우저에서 등록된 대기자: {count}명</p>
    </section>
  )
}
```

```js
// src/content.js 에 추가
waitlist: {
  title: '오픈 소식을 가장 먼저 받아보세요',
  desc: '이메일을 남겨 주시면 오픈 전 얼리버드 혜택을 안내해 드립니다.',
  placeholder: 'you@example.com',
  button: '등록하기',
  done: '등록되었습니다! 오픈 소식을 가장 먼저 알려 드릴게요.',
  error: '올바른 이메일 주소를 입력해 주세요.',
},
```

```css
/* src/App.css */
.waitlist { text-align: center; }
.waitlist form { display: flex; flex-wrap: wrap; gap: 12px; justify-content: center; margin-top: 24px; }
.waitlist input { width: min(100%, 320px); padding: 14px 18px; border: 1px solid var(--border); border-radius: 999px; font-size: 1rem; }
.msg { margin: 16px 0 0; font-weight: 700; }
.msg.ok { color: #2b8a3e; }
.msg.error { color: #c92a2a; }
.count { margin-top: 12px; color: var(--muted); font-size: 0.9rem; }
```

`App.jsx` 에서는 `import Waitlist from './components/Waitlist.jsx'` 후 `<Waitlist />` 를 푸터 앞에 넣으세요.

</details>

---

## Step 5. GitHub Pages 자동 배포 구성 (8분)

`git push` 한 번으로 사이트가 갱신되도록 **GitHub Actions** 워크플로를 만듭니다.

> 💡 **왜 설정이 필요한가요?** GitHub Pages 주소는 `https://계정.github.io/저장소이름/` 처럼 **하위 경로**를 씁니다. Vite는 `base` 설정을 알아야 CSS/JS 파일 경로를 맞게 만듭니다.

### 5-1. Vite `base` 설정 (2분)

`vite.config.js` 를 아래처럼 수정합니다. 저장소 이름을 코드에 박아 두지 않고, **워크플로가 넣어 주는 환경 변수**를 읽습니다.

```js
import react from '@vitejs/plugin-react'
import { defineConfig } from 'vite'

// GitHub Pages 배포 시 워크플로가 VITE_BASE 를 /저장소이름/ 으로 넣어 줍니다.
export default defineConfig({
  base: process.env.VITE_BASE || '/',
  plugins: [react()],
})
```

로컬 개발(`npm run dev`)에서는 `VITE_BASE` 가 없으므로 기존처럼 `/` 로 동작합니다.

### 5-2. 배포 워크플로 만들기 (3분)

`.github/workflows/deploy.yml` 파일을 만들고 아래 내용을 붙여넣습니다. (Copilot에게 `이 Vite 프로젝트를 GitHub Pages에 배포하는 GitHub Actions 워크플로를 .github/workflows/deploy.yml 에 만들어줘. base 경로는 VITE_BASE 환경 변수로 넘겨줘.` 라고 요청해 비교해 봐도 좋습니다.)

```yaml
name: Deploy to GitHub Pages

on:
  push:
    branches: [main]
  workflow_dispatch:

permissions:
  contents: read
  pages: write
  id-token: write

concurrency:
  group: pages
  cancel-in-progress: true

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 22
          cache: npm
      - run: npm ci
      - run: npm run build
        env:
          VITE_BASE: /${{ github.event.repository.name }}/
      - uses: actions/configure-pages@v5
      - uses: actions/upload-pages-artifact@v3
        with:
          path: dist

  deploy:
    needs: build
    runs-on: ubuntu-latest
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}
    steps:
      - id: deployment
        uses: actions/deploy-pages@v4
```

> 📌 **읽어 보기**: `on.push.branches: [main]` 은 main에 push할 때마다 실행한다는 뜻, `npm ci` 는 `package-lock.json` 대로 정확히 설치, `VITE_BASE` 는 `/my-landing/` 같은 값이 됩니다. Actions 버전은 계속 올라갑니다. 경고가 보이면 [Vite 배포 문서](https://vite.dev/guide/static-deploy.html#github-pages)의 최신 샘플을 참고해 버전을 올리세요.

### 5-3. 배포 전 로컬 점검 (1분)

```bash
VITE_BASE=/my-landing/ npm run build
```

저장소 이름이 `my-landing` 이 아니라면 그 이름으로 바꿔 실행합니다. 오류 없이 끝나면 준비 완료입니다.

### 5-4. Commit & Push (2분)

`package-lock.json` 도 **반드시 함께** 올립니다. (`npm ci` 가 필요로 합니다.)

```bash
git add .
git commit -m "feat: 랜딩 페이지 프로토타입과 Pages 자동 배포"
git push
```

✅ **체크포인트**: push 후 저장소의 **`Actions`** 탭에 `Deploy to GitHub Pages` 실행이 나타난다.

<details>
<summary>🆘 막혔나요? 자주 만나는 문제</summary>

| 증상 | 원인과 해결 |
|---|---|
| `Get Pages site failed` / `Not Found` | Step 0-3 설정 누락. **Settings → Pages → Source → GitHub Actions** 로 바꾸고 Actions 탭에서 `Re-run all jobs` |
| `npm ci` 단계 실패 | `package-lock.json` 이 저장소에 없음. 로컬에서 `npm install` 후 `git add package-lock.json` → commit → push |
| 배포는 됐는데 **빈 화면**, Console에 404 | `base` 설정 문제. `vite.config.js` 의 `base: process.env.VITE_BASE || '/'` 와 워크플로의 `VITE_BASE` 환경 변수 확인 |
| 배포 단계에서 권한 오류 | 워크플로의 `permissions` 블록(`pages: write`, `id-token: write`) 확인 |
| Private 저장소라 Pages 메뉴가 없음 | Free 계정은 Public 저장소가 필요. 저장소 **Settings → General → Danger Zone → Change visibility** |

</details>

---

## Step 6. 배포 확인 & 마무리 (3분)

### 6-1. 배포 결과 확인 (1분)

1. **`Actions`** 탭에서 실행 상태가 ✅ 초록 체크가 될 때까지 기다립니다. (보통 1~2분)
2. 완료되면 **`deploy`** 작업 하단의 **URL**, 또는 **`Settings → Pages`** 에서 사이트 주소를 확인합니다.

```text
https://<내 GitHub 계정>.github.io/my-landing/
```

3. **스마트폰이나 다른 브라우저**에서도 열어 보세요. 내 아이디어가 공개 URL이 되었습니다. 🎉

### 6-2. "자동 배포" 직접 체험 (1분)

Codespaces에서 `src/content.js` 의 히어로 버튼 문구를 바꾸고 push합니다.

```bash
git add .
git commit -m "copy: 히어로 버튼 문구 수정"
git push
```

Actions 탭에서 새 실행이 자동으로 시작되고, 1~2분 뒤 사이트의 문구가 바뀌면 성공입니다.

### 6-3. Codespace 정리 (1분)

<https://github.com/codespaces> 에서 사용한 Codespace의 `···` → **`Stop codespace`** 를 누릅니다.

### 🎉 최종 체크리스트

| 확인 항목 | 완료 |
|---|---|
| Copilot Space로 기획 대화를 하고 `docs/landing-spec.md` 를 만들었다 | ☐ |
| React + Vite 프로토타입이 로컬에서 동작한다 | ☐ |
| 색상 · 문구 · 섹션을 수정했다 | ☐ |
| 대기자 등록 폼이 검증·저장·중복방지 테스트를 통과한다 | ☐ |
| GitHub Actions 배포가 성공했고 공개 URL로 접속된다 | ☐ |
| push하면 사이트가 자동으로 갱신되는 것을 확인했다 | ☐ |

---

## 🧠 회고: 오늘 배운 것

1. **Copilot Space로 코딩 전에 기획부터**: 대화로 만든 명세서(`landing-spec.md`)가 코드 요청의 품질을 높인다.
2. **좋은 프롬프트는 설계도 + 제약**: `#file:` 로 명세서를 주고, 구조(content.js, CSS 변수)를 지정하면 고치기 쉬운 코드가 나온다.
3. **수정하기 쉬운 구조가 속도를 만든다**: 색은 변수, 문구는 데이터로 분리하면 AI 없이도 1분 만에 바꿀 수 있다.
4. **프로토타입의 한계를 아는 것**: localStorage 폼은 서버가 없다. 실제 수집에는 별도 백엔드나 폼 서비스가 필요하다.
5. **자동 배포(CI/CD)**: push만 하면 공개 사이트가 갱신되는 흐름이 작은 실험을 빠르게 반복하게 해 준다.

### 토론 질문

- Copilot이 만든 문구 중 **사실처럼 보이지만 근거 없는 주장**이 있었나요? 어떻게 걸러낼까요?
- 이 랜딩 페이지로 아이디어를 검증한다면 **어떤 숫자**(방문 수, 등록률 등)를 보겠습니까?

### 🚀 확장 과제

- 실제 이메일 수집: Google Forms, Formspree 같은 폼 서비스나 서버리스 함수와 연결하기
- **다크 모드** 토글 추가하기
- 페이지 방문 분석(예: Plausible, Google Analytics) 붙이기
- 커스텀 도메인 연결하기
- Part 1의 TradeLog처럼 **Vitest 테스트**를 추가해 폼 검증 로직 보호하기

---

## 🛠️ 문제 해결 (Troubleshooting)

| 증상 | 해결 방법 |
|---|---|
| `npm create vite` 가 "Operation cancelled" | 비어 있지 않은 폴더에 직접 만들면 취소됩니다. Step 2-1처럼 임시 폴더(`tmp-app`)에 만든 뒤 옮기세요 |
| `EBADENGINE` 또는 Node 버전 오류 | `nvm install 22 && nvm use 22` |
| 개발 서버 알림이 안 뜸 | 하단 `PORTS` 탭에서 5173 포트 확인, 없으면 `npm run dev` 재실행 |
| Copilot Chat 한도 도달 | 각 단계의 **막혔나요?** 참고 코드 사용, 또는 요청을 합쳐 한 번에 질문 |
| 코드를 고쳤는데 화면이 그대로 | 터미널의 dev 서버가 꺼졌는지 확인하고 `npm run dev` 재실행, 브라우저 새로고침 |
| 배포 사이트가 옛날 모습 | Actions가 완료됐는지 확인, 브라우저 강력 새로고침(Ctrl+Shift+R) |

---

## 부록. 참고 자료

- [Vite 정적 배포 가이드 (GitHub Pages)](https://vite.dev/guide/static-deploy.html#github-pages)
- [GitHub Pages 문서](https://docs.github.com/en/pages)
- [GitHub Actions 문서](https://docs.github.com/en/actions)
- [GitHub Codespaces 문서](https://docs.github.com/en/codespaces)
- [Copilot Spaces 문서](https://docs.github.com/en/copilot/using-github-copilot/copilot-spaces)
- [GitHub Copilot 플랜 비교](https://docs.github.com/en/copilot/get-started/plans)

> ⚠️ Copilot 요금제·한도, Vite 템플릿, Actions 버전과 GitHub UI는 자주 바뀝니다. 실습 직전에 한 번 확인하세요.
