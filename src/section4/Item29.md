# 아이템29. 유효한 상태만 타입으로 표현하기

> 타입이 유효한 상태와 유효하지 않은 상태를 모두 허용하면, 코드가 복잡해지고 버그가 생기기 쉽다.
> **유효한 상태만 표현할 수 있도록** 타입을 설계하면 코드가 단순해지고, 잘못된 상태는 컴파일 단계에서 걸러진다.

## 1. 문제: 불가능한 상태를 허용하는 타입

페이지를 불러오는 상태를 플래그 여러 개로 표현해 보자.

```ts
interface State {
  pageText: string;
  isLoading: boolean;
  error?: string;
}
```

이 타입은 다음과 같은 모순된 상태도 허용한다.

```ts
const s1: State = { pageText: '', isLoading: true, error: '네트워크 오류' }; // OK: 로딩 중인가, 실패인가?
const s2: State = { pageText: '본문', isLoading: false, error: '실패' }; // OK: 성공인가, 실패인가?
```

그래서 렌더링 코드는 어떤 상태를 우선할지 임의로 정해야 한다.

```ts
function renderPage(state: State) {
  if (state.error) {
    return `오류: ${state.error}`; // 로딩 중이어도 오류가 우선인가?
  } else if (state.isLoading) {
    return '로딩 중...';
  }
  return state.pageText;
}
```

상태를 바꾸는 코드에서는 실수가 더 쉽게 생긴다.

```ts
async function changePage(state: State, newPage: string) {
  state.isLoading = true;
  try {
    const response = await fetch(`/pages/${newPage}`);
    state.pageText = await response.text();
  } catch (e) {
    state.error = String(e);
  }
  // X: isLoading을 false로 되돌리지 않았다
  // X: 성공했을 때 이전 error를 지우지 않았다
}
```

✅ 플래그와 선택적 속성이 늘어나면 조합 수가 급증하고, 그중 대부분이 유효하지 않은 상태다.

## 2. 해결: 태그된 유니온으로 상태 분리

상태마다 필요한 데이터만 담은 타입을 만들고, 유니온으로 묶는다.

```ts
interface LoadingState {
  status: 'loading';
}

interface ErrorState {
  status: 'error';
  error: string;
}

interface SuccessState {
  status: 'success';
  pageText: string;
}

type PageState = LoadingState | ErrorState | SuccessState;
```

모순된 상태는 더 이상 만들 수 없다.

```ts
const ok: PageState = { status: 'success', pageText: '본문' }; // OK
const bad1: PageState = { status: 'loading', error: '실패' }; // Error: 'loading' 상태에 error는 없음
const bad2: PageState = { status: 'success' }; // Error: pageText가 필요함
```

✅ 각 상태가 필요한 데이터만 갖게 하면, 모순된 조합은 타입으로 표현할 수 없다.

## 3. 상태 처리 코드가 단순해진다

`status`를 확인하면 속성 접근이 안전해지고, 분기 순서에 신경 쓸 필요가 없다.

```ts
function renderPage(state: PageState) {
  switch (state.status) {
    case 'loading':
      return '로딩 중...';
    case 'error':
      return `오류: ${state.error}`; // OK: ErrorState로 좁혀짐
    case 'success':
      return state.pageText; // OK: SuccessState로 좁혀짐
  }
}
```

상태 변경 함수는 새로운 상태를 반환하게 하면 정리 코드가 필요 없다.

```ts
async function loadPage(newPage: string): Promise<PageState> {
  try {
    const response = await fetch(`/pages/${newPage}`);
    return { status: 'success', pageText: await response.text() }; // OK
  } catch (e) {
    return { status: 'error', error: String(e) }; // OK
  }
}
```

✅ 한 상태는 한 객체로 통째로 교체되므로, 이전 상태가 남아 있을 여지가 없다.

## 4. 새 상태를 추가하면 컴파일러가 알려준다

`never`로 모든 경우를 처리했는지 검사한다.

