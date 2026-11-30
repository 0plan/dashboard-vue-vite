# vue3-starter-template UI 구조 분석 문서

> 작성일: 2026-11-27
> 프로젝트: dashboard-vue-vite (Vue 3 + Vite + ViteSSG + TypeScript)
> 작업: 라이브러리 업데이트 적용 및 UI 구조 분석 문서화

---

## 1. 프로젝트 개요

| 항목          | 내용                                                    |
| ------------- | ------------------------------------------------------- |
| 프레임워크    | Vue 3.5.46                                              |
| 빌드 도구     | Vite 7.3.8                                              |
| SSR/SSG       | vite-ssg 28.3.0 (정적 사이트 생성)                      |
| 라우터        | vue-router 5.5.3 (자동 라우팅, 파일 기반)               |
| 상태 관리     | Vue Composition API + `useSessionStorage`, Pinia 미사용 |
| UI 프레임워크 | @nuxt/ui 4.13.1 (Headless UI 컴포넌트)                  |
| 스타일링      | Tailwind CSS 4.3.5 + CSS 커스텀 프로퍼티                |
| 아이콘        | lucide-vue-next 0.575.0                                 |
| 국제화        | vue-i18n 11.4.24 + @intlify/unplugin-vue-i18n           |
| 진행 표시     | nprogress 0.2.0                                         |
| 유틸리티      | @vueuse/core 14.3.0                                     |
| PWA           | vite-plugin-pwa 1.3.0 (Workbox, 서비스 워커)            |
| 테스트        | Vitest 4.1.12 + jsdom                                   |
| 린트          | ESLint 10.15.0 + @antfu/eslint-config 7.7.3             |
| 타입 체크     | vue-tsc 3.3.14                                          |

---

## 2. 디렉토리 구조 (src/)

```
src/
├── App.vue                      # 루트 컴포넌트 (UApp 래퍼, RouterView)
├── main.ts                      # ViteSSG 앱 생성, 모듈 설치, @nuxt/ui 플러그인
├── types.ts                     # 전역 타입 정의 (UserModule 등)
├── shims.d.ts                   # 모듈 선언
├── auto-imports.d.ts            # 자동 임포트 타입 (unplugin-auto-import)
├── components.d.ts              # 컴포넌트 자동 임포트 타입
├── route-map.d.ts               # vue-router 자동 라우트 타입
│
├── components/                  # 전역 등록/자동 임포트 컴포넌트
│   ├── AdminOverview.vue        # 대시보드 헤더 개요 (사이트명, 작업 큐)
│   ├── ConsoleIcon.vue          # 사이드바 아이콘 컴포넌트
│   ├── ConsoleLayout.vue        # 관리 콘솔 레이아웃 (레일 + 드로어)
│   ├── ConsoleTree.vue          # 콘솔 메뉴 트리 (사이드바/드로어 공용)
│   ├── DailyTable.vue           # 일일 트래픽 테이블
│   ├── ManagementPanel.vue      # 관리 패널
│   ├── ReportNav.vue            # 리포트 내비게이션 (01/02/03 앵커)
│   ├── ReportValue.vue          # 리포트 값 표시 (스켈레톤 포함)
│   └── TrafficTrend.vue         # 트래픽 추세 SVG 차트 (키보드/포인터 접근성)
│
├── composables/                 # 컴포저블 (자동 임포트)
│   └── dark.ts                  # 다크 모드 토글 (useDark, localStorage)
│
├── console/                     # 관리 콘솔 도메인
│   ├── menu.ts                  # 관리 메뉴 정의 (members/sales/site 그룹)
│   ├── workspace.ts             # 워크스페이스 상태 (siteSettings, workQueue)
│   ├── browser-workspace.ts     # 브라우저 워크스페이스 읽기 (readWorkspace)
│   ├── Management.vue           # 관리 페이지 콘텐츠 (라우트 삽입용)
│   └── sample.json              # 샘플 데이터
│
├── data/                        # 정적 데이터
│   ├── traffic.json             # 트래픽 샘플 데이터
│   └── traffic.ts               # 트래픽 리포트 생성 로직 (getTrafficReport)
│
├── layouts/                     # 페이지 레이아웃
│   └── traffic.vue              # 기본 레이아웃 (헤더/메인/푸터, 테마 CSS 변수)
│
├── modules/                     # 앱 초기화 모듈 (main.ts에서 import.meta.glob로 설치)
│   ├── demo-session.ts          # 데모 세션 (signInDemo, signOutDemo, demoEmail/Password)
│   ├── i18n.ts                  # i18n 인스턴스 설정 (preferredLanguage 등)
│   ├── nprogress.ts             # 진행 표시줄 모듈
│   └── pwa.ts                   # PWA 등록 모듈
│
├── pages/                       # 파일 기반 라우팅 (auto-routes)
│   ├── dashboard.vue            # 대시보드 (트래픽 리포트, 차트, 테이블)
│   ├── login.vue                # 로그인 (데모 인증, UInput, UButton)
│   └── [...all].vue             # 404 Not Found
│
├── styles/                      # 전역 스타일
│   ├── index.css                # Tailwind 베이스, 전역 변수
│   ├── dashboard.css            # 대시보드 전용 스타일
│   ├── console.css              # 콘솔 레이아웃 스타일
│   └── report.css               # 리포트 섹션 스타일
│
└── locales/                     # i18n 로케일 파일 (en, ko)
```

