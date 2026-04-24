# 🏛️ 부산 AI 시민정책 비서 — 배포 가이드

**박형준 부산시장 공약·시정 정책 Q&A 챗봇**

시민이 묻고, AI가 정리하고, 정책이 답합니다.

---

## 📦 구성 파일

| 파일 | 설명 |
|---|---|
| `busan_ai_assistant.html` | 단일 HTML 앱 (155KB) — 모든 기능 내장 |
| `vercel.json` | Vercel 배포 설정 |
| `supabase_schema.sql` | Supabase DB 스키마 |
| `README.md` | 이 문서 |

---

## 🚀 배포 방법 (3분)

### 옵션 A: Vercel (추천)

1. [Vercel](https://vercel.com) 가입 → GitHub 연동
2. GitHub에 이 파일 3개(`busan_ai_assistant.html`, `vercel.json`, `supabase_schema.sql`)를 올린 리포지토리 생성
3. Vercel에서 "Import Project" → 해당 리포지토리 선택
4. 자동 배포 → `https://your-project.vercel.app` URL 획득

**대안: Vercel CLI로 즉시 배포**
```bash
npm i -g vercel
vercel                   # 로그인 후
vercel deploy --prod     # 이 폴더에서 실행
```

### 옵션 B: Netlify

1. [Netlify Drop](https://app.netlify.com/drop)에 파일 3개 드래그
2. 즉시 URL 생성

### 옵션 C: GitHub Pages

1. 리포지토리 Settings → Pages → main 브랜치 지정
2. `https://USERNAME.github.io/REPO/busan_ai_assistant.html`

---

## 🔐 Supabase 영속 저장 설정 (선택)

시민 의견을 DB에 영구 저장하려면:

### 1. Supabase 프로젝트 생성
[supabase.com](https://supabase.com) 가입 → New Project

### 2. SQL Editor에서 스키마 실행
`supabase_schema.sql` 내용을 복사 → SQL Editor에 붙여넣기 → Run

### 3. 앱 설정
- 배포된 앱 접속 → 우상단 ⚙️ 클릭
- **Supabase URL**: `https://xxxx.supabase.co` (Settings → API에서 확인)
- **Supabase anon key**: 같은 페이지의 `anon public` 키
- 저장 → 시민 의견이 DB에 자동 저장됨

---

## 🤖 AI API 연결 (선택)

DB에 없는 질문도 Claude/ChatGPT로 실시간 답변하려면:

### Claude API (Anthropic)
1. [console.anthropic.com](https://console.anthropic.com) 가입
2. API Keys → Create Key
3. 앱 ⚙️ → "Claude (Anthropic)" 선택 → 키 입력

### OpenAI API
1. [platform.openai.com](https://platform.openai.com) 가입
2. API keys → Create new secret key
3. 앱 ⚙️ → "OpenAI (ChatGPT)" 선택 → 키 입력

**⚠️ 프로덕션 권장사항**:
현재는 브라우저에서 직접 API 호출(개발/테스트용).
실운영 시에는 Vercel Edge Function으로 프록시를 만들어 API 키를 서버에서만 관리하세요.

---

## 🔑 캠프 운영자 접속

앱 상단 **[캠프]** 버튼 → 비밀번호 입력
- 기본 비밀번호: `busan2026`
- **실배포 전 반드시 변경!** → `busan_ai_assistant.html`에서 `ADMIN_PASSWORD` 상수 수정

---

## 📊 DB 구성 (오프라인 풀셋)

- **5대 방향** × **15대 분야** × **155개 세부공약**
- **16개 구·군** × **15개 사업** = **240개 풀셋**
- **10개 대표공약 하이라이트**

출처:
- 박형준 2026 본선 공약 버전1 (260401)
- v3완전판 통합본 240항목 (박형준 캠프 대외비)
- 시정대시민보고회 2026.3.24
- 2026 주요업무계획

---

## 🛠️ 커스터마이징

### 공약/구·군 데이터 업데이트
`busan_ai_assistant.html` 내의 다음 상수를 직접 편집:
- `PLEDGE_VISION` — 도시비전·5대 방향·6대 핵심
- `PLEDGE_CATEGORIES` — 15대 분야 × 세부공약
- `PLEDGE_HIGHLIGHTS` — 대표공약 10건
- `DISTRICT_DATA` — 16개 구·군 사업

### 관리자 비밀번호
```js
const ADMIN_PASSWORD = 'your_secure_password_here';
```

### 디자인 팔레트
```css
:root {
  --navy: #0B1E3F;   /* 기본 네이비 */
  --gold: #C9A249;   /* 포인트 골드 */
  --ice: #EAF1FB;    /* 배경 아이스블루 */
}
```

---

## 📱 모바일 PWA 설치

앱은 PWA로 설치 가능합니다:
- iOS Safari: 공유 → "홈 화면에 추가"
- Android Chrome: 메뉴 → "홈 화면에 추가"

---

## 📝 라이센스

박형준 캠프 내부 사용. 외부 배포 전 캠프 정무실 승인 필요.
