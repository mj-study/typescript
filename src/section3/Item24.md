# 아이템24. 타입 추론에 문맥이 어떻게 사용되는지 이해하기

> TypeScript는 값 자체뿐 아니라 **값이 쓰이는 문맥(context)** 까지 고려해서 타입을 추론한다.
> 값을 변수로 분리하면 문맥이 사라져 오류가 생길 수 있으며, 타입 선언·`const`·`as const`로 문맥을 보완한다.

## 1. 문맥이 있는 추론 vs 문맥이 없는 추론

값을 함수 인자로 직접 넘기면 매개변수 타입이 문맥이 되어 리터럴 타입으로 추론된다.

```ts
type Language = 'JavaScript' | 'TypeScript' | 'Python';

function setLanguage(language: Language) {
  /* ... */
}

setLanguage('JavaScript'); // OK: 인라인 값은 문맥(Language)으로 추론
```

값을 변수로 분리하면 문맥이 사라지고, `let` 변수는 `string`으로 넓혀진다(widening).

```ts
let language = 'JavaScript'; // 타입: string
setLanguage(language); // Error: 'string'은 'Language'에 할당 불가
```

✅ 인라인 값은 문맥으로 타입이 결정되고, 변수로 분리하면 문맥이 사라져 타입이 넓어진다.

## 2. 해결 방법: 타입 선언과 const

### 타입 선언으로 문맥 제공

```ts
let language: Language = 'JavaScript'; // OK
setLanguage(language); // OK
```

### const로 선언

`const`는 재할당이 불가능하므로 더 좁은 리터럴 타입으로 추론된다.

```ts
const language = 'JavaScript'; // 타입: "JavaScript"
setLanguage(language); // OK
```

✅ 변수를 분리할 때는 타입 선언을 하거나 `const`를 사용해서 타입을 좁게 유지한다.

## 3. 튜플 사용 시 주의점

튜플 타입이 필요한 곳에 값을 분리하면 배열(`number[]`)로 추론된다.

```ts
function panTo(where: [number, number]) {
  /* ... */
}

panTo([10, 20]); // OK: 인라인은 튜플로 추론

const loc = [10, 20]; // 타입: number[]
panTo(loc); // Error: 'number[]'는 '[number, number]'에 할당 불가
```

### 해결 1: 타입 선언

```ts
const loc: [number, number] = [10, 20];
panTo(loc); // OK
```

### 해결 2: `as const` (상수 문맥)

```ts
const loc2 = [10, 20] as const; // 타입: readonly [10, 20]
panTo(loc2); // Error: 'readonly [10, 20]'은 mutable 튜플에 할당 불가
```

`as const`는 값을 완전히 읽기 전용으로 만들기 때문에, 매개변수가 `readonly`가 아니면 오류가 난다.

```ts
function panTo2(where: readonly [number, number]) {
  /* ... */
}

panTo2(loc2); // OK
```

✅ 튜플은 타입 선언이 가장 명확하다. `as const`는 함수 쪽 타입도 `readonly`여야 한다.

⚠️ `as const`는 타입 정의 쪽에 문제가 있을 때 사용자 코드에서 오류가 드러나게 하므로, 라이브러리 함수는 가능하면 `readonly`를 허용하도록 정의한다.

## 4. 객체 사용 시 주의점

문자열 리터럴이나 튜플을 포함한 객체를 분리하면 속성 타입이 넓어진다.

```ts
type Language2 = 'JavaScript' | 'TypeScript' | 'Python';

interface GovernedLanguage {
  language: Language2;
  organization: string;
}

function complain(language: GovernedLanguage) {
  /* ... */
}

complain({ language: 'TypeScript', organization: 'Microsoft' }); // OK

const ts = {
  language: 'TypeScript', // 타입: string
  organization: 'Microsoft',
};
complain(ts); // Error: 'string'은 'Language2'에 할당 불가
```

### 해결: 타입 선언

```ts
const ts2: GovernedLanguage = {
  language: 'TypeScript',
  organization: 'Microsoft',
};
complain(ts2); // OK
```

✅ 객체를 분리할 때도 타입 선언으로 문맥을 되살리면 오류 위치가 선언부로 정확히 잡힌다.

## 5. 콜백 사용 시 주의점

콜백을 인라인으로 작성하면 매개변수 타입이 문맥에서 추론된다.

```ts
function callWithRandomNumbers(fn: (n1: number, n2: number) => void) {
  fn(Math.random(), Math.random());
}

callWithRandomNumbers((a, b) => {
  a; // 타입: number
  b; // 타입: number
  console.log(a + b); // OK
});
```

콜백을 분리하면 문맥을 잃어 매개변수가 암시적 `any`가 된다.

```ts
const fn = (a, b) => { // Error: 매개변수에 암시적으로 'any' 타입 (noImplicitAny)
  console.log(a + b);
};
callWithRandomNumbers(fn);
```

### 해결 1: 매개변수에 타입 구문 추가

```ts
const fn2 = (a: number, b: number) => {
  console.log(a + b);
};
callWithRandomNumbers(fn2); // OK
```

### 해결 2: 함수 표현식 전체에 타입 선언

```ts
type CallbackFn = (n1: number, n2: number) => void;

const fn3: CallbackFn = (a, b) => {
  console.log(a + b); // OK: a, b는 number로 추론
};
callWithRandomNumbers(fn3); // OK
```

✅ 콜백을 분리할 때는 매개변수 또는 함수 전체에 타입을 선언해 문맥을 대신한다.

## 핵심 정리

> 변수를 분리하면 문맥이 사라져서 타입 추론이 달라진다.
> 오류가 나면 타입 선언을 추가하거나 `const`를 사용해 문맥을 보완한다.

- 인라인 값은 문맥으로 추론되고, 분리한 값은 넓은 타입(`string`, `number[]`, 암시적 `any`)으로 추론된다.
- 튜플은 타입 선언으로, 객체는 타입 선언으로, 콜백은 매개변수 또는 함수 타입 선언으로 해결한다.
- `as const`는 `readonly`가 되므로 받는 쪽 타입이 `readonly`를 허용하지 않으면 오류가 난다. 오류가 선언부가 아닌 사용처에 나타나 원인 파악이 어려울 수 있다.
