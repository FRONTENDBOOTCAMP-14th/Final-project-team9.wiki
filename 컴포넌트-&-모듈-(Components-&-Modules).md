# Components & Modules 

> 본 문서는 **프로젝트 컨벤션**(파일/네이밍, TS, Tailwind, Zustand, Prettier)에 맞춘 **컴포넌트·모듈 최소 사양서**입니다.  
> 각 항목은 **Purpose · Variants · Props(핵심) · A11y(한 줄) · Usage(한 줄)**만 기술합니다.  

---

## 0) 공통 원칙

- **파일/폴더 네이밍**: 폴더/일반파일 `kebab-case`, **컴포넌트 파일만 `PascalCase.tsx`** (예: `components/common/Button.tsx`).
- **클래스 네이밍**: BEM 대신 `clsx + tailwind-merge`, Tailwind 유틸 우선.
- **TypeScript**: `interface` 우선, `any` 금지, 매개변수/반환 타입 명시.
- **Zustand**: 파일 `*-store.ts`, 훅 `useXxxStore`, state/actions 분리.
- **A11y**: 키보드 기본 동작(Enter/Space/ESC/Tab)과 aria 속성 한 줄로 명시.

---

## 1) 페이지별 구성(요약)

### Home

- **Header**(전역 네비), **Link**(섹션 이동), **Button**(TOP)

### Project List

- **SearchBar**: `Input.Text` + `Dropdown[]` + `TagGroup` + `Button(검색/초기화)`
- **ProjectCard** 목록

### Project Registration

- **Form**: `Input.Text/Area`, `Dropdown`, `PositionSelector`, `Calendar`, `StackPicker(검색→Tag)`
- **Button**(등록/확인)

### My Page

- **TabNav**(나의/관심/지원/종료) + **ProjectCard** 재사용
- **Modal.Form**(프로필 편집), **EmptyState**

### Auth (Sign Up/Sign In/Find ID/Find PW)

- **AuthForm**(ID/Email 인증, PW, 프로필 등), **Button(cta)**, **Link**

> 규칙: “검색·필터·태그”는 언제나 **SearchBar 패턴**을 사용.

---

## 2) 공통 컴포넌트

### 2.1 Button (`components/common/Button.tsx`)

- **Purpose**: 명확한 액션 트리거
- **Variants**: `primary | secondary | ghost | danger | icon | cta`
- **Props(핵심)**

  ```ts
  export interface ButtonProps {
    variant?: 'primary'|'secondary'|'ghost'|'danger'|'icon'|'cta'
    size?: 'sm'|'md'|'lg'
    disabled?: boolean
    loading?: boolean
    onClick?: (e: React.MouseEvent<HTMLButtonElement>) => void
  }
  ```
- **A11y**: Enter/Space 동작, `aria-disabled` 반영
- **Usage**: 폼 제출 외엔 `type='button'` 명시

### 2.2 Tag (`components/common/Tag.tsx`)

> **Tag는 Button이 아닌 독립 컴포넌트**: 상태 라벨 + 경량 상호작용(선택/삭제) 중심. 디자인 토큰은 Button과 공유하되 API/의미는 분리.

- **Purpose**: 선택/필터 상태를 라벨로 표시, 선택 토글/삭제
- **Variants**: `default | selectable | filter | skill`
- **Props(핵심)**

  ```ts
  export interface TagProps {
    label: string
    selected?: boolean
    onToggle?: (next: boolean) => void
    onRemove?: () => void
  }
  ```
- **A11y**: 삭제 버튼에 `aria-label='태그 삭제: {label}'`
- **Usage**: 항상 **TagGroup**으로 묶어 정렬/줄바꿈/일괄삭제 제공. 삭제 버튼은 Button 컴포넌트의 icon variant를 사용.  

### 2.3 TagGroup (`components/common/TagGroup.tsx`)

- **Purpose**: 여러 Tag의 렌더/정렬/삭제/초기화 관리
- **Props(핵심)**

  ```ts
  export interface TagItem { id: string; label: string }
  export interface TagGroupProps {
    items: TagItem[]
    onRemove?: (id: string) => void
    onClearAll?: () => void
    wrap?: boolean
  }
  ```
- **A11y**: 리스트 역할(`list`/`listitem`) 선택 적용
- **Usage**: SearchBar에서 선택 필터를 시각화

### 2.4 Link (`components/common/Link.tsx`)

- **Purpose**: 라우팅/내비게이션
- **Variants**: `nav | inline | muted`
- **Props(핵심)**: `href`, `aria-current?`
- **A11y**: 활성 페이지에 `aria-current='page'`
- **Usage**: 헤더/푸터/본문 링크에 통일 적용

### 2.5 Modal (`components/common/Modal.tsx`)

