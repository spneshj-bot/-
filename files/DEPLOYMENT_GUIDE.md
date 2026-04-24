# 🚀 부산 AI 시민정책 비서 — 실전 배포 가이드

배포부터 운영까지 **30분 내 완료 가능**한 실전 가이드입니다.

---

## 📌 목차

1. [배포 전 체크리스트](#1-배포-전-체크리스트)
2. [Vercel CLI 배포 (추천·5분)](#2-vercel-cli-배포-추천5분)
3. [GitHub 연동 배포 (자동화·10분)](#3-github-연동-배포-자동화10분)
4. [Netlify / GitHub Pages 대안](#4-netlify--github-pages-대안)
5. [커스텀 도메인 연결](#5-커스텀-도메인-연결)
6. [Supabase 영속 저장 활성화](#6-supabase-영속-저장-활성화)
7. [Claude API 서버 프록시 (보안 강화)](#7-claude-api-서버-프록시-보안-강화)
8. [배포 후 QA 체크리스트 (20개)](#8-배포-후-qa-체크리스트)
9. [트러블슈팅](#9-트러블슈팅)

---

## 1. 배포 전 체크리스트

배포 버튼 누르기 **직전** 반드시 확인:

### 🔐 보안
- [ ] `busan_ai_assistant.html` 내 `ADMIN_PASSWORD = 'busan2026'` → **강력한 비밀번호로 교체**
  ```js
  const ADMIN_PASSWORD = 'b2026_park_hj_zxy4K9';  // 예시
  ```
- [ ] API 키는 코드에 하드코딩 **절대 금지** (배포 후 앱 ⚙️ 설정에서 입력)
- [ ] 문의 이메일 `camp@example.com` → 실제 주소로 교체 (푸터 `📮 문의` 링크)

### 📋 콘텐츠
- [ ] 공약 DB 내용 최신화 확인 (`PLEDGE_HIGHLIGHTS`·`PLEDGE_CATEGORIES`)
- [ ] 구·군 DB 오탈자·날짜 확인
- [ ] 대표공약 10건 팩트 체크

### 🔍 법률·규정
- [ ] 선거법 검토 (캠프 법률팀)
- [ ] 개인정보처리방침 링크 준비
- [ ] 공약 출처 표기 정확성

---

## 2. Vercel CLI 배포 (추천·5분)

### 준비
Node.js 18+ 설치 필요.

```bash
node --version   # v18.0.0 이상 확인
```

### Step 1 · Vercel CLI 설치

```bash
npm i -g vercel
```

### Step 2 · 배포 폴더 준비

```bash
# 빈 폴더 만들고
mkdir busan-ai-assistant
cd busan-ai-assistant

# 이 3개 파일을 복사해 넣는다
#   busan_ai_assistant.html
#   vercel.json
#   (선택) supabase_schema.sql
```

### Step 3 · 첫 배포 (프리뷰)

```bash
vercel
```

다음 질문이 나옵니다:

```
? Set up and deploy "busan-ai-assistant"? (Y/n) y
? Which scope should contain your project? Personal Account
? Link to existing project? (y/N) n
? What's your project's name? busan-ai
? In which directory is your code located? ./
```

약 30초 후 프리뷰 URL 생성:
```
✅ Production: https://busan-ai-xxxxx.vercel.app
```

### Step 4 · 프로덕션 배포

```bash
vercel --prod
```

최종 URL 획득:
```
✅ Production: https://busan-ai.vercel.app
```

브라우저에서 접속 → 앱 정상 작동 확인 → 끝!

---

## 3. GitHub 연동 배포 (자동화·10분)

코드 변경을 푸시하면 **자동으로 재배포**되는 방식.

### Step 1 · GitHub 리포지토리 생성

```bash
cd busan-ai-assistant
git init
git add .
git commit -m "Initial deployment"

# GitHub에서 비공개 리포지토리 생성 후
git remote add origin https://github.com/yourname/busan-ai.git
git branch -M main
git push -u origin main
```

### Step 2 · Vercel 프로젝트 Import

1. [vercel.com/new](https://vercel.com/new) 접속
2. "Import Git Repository" → GitHub 계정 연결
3. `busan-ai` 리포지토리 선택
4. **설정 그대로** `Deploy` 클릭

### Step 3 · 자동 배포 확인

이후 `git push`할 때마다:
- `main` 브랜치 → 프로덕션 자동 배포
- 기타 브랜치 → 프리뷰 배포 (PR마다 고유 URL)

---

## 4. Netlify / GitHub Pages 대안

### Netlify Drop (가장 빠름·1분)

1. [app.netlify.com/drop](https://app.netlify.com/drop) 접속
2. 파일 3개(html, vercel.json, sql) **통째로 드래그**
3. 즉시 URL 발급 — `https://random-name.netlify.app`

※ Netlify는 `vercel.json`을 무시하므로 URL 리라이팅 기능 없음.
설정 파일이 필요하면 `netlify.toml`을 추가로 작성:

```toml
[[redirects]]
  from = "/"
  to = "/busan_ai_assistant.html"
  status = 200

[[redirects]]
  from = "/admin"
  to = "/busan_ai_assistant.html?admin=1"
  status = 200
```

### GitHub Pages

1. GitHub 리포지토리 `Settings` → `Pages`
2. Source: `main` 브랜치 / root
3. Save → 약 1~2분 후 `https://username.github.io/busan-ai/` 생성

※ URL이 `busan_ai_assistant.html`로 끝나게 됨.
깔끔한 URL을 원하면 `index.html`로 파일명 변경 권장.

---

## 5. 커스텀 도메인 연결

캠프 도메인 `busan-ai.or.kr` 같은 형태로 배포:

### Vercel

1. 프로젝트 대시보드 → `Settings` → `Domains`
2. `Add` → `busan-ai.or.kr` 입력
3. Vercel이 안내하는 DNS 레코드 설정:
   ```
   타입    이름    값
   A       @       76.76.21.21
   CNAME   www     cname.vercel-dns.com
   ```
4. 도메인 업체(가비아·후이즈 등) 관리페이지에서 DNS 수정
5. 5~30분 후 자동 활성화, SSL 인증서도 자동 발급

### Netlify

비슷한 과정. `Site settings` → `Domain management` → `Add custom domain`

---

## 6. Supabase 영속 저장 활성화

### Step 1 · Supabase 프로젝트 생성

1. [supabase.com](https://supabase.com) 가입 (무료)
2. `New Project`
3. Region은 `Northeast Asia (Seoul)` 선택 → 속도 최적

### Step 2 · 스키마 실행

1. 좌측 메뉴 `SQL Editor`
2. `+ New query`
3. `supabase_schema.sql` 파일 내용 전체 복사 → 붙여넣기
4. `Run` 클릭 → ✅ Success

### Step 3 · API 키 확인

`Settings` → `API` 페이지에서:
- **Project URL**: `https://xxxxxxxx.supabase.co`
- **anon / public key**: `eyJhbGc...` (공개 가능한 키)

### Step 4 · 앱에 연결

배포된 앱 접속 → 우상단 ⚙️ → 하단 `☁️ Supabase 영속 저장` 섹션에 입력:
- Supabase URL
- Supabase anon key

저장 후 시민 의견을 입력하면 Supabase Dashboard → `Table Editor` → `citizen_inputs`에서 확인 가능.

### ⚠️ 프로덕션 보안 강화

기본 스키마의 RLS 정책은 데모용입니다. 실운영 시:

```sql
-- 익명 업데이트 정책 제거 (데모용이라 위험)
DROP POLICY IF EXISTS "anon can update status (demo only)" ON citizen_inputs;

-- 캠프 관리자만 수정 가능하도록 새 정책
CREATE POLICY "service role can update" ON citizen_inputs
  FOR UPDATE TO service_role USING (true) WITH CHECK (true);
```

앱에서 관리자 기능을 쓰려면 `service_role` 키를 **서버 사이드**에서만 사용하도록 Vercel Edge Function 별도 구현 필요.

---

## 7. Claude API 서버 프록시 (보안 강화)

**⚠️ 현재 구조의 취약점**: API 키가 브라우저에 저장되어 유출 가능.
실운영을 위해 서버 프록시를 만드는 게 안전합니다.

### Step 1 · API 폴더 생성

```bash
busan-ai-assistant/
├── busan_ai_assistant.html
├── vercel.json
└── api/
    └── chat.js           ← 서버 프록시
```

### Step 2 · Edge Function 작성

`api/chat.js`:

```javascript
export const config = { runtime: 'edge' };

export default async function handler(request) {
  if (request.method !== 'POST') {
    return new Response('Method Not Allowed', { status: 405 });
  }

  const { message, context } = await request.json();

  const response = await fetch('https://api.anthropic.com/v1/messages', {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
      'x-api-key': process.env.ANTHROPIC_API_KEY,  // 환경변수에서
      'anthropic-version': '2023-06-01'
    },
    body: JSON.stringify({
      model: 'claude-sonnet-4-20250514',
      max_tokens: 800,
      temperature: 0.3,
      system: `당신은 부산 AI 시민정책 비서입니다. ${context}`,
      messages: [{ role: 'user', content: message }]
    })
  });

  const data = await response.json();
  return new Response(JSON.stringify({
    answer: data.content?.[0]?.text || '답변 생성 실패'
  }), {
    headers: { 'Content-Type': 'application/json' }
  });
}
```

### Step 3 · 환경변수 설정

Vercel 프로젝트 대시보드 → `Settings` → `Environment Variables`:

```
ANTHROPIC_API_KEY = sk-ant-api03-xxxxxxxxxx
```

`Save` 후 재배포.

### Step 4 · 앱에서 호출 URL 변경

`busan_ai_assistant.html`의 `callClaudeAPI` 함수를 프록시 경유로 변경:

```javascript
async function callClaudeAPI(userMessage, contextData) {
  try {
    const response = await fetch('/api/chat', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({
        message: userMessage,
        context: contextData
      })
    });
    const data = await response.json();
    return data.answer;
  } catch (e) {
    return '⚠️ 서버 오류: ' + e.message;
  }
}
```

이제 API 키는 서버에만 존재하고 브라우저에는 노출되지 않습니다.

---

## 8. 배포 후 QA 체크리스트

### 🌐 접근성 (5개)
- [ ] 배포 URL이 HTTPS로 작동하는가?
- [ ] 모바일 Safari (iOS)에서 정상 표시?
- [ ] 모바일 Chrome (Android)에서 정상 표시?
- [ ] PC Chrome / Firefox / Edge 모두 동작?
- [ ] 느린 3G에서 3초 내 첫 화면 로딩?

### 💬 챗봇 기능 (7개)
- [ ] 초기 환영 메시지 정상 표시?
- [ ] 추천 질문 카드 3개 클릭 시 질문 자동 입력?
- [ ] "다른 질문 예시 보기" 토글 동작?
- [ ] 질문 입력 후 답변 0.6~1초 내 표시?
- [ ] 구·군명 포함 질문 → 3단 블록 렌더링?
- [ ] 공약명 포함 질문 → 대표공약 카드 표시?
- [ ] 답변 카드 등장 시 스태거 애니메이션 부드럽게?

### 🎨 UI/UX (4개)
- [ ] 다크모드 토글 🌙 ↔ ☀️ 정상 전환?
- [ ] 시스템 다크모드 자동 감지?
- [ ] 음성 입력 🎤 버튼 마이크 권한 요청 → 한국어 인식?
- [ ] 푸터 링크 모두 작동?

### 📱 PWA (2개)
- [ ] iOS Safari → 공유 → "홈 화면에 추가" 가능?
- [ ] Android Chrome → "앱 설치" 배너 표시?

### 🔐 관리자 (2개)
- [ ] `?admin=1` URL 또는 `Ctrl+Shift+A`로 캠프 모드 진입?
- [ ] 비밀번호 정확히 일치해야 진입?

---

## 9. 트러블슈팅

### ❌ "Failed to fetch" 오류 (Claude API)
**원인**: CORS 차단 또는 API 키 오류
**해결**:
- 브라우저 개발자 도구 → Console에서 정확한 오류 확인
- API 키가 `sk-ant-`로 시작하는지 확인
- 서버 프록시 방식(섹션 7) 사용 권장

### ❌ 다크모드가 자동으로 안 바뀜
**원인**: 시스템 다크모드 감지가 안 되는 구형 브라우저
**해결**: 헤더 🌙 버튼으로 수동 전환 가능

### ❌ 음성 입력이 안 됨
**원인**:
- HTTPS가 아닌 환경 (Web Speech API는 HTTPS 필수)
- 브라우저가 Web Speech API 미지원 (예: iOS Firefox)
**해결**:
- 반드시 HTTPS 배포 환경에서 테스트
- iOS Safari, Android Chrome, PC Chrome에서만 작동

### ❌ Supabase 저장이 안 됨
**원인**: RLS 정책, anon 키 오류, CORS
**해결**:
- Supabase Dashboard → SQL Editor에서:
  ```sql
  SELECT * FROM citizen_inputs LIMIT 5;
  ```
  로 테이블 존재 확인
- API 키가 `anon public` 키인지 확인 (service_role 아님)
- Network 탭에서 정확한 에러 메시지 확인

### ❌ 글꼴이 깨지거나 기본 폰트로 보임
**원인**: Google Fonts 로딩 실패 (CSP 또는 네트워크 이슈)
**해결**:
- 개발자 도구 Network 탭에서 `fonts.googleapis.com` 요청 상태 확인
- 필요 시 `font-display: swap` 명시 (이미 적용됨)

---

## 📞 배포 관련 연락처

- 기술 지원: 캠프 기술팀
- 콘텐츠 수정: 정책팀
- 법률 검토: 법률팀

---

## 📊 최종 체크: 성공한 배포의 모습

✅ `https://busan-ai.or.kr`에 접속하면 즉시 로딩  
✅ 첫 화면에서 "155개 공약 · 240개 구·군 사업 · 24시간 답변" 표시  
✅ "청년 1억" 검색 시 대표공약 카드 등장  
✅ "해운대구" 검색 시 3단 블록(완료/진행/계획) 렌더링  
✅ 🌙 버튼으로 다크모드 전환 작동  
✅ 🎤 버튼으로 음성 입력 가능 (HTTPS에서)  
✅ Vercel Analytics에서 방문자 통계 확인  

**배포 완료. 시민과의 소통 창구가 열렸습니다.** 🎉