```ts
function assertNever(x: never): never {
  throw new Error(`처리되지 않은 상태: ${JSON.stringify(x)}`);
}

function renderPage2(state: PageState) {
  switch (state.status) {
    case 'loading':
      return '로딩 중...';
    case 'error':
      return `오류: ${state.error}`;
    case 'success':
      return state.pageText;
    default:
      return assertNever(state); // OK: 모든 경우를 처리했으므로 state는 never
  }
}
```

`PageState`에 `{ status: 'idle' }`을 추가하면 `default` 분기의 `state`가 `never`가 아니게 되어 에러가 난다.

```ts
interface IdleState {
  status: 'idle';
}

type PageState2 = IdleState | LoadingState | ErrorState | SuccessState;

function renderPage3(state: PageState2) {
  switch (state.status) {
    case 'loading':
      return '로딩 중...';
    case 'error':
      return `오류: ${state.error}`;
    case 'success':
      return state.pageText;
    default:
      return assertNever(state); // Error: 'IdleState'는 'never'에 할당 불가
  }
}
```

✅ 상태가 늘어나도 처리하지 않은 곳이 컴파일 에러로 드러난다.

## 5. 함께 있어야 하는 값은 하나로 묶기

"둘 다 있거나 둘 다 없어야 하는" 값을 각각 선택적 속성으로 두면 한쪽만 있는 상태가 가능해진다.

```ts
// X: lat만 있거나 lng만 있는 상태가 가능하다
interface Place {
  name: string;
  lat?: number;
  lng?: number;
}

const half: Place = { name: '카페', lat: 37.5 }; // OK: 하지만 유효하지 않은 상태
```

하나의 객체로 묶으면 "있거나 없거나" 두 가지만 남는다.

```ts
interface Coordinate {
  lat: number;
  lng: number;
}

interface Place2 {
  name: string;
  location?: Coordinate;
}

const p1: Place2 = { name: '카페' }; // OK
const p2: Place2 = { name: '카페', location: { lat: 37.5, lng: 127 } }; // OK
const p3: Place2 = { name: '카페', location: { lat: 37.5 } }; // Error: lng가 없음
```

✅ 함께 움직이는 값은 하나의 타입으로 묶어서, 한쪽만 존재하는 상태를 없앤다.

## 6. 유효한 상태를 좁히는 비용

타입을 엄격하게 만들수록 사용하는 쪽에서 상태를 만들고 확인하는 코드가 늘어난다.

- 외부 데이터(API 응답 등)는 변환해서 좁은 타입으로 만든 뒤 사용한다.
- 라이브러리가 느슨한 타입을 요구한다면, 내부에서는 좁은 타입을 쓰고 경계에서만 변환한다.

```ts
// 외부에서 받은 느슨한 타입
interface RawResponse {
  loading: boolean;
  data?: string;
  error?: string;
}

// OK: 경계에서 한 번만 변환
function toPageState(raw: RawResponse): PageState {
  if (raw.loading) return { status: 'loading' };
  if (raw.error !== undefined) return { status: 'error', error: raw.error };
  if (raw.data !== undefined) return { status: 'success', pageText: raw.data };
  throw new Error('유효하지 않은 응답');
}
```

✅ 느슨한 데이터는 가장자리에서 검증하고, 안쪽 코드는 유효한 상태만 다룬다.

## 핵심 정리

> 유효한 상태만 표현할 수 있는 타입을 설계한다.
> 불리언 플래그와 선택적 속성의 조합 대신 태그된 유니온을 쓰면 코드가 단순해지고 버그가 줄어든다.

- 상태마다 필요한 데이터만 담은 타입을 만들고, `status` 같은 태그로 구분한다.
- `never`를 이용한 `assertNever`로 새 상태 추가 시 누락된 처리를 찾는다.
- 타입이 복잡해지더라도, 가능한 상태가 줄어들면 코드와 문서는 오히려 단순해진다.