- **Purpose**: 컨텍스트 유지형 대화상자
- **Props(핵심)**

  ```ts
  export interface ModalProps {
    open: boolean
    onOpenChange: (open: boolean) => void
    titleId?: string
    descriptionId?: string
  }
  ```
- **A11y**: `role='dialog'` `aria-modal='true'`, 포커스 트랩/ESC 닫기
- **Usage**: 폼/확인/경고 등 공용 모달로 재사용

### 2.6 Input Family (`components/common/input/*`)

- **Purpose**: 텍스트/비밀번호/텍스트에어리어/드롭다운/캘린더/StackPicker
- **Props(핵심)**: `name`, `value`, `onChange`, `error?`, `disabled?`, `required?`
- **A11y**: `id-for/aria-describedby`로 레이블/에러 연결
- **Usage**: zod 유효성 결과를 동일 포맷으로 표시

### 2.7 SearchBar (`components/common/SearchBar.tsx`)

- **Purpose**: 검색+필터+태그를 일관 패턴으로 제공
- **Slots**: `SearchInput`, `FilterDropdowns[]`, `SelectedTags(TagGroup)`, `Actions(Button)`
- **상호작용 3규칙**

  1. 드롭다운 선택 → TagGroup에 추가
  2. Tag 삭제 → 필터 상태에서 제거
  3. 초기화 클릭 → 검색어/필터/태그 전체 리셋
- **A11y**: Tab 순서 보장, 컨트롤 간 레이블 연결
- **Usage**: Project List에서 기본 적용

### 2.8 ProjectCard (`components/common/ProjectCard.tsx`)

- **Purpose**: 프로젝트 요약/이동/찜
- **Props(핵심)**

  ```ts
  export interface ProjectCardProps {
    title: string
    domain: string
    positions: { role: string; count: number }[]
    term: string
    stacks: string[]
    due: string
    liked?: boolean
    onLikeToggle?: (next: boolean) => void
    onClick?: () => void
  }
  ```
- **A11y**: 카드 전체 클릭 + 내부 좋아요 버튼 포커스 분리
- **Usage**: 목록/마이페이지 공용

### 2.9 Header / Footer / TabNav / EmptyState

- **Header**: 로고/전역 네비/사용자 메뉴(선택)
- **Footer**: 저작권/보조 링크
- **TabNav**: 좌우 화살표 키 이동, `aria-controls`로 패널 연결
- **EmptyState**: 아이콘/카피/보조 버튼

---

## 3) 상태 모듈 (Zustand)

### 3.1 useAuthStore (`store/auth-store.ts`)

```ts
export interface User { id: string; email: string; nickname?: string; role?: string }
export interface AuthState {
  user: User | null
  isLoading: boolean
  signIn: (email: string, pw: string) => Promise<void>
  signOut: () => Promise<void>
}
```

### 3.2 useFilterStore (`store/filter-store.ts`)

```ts
export interface FilterState {
  keyword: string
  filters: { job?: string[]; period?: string[]; field?: string[]; domain?: string[] }
  sort: 'latest' | 'deadline' | 'popular'
  setKeyword: (k: string) => void
  toggleFilter: (g: keyof FilterState['filters'], v: string) => void
  clearAll: () => void
}
```

> **Contract**: SearchBar/TagGroup은 항상 `toggleFilter`와 `clearAll`만 호출하여 상태 변경  

### 3.3 useToastStore (`store/toast-store.ts`)

```ts
export interface Toast { id: string; type: 'info'|'success'|'warning'|'error'; message: string; timeout?: number }
export interface ToastState {
  toasts: Toast[]
  push: (t: Omit<Toast,'id'>) => string
  remove: (id: string) => void
}
```

---

## 4) 서비스/유틸

### supabaseClient (`utils/supabase-client.ts`)

- 인증/DB 연결, 에러 표준 `{ code, message, hint }`

### projectRepository (`utils/project-repository.ts`)

```ts
export interface ProjectRepository {
  list: (params: import('../store/filter-store').FilterState) => Promise<ProjectCardProps[]>
  get: (id: string) => Promise<ProjectDetail>
  create: (payload: ProjectCreate) => Promise<{ id: string }>
  like: (id: string, on: boolean) => Promise<void>
}
```

### validators (`utils/validators.ts`)

- zod 스키마: `authSchema`, `projectCreateSchema`, `profileSchema` 등

---

## 5) 빠른 체크리스트

- [ ] 컴포넌트 파일명 `PascalCase.tsx`
- [ ] Tailwind 유틸 + `clsx/twMerge`로 변형 처리
- [ ] TS `any` 금지, 반환 타입 명시
- [ ] Modal ESC/포커스 트랩 동작
- [ ] SearchBar 3규칙 준수
- [ ] Tag는 독립/TagGroup 사용