---

## 3. 라우팅 구조

### 3.1 공개 라우트 (pages/ 자동 발견)

| 경로         | 컴포넌트                | 이름        | 설명                                     |
| ------------ | ----------------------- | ----------- | ---------------------------------------- |
| `/`          | redirect → `/dashboard` | —           | 루트 리다이렉트                          |
| `/dashboard` | `pages/dashboard.vue`   | `dashboard` | 트래픽 대시보드 (기본 레이아웃: traffic) |
| `/login`     | `pages/login.vue`       | `login`     | 데모 로그인 폼                           |
| `/*`         | `pages/[...all].vue`    | `not-found` | 404 Not Found                            |

### 3.2 관리 콘솔 라우트 (vite.config.ts에서 동적 삽입)

`vite-plugin-vue-router`의 `beforeWriteFiles` 훅을 통해 `src/console/menu.ts`의 `managementPages`가 자동으로 `/manage/*` 경로에 삽입됩니다. 모두 `src/console/Management.vue` 컴포넌트를 사용하며, 레이아웃은 `ConsoleLayout`입니다.

| 그룹    | 키            | 경로                            | 설명        |
| ------- | ------------- | ------------------------------- | ----------- |
| members | directory     | `/manage/members/list`          | 회원 목록   |
| members | registrations | `/manage/members/registrations` | 회원 등록   |
| sales   | orders        | `/manage/sales/orders`          | 주문 목록   |
| sales   | revenue       | `/manage/sales/summary`         | 매출 요약   |
| site    | settings      | `/manage/site/settings`         | 사이트 설정 |
| site    | notices       | `/manage/site/notices`          | 공지사항    |

---

## 4. 레이아웃 시스템

### 4.1 `traffic` 레이아웃 (`src/layouts/traffic.vue`)

기본 레이아웃으로, 다음 영역으로 구성됩니다:

- **Header** (`traffic-header`): 브랜드 링크, 테마 토글 (Sun/Moon), 언어 토글 (Globe), 로그아웃 (LogOut)
- **Main** (`traffic-main`): `demoSignedIn && consolePage`일 때 `ConsoleLayout` + `RouterView`, 그렇지 않으면 `RouterView`만 렌더링
- **Footer** (`traffic-footer`): 앱 이름, GitHub 링크

테마는 CSS 커스텀 프로퍼티(`--primary`, `--card`, `--border` 등)로 정의되며, 라이트/다크 모드에 따라 값이 변경됩니다.

### 4.2 `ConsoleLayout` (`src/components/ConsoleLayout.vue`)

관리 콘솔 전용 레이아웃:

