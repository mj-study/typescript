# 아이템22. 타입 좁히기

> 타입 좁히기(narrowing)는 TypeScript가 넓은 타입으로부터 더 좁은 타입으로 진행하는 과정이다.
> 조건문, `instanceof`, `in`, 태그된 유니온, 사용자 정의 타입 가드 등으로 타입을 좁히면 안전하게 값을 다룰 수 있다.

## 1. 조건문으로 타입 좁히기

가장 일반적인 방법은 조건문에서 분기하는 것이다. TypeScript는 분기문마다 타입을 정제한다.

```ts
const el = document.getElementById('foo'); // 타입: HTMLElement | null

if (el) {
  el; // 타입: HTMLElement
  el.innerHTML = 'Party Time'.blink();
} else {
  el; // 타입: null
  alert('No element #foo');
}
```

예외를 던지거나 함수를 반환해서 블록의 나머지 부분에서 좁힐 수도 있다.

```ts
const el2 = document.getElementById('foo'); // HTMLElement | null

if (!el2) throw new Error('Unable to find #foo');

el2; // 타입: HTMLElement
el2.innerHTML = 'Party Time'.blink(); // OK
```

✅ 조건문 이후의 코드는 좁혀진 타입으로 안전하게 사용할 수 있다.

## 2. instanceof와 속성 체크

### instanceof

```ts
function contains(text: string, search: string | RegExp) {
  if (search instanceof RegExp) {
    search; // 타입: RegExp
    return !!search.exec(text);
  }
  search; // 타입: string
  return text.includes(search);
}
```

### 속성 체크 (in 연산자)

```ts
interface A {
  a: number;
}
interface B {
  b: number;
}

function pickAB(ab: A | B) {
  if ('a' in ab) {
    ab; // 타입: A
  } else {
    ab; // 타입: B
  }
  ab; // 타입: A | B
}
```

✅ `instanceof`는 클래스 인스턴스에, `in`은 객체의 모양(속성)에 따라 타입을 좁힌다.

## 3. 내장 함수로 타입 좁히기

```ts
function contains2(text: string, terms: string | string[]) {
  const termList = Array.isArray(terms) ? terms : [terms];
  termList; // 타입: string[]
  // ...
}
```

`typeof`로 원시 타입도 좁힐 수 있다.

```ts
function double(x: string | number) {
  if (typeof x === 'string') {
    return x.repeat(2); // OK
  }
  return x * 2; // OK: number
}
```

✅ `Array.isArray`, `typeof`, `instanceof` 등 내장 검사는 모두 타입 가드로 동작한다.

## 4. 타입 좁히기에서 자주 생기는 실수

### 함정 1: `typeof null`

```ts
const el3 = document.getElementById('foo'); // HTMLElement | null

// X: typeof null === 'object' 이므로 null이 걸러지지 않음
if (typeof el3 === 'object') {
  el3; // 타입: HTMLElement | null
}
```

### 함정 2: 기본형 값이 falsy한 경우

```ts
function foo(x?: number | string | null) {
  // X: 0과 ''도 걸러내서 의도치 않은 동작
  if (!x) {
    x; // 타입: string | number | null | undefined
  }
}
```

`!x`는 `undefined`, `null`뿐 아니라 `0`과 `''`(빈 문자열)도 포함한다.

```ts
// OK: 명확하게 null/undefined만 체크
function foo2(x?: number | string | null) {
  if (x == null) {
    return; // null과 undefined만
  }
  x; // 타입: string | number
}
```

✅ falsy 체크는 의도보다 넓게 걸러낼 수 있으니 `== null` 또는 정확한 비교를 사용한다.

## 5. 태그된 유니온(Tagged Union)

타입 좁히기에서 가장 안전한 방법은 각 타입에 공통된 태그 속성을 두는 것이다.

```ts
interface UploadEvent {
  type: 'upload';
  filename: string;
  contents: string;
}

interface DownloadEvent {
  type: 'download';
  filename: string;
}

type AppEvent = UploadEvent | DownloadEvent;

function handleEvent(e: AppEvent) {
  switch (e.type) {
    case 'download':
      e; // 타입: DownloadEvent
      break;
    case 'upload':
      e; // 타입: UploadEvent
      e.contents; // OK
      break;
  }
}
```

새 이벤트 타입을 추가하면 `switch`에서 누락을 컴파일러가 알려줄 수 있다.

```ts
function assertNever(x: never): never {
  throw new Error(`처리되지 않은 케이스: ${JSON.stringify(x)}`);
}

function handleEvent2(e: AppEvent) {
  switch (e.type) {
    case 'download':
      return;
    case 'upload':
      return;
    default:
      return assertNever(e); // 새 타입이 추가되면 Error
  }
}
```

✅ 태그된 유니온(구별된 유니온)은 타입 좁히기가 가장 명확하고 누락 검사도 가능하다.

## 6. 사용자 정의 타입 가드

TypeScript가 타입을 직접 판별하지 못하면 사용자 정의 타입 가드(user-defined type guard)로 알려준다.

```ts
function isInputElement(el: HTMLElement): el is HTMLInputElement {
  return 'value' in el;
}

function getElementContent(el: HTMLElement) {
  if (isInputElement(el)) {
    el; // 타입: HTMLInputElement
    return el.value;
  }
  el; // 타입: HTMLElement
  return el.textContent;
}
```

배열이나 객체에서 `undefined`를 걸러낼 때도 유용하다.

```ts
const jackson5 = ['Jackie', 'Tito', 'Jermaine', 'Marlon', 'Michael'];

// X: filter만으로는 undefined가 제거된 것으로 추론되지 않음 (구버전)
const members = ['Janet', 'Michael'].map((who) =>
  jackson5.find((n) => n === who)
); // 타입: (string | undefined)[]

// OK: 타입 가드로 undefined 제거
function isDefined<T>(x: T | undefined): x is T {
  return x !== undefined;
}

const members2 = ['Janet', 'Michael']
  .map((who) => jackson5.find((n) => n === who))
  .filter(isDefined); // 타입: string[]
```

✅ 내장 검사로 좁혀지지 않을 때는 `x is T`를 반환하는 타입 가드 함수를 만든다.

## 7. 별칭과 구조 분해로 좁히기

```ts
interface Point {
  x: number;
  y: number;
}
type Shape = { kind: 'circle'; radius: number } | { kind: 'rect'; w: number; h: number };

function area(shape: Shape) {
  const { kind } = shape; // 구조 분해로 태그 추출
  if (kind === 'circle') {
    return Math.PI * shape.radius ** 2; // OK: 별칭 조건에서도 좁혀짐 (TS 4.4+)
  }
  return shape.w * shape.h; // OK
}
```

⚠️ 별칭을 통한 좁히기는 `const` 변수이고 타입 가드가 수정되지 않을 때만 동작한다 (TS 4.4+).

## 핵심 정리

> 타입 좁히기는 넓은 타입을 조건에 따라 더 구체적인 타입으로 만드는 과정이다.
> 조건문·`instanceof`·`in`·`typeof`·태그된 유니온·사용자 정의 타입 가드를 상황에 맞게 사용한다.

- `null` 체크는 `typeof x === 'object'`나 `!x` 대신 `x == null`처럼 의도에 맞는 조건을 쓴다.
- 태그된 유니온에 `never` 검사를 더하면 누락된 케이스를 컴파일 시점에 잡을 수 있다.
- 내장 검사로 부족할 때는 `x is T` 타입 가드로 TypeScript에 정보를 알려준다.