- **Sidebar (레일)**: `<details>` 기반 접기/펼치기, `localStorage`('console.sidebar')로 상태 persistence
- **Shortcuts**: 홈 바로가기 + 메뉴 그룹별 바로가기 링크
- **Breadcrumb**: 콘솔 그룹명과 현재 페이지명 표시
- **Mobile Drawer**: Popover API(`popover="auto"`) 기반 모바일 메뉴, `ConsoleTree` 재사용
- **ConsoleTree**: 현재 경로에 따라 활성 항목 하이라이트

---

## 5. 컴포넌트 계층도

```
App (UApp)
└── RouterView
    ├─ LoginPage (로그인)
    │   ├─ UInput (email)
    │   ├─ UInput (password)
    │   └─ UButton (제출)
    │
    ├─ DashboardPage (대시보드)
    │   ├─ AdminOverview (사이트명, 작업 큐 링크)
    │   ├─ ReportNav (앵커 네비게이션: 01/02/03)
    │   ├─ TrafficMetrics (총합, 평균, 피크)
    │   │   └─ ReportValue (값 표시 / 스켈레톤)
    │   ├─ TrafficTrend (SVG 라인 차트)
    │   │   └─ trend-tooltip (활성 포인트 툴팁)
    │   ├─ DeviceDonut (모바일/데스크톱 도넛 차트, SVG)
    │   └─ DailyTable (일별 트래픽 테이블)
    │       └─ ReportValue (셀 값)
    │
    └─ ConsoleLayout (관리 콘솔)
        ├─ Sidebar (레일 + ConsoleTree + 쇼트컷)
        ├─ Breadcrumb
        └─ Drawer (모바일 메뉴, ConsoleTree 재사용)
            └─ RouterView (Management.vue)
```

---

## 6. 상태 관리 및 데이터 플로우

### 6.1 데모 세션 (`src/modules/demo-session.ts`)

- `demoEmail`, `demoPassword`: 하드코딩된 데모 계정
- `demoSignedIn`: 로그인 상태 computed/ref
- `signInDemo(email, password)`: 인증 시도 (성공 시 true)
- `signOutDemo()`: 로그아웃
- 로그인 성공 시 `/dashboard`로 리다이렉트

### 6.2 다크 모드 (`src/composables/dark.ts`)

- `@vueuse/core`의 `useDark` 사용
- `localStorage` persistence
- `App.vue`에서 `useHead`로 `htmlAttrs.lang` 동적 바인딩

### 6.3 트래픽 데이터 (`src/data/traffic.ts` + `traffic.json`)

- `getTrafficReport(days)`: 7일 또는 30일 단위 일별 트래픽 리포트 생성
- `daily[]`: 날짜별 방문수 (mobile, desktop, visits)
- 집계값: `total`, `average`, `peak`, `mobileShare`
- `DashboardPage`에서 `onMounted`로 동적 import, 에러 시 재시도 링크 노출

### 6.4 i18n (`src/modules/i18n.ts` + `locales/`)

- `vue-i18n` Composition API 모드 (`fullInstall: true`)
- 로케일: `en`, `ko`
- `preferredLanguage`: 사용자 언어 선호도 (토글 가능)
- `useI18n()`의 `t()` 함수로 템플릿에서 번역 키 참조 (예: `t('common.appName')`)

---

## 7. 스타일링 시스템

### 7.1 Tailwind CSS v4

- `src/styles/index.css`: Tailwind 베이스 디렉티브 (`@import "tailwindcss"`)
- `autoprefixer` 10.7.0: 벤더 접두어 자동 추가

### 7.2 CSS 커스텀 프로퍼티 (테마 토큰)

`traffic.vue` 레이아웃에서 정의:

| 토큰           | 라이트    | 다크      | 용도         |
| -------------- | --------- | --------- | ------------ |
| `--background` | `#f7f7f7` | `#191919` | 배경         |
| `--foreground` | `#242424` | `#e8e8e8` | 텍스트       |
| `--card`       | `#fff`    | `#242424` | 카드/표면    |
| `--primary`    | `#404040` | `#ccc`    | primary 액션 |
| `--border`     | `#d6d6d6` | `#494949` | 테두리       |
| `--muted`      | `#ededed` | `#303030` | 음영         |

`--ui-*` 토큰은 `@nuxt/ui` 컴포넌트 테마와 연동.

### 7.3 @nuxt/ui 테마 커스텀

`vite.config.ts`에서 `ui.theme.defaultVariants.color = 'neutral'` 설정, 버튼/입력 최소 크기 오버라이드:

```js
// vite.config.ts
export default {
  ui: {
    button: { slots: { base: 'min-h-11 min-w-11 justify-center' } },
    input: { slots: { base: 'min-h-11' } },
  },
}
```

---

## 8. PWA 설정

`vite-plugin-pwa` + `vite-ssg-sitemap`:

- `registerType: 'autoUpdate'`
- `navigateFallback: null` (SSG 정적 라우트 사용)
- 런타임 캐싱: `/assets/locales/*.js` → CacheFirst, 캐시명 `vueforge-locales`, 최대 24개 항목
- 매니페스트: `Web Traffic Dashboard`, 아이콘 192×192 / 512×512 (maskable 포함)
- 빌드 시 PWA 서비스 워커 자동 생성 (`dist/sw.js`, `dist/workbox-*.js`)

---

## 9. 라이브러리 업데이트 적용 내역

`pnpm up` 실행 결과 (2026-11-27):

### dependencies

| 패키지     | 이전 버전 | 업데이트 후 |
| ---------- | --------- | ----------- |
| vue-i18n   | 11.4.23   | 11.4.24     |
| vue-router | 5.1.0     | 5.5.3       |

### devDependencies

| 패키지                   | 이전 버전 | 업데이트 후 |
| ------------------------ | --------- | ----------- |
| @types/node              | 25.9.4    | 25.9.12     |
| @vitejs/plugin-vue       | 6.0.7     | 6.0.11      |
| @vue-macros/volar        | 3.1.2     | 3.1.4       |
| @vue/test-utils          | 2.4.11    | 2.6.0       |
| autoprefixer             | 10.5.2    | 10.7.0      |
| eslint                   | 10.6.0    | 10.15.0     |
| https-localhost          | 4.7.1     | 4.7.2       |
| rollup                   | 4.62.2    | 4.68.8      |
| simple-git-hooks         | 2.13.1    | 2.14.0      |
| taze                     | 19.14.1   | 19.17.2     |
| vite-plugin-vue-devtools | 8.1.5     | 8.2.1       |
| vite-plugin-webfont-dl   | 3.12.0    | 3.14.1      |
| vue-tsc                  | 3.3.6     | 3.3.14      |

### 검증 결과

- `pnpm typecheck`: ✅ 통과 (vue-tsc --noEmit, 에러 없음)
- `pnpm build`: ✅ 통과 (ViteSSG 정적 빌드, PWA 서비스 워커 생성 완료)

---

## 10. 접근성 고려사항

- `TrafficTrend.vue`: SVG 차트에 `role="slider"`, `aria-valuemin/max/now`, 키보드 네비게이션 (좌우/홈/엔드/ESC)
- `ReportNav.vue`: `<nav aria-label>`, 앵커 링크 (`#overview`, `#charts`, `#daily`)
- `DailyTable.vue`: `<table>` + `<th scope="col">`, `<th scope="row">`, `<time datetime>`
- `ConsoleLayout.vue`: `<details>/<summary>` 기반 접기, `sr-only` 스크린 리더 전용 텍스트
- `login.vue`: `aria-invalid`, `aria-describedby`로 에러 상태 연결

---

## 11. 향후 개선 제안

1. **Pinia 도입 고려**: 현재 데모 세션 상태가 모듈 기반으로 분산되어 있음. 앱 규모가 커지면 Pinia로 중앙화 검토.
2. **컴포넌트 테스트**: `TrafficTrend`, `DailyTable` 등 주요 컴포넌트에 Vitest + Vue Test Utils 단위 테스트 추가.
3. **레이어 분리**: `pages/`와 `console/` 사이의 관심사 분리 강화 (예: 관리 콘솔 전용 스토어).
4. **타입 안전성**: `traffic.ts`의 반환 타입에 명시적 인터페이스 적용 (현재 `shallowRef<typeof TrafficSource>` 사용).

---
