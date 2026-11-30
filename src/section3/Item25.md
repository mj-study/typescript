# 아이템25. 타입의 진화 이해하기

> TypeScript에서 변수 타입은 보통 선언 시점에 고정되지만, `noImplicitAny` 상태에서 초기값 없이 선언한 변수(`let x;`, `[]`)는 코드 흐름에 따라 **타입이 진화(evolving)** 한다.
> 편리하지만 한계가 분명하므로, 진화에 의존하기보다 명시적 타입 선언이 더 안전한 경우를 구분한다.

## 1. 배열의 타입 진화

빈 배열 `[]`로 초기화하면 타입이 `any[]`로 시작해서, 요소를 추가할 때마다 구체화된다.

```ts
function range(start: number, limit: number) {
  const out = []; // 타입: any[]
  for (let i = start; i < limit; i++) {
    out.push(i); // out의 타입이 number[]로 진화
  }
  return out; // 타입: number[]
}
```

서로 다른 타입을 넣으면 유니온으로 진화한다.

```ts
const result = []; // 타입: any[]
result.push('a');
result; // 타입: string[]

result.push(1);
result; // 타입: (string | number)[]
```

✅ 빈 배열은 `push`할 때마다 요소 타입이 넓어지며, 현재 시점의 타입은 코드 위치에 따라 달라진다.

## 2. 변수의 타입 진화

초기값 없이 선언한 `let` 변수는 값이 할당될 때 타입이 결정된다.

```ts
let val; // 타입: any
if (Math.random() < 0.5) {
  val = /hello/;
  val; // 타입: RegExp
} else {
  val = 12;
  val; // 타입: number
}
val; // 타입: number | RegExp
```

`null`로 초기화하면 `strictNullChecks` 여부에 따라 동작이 달라진다.

```ts
let v = null; // strictNullChecks 해제: any로 진화, 설정: null
try {
  somethingDangerous();
  v = 12;
  v; // 타입: number
} catch (e) {
  v = 'oh no!';
  v; // 타입: string
}
v; // 타입: string | number | null (strictNullChecks 설정 시)

declare function somethingDangerous(): void;
```

✅ 분기마다 값이 할당되면 합쳐지는 지점에서 유니온 타입이 된다.

## 3. 진화는 `noImplicitAny`에서만 동작한다

`noImplicitAny`를 끄면 `any`가 진화하지 않고 그대로 유지된다.

```ts
// noImplicitAny: false
function range2(start: number, limit: number) {
  const out = []; // 타입: any[] (고정)
  for (let i = start; i < limit; i++) {
    out.push(i);
  }
  return out; // 타입: any[] -> 타입 안전성 상실
}
```

✅ 타입 진화는 `noImplicitAny`가 켜져 있을 때만 일어난다. 끄면 `any[]`로 고정되어 타입 체크가 사라진다.

## 4. 진화의 한계: 암시적 any 오류

진화 중인 변수의 타입을 **결정할 수 없는 위치**에서 읽으면 오류가 난다.

```ts
function fn() {
  const out = [];
  out; // Error: 'out' 변수는 일부 위치에서 암시적으로 'any[]' 형식입니다
  out.push(1);
}
```

값을 넣기 전에 읽거나 클로저에서 참조할 때도 문제가 된다.

```ts
function g() {
  const out = [];
  const cb = () => out.length; // Error: 진화 중인 타입은 함수 안에서 참조 불가
  out.push(1);
  return cb;
}
```

✅ 진화하는 타입은 코드 흐름으로만 추적되므로, 콜백·클로저 안에서 쓰면 암시적 `any` 오류가 발생한다.

## 5. 명시적 타입 선언이 나은 경우

타입 진화는 편리하지만, 의도를 숨기고 오류 위치를 흐리게 한다. 타입이 분명하다면 직접 선언한다.

```ts
// X: 어떤 타입이 들어올지 코드를 끝까지 읽어야 알 수 있음
const names = [];
names.push('Kim');
names.push(42); // 의도치 않은 number도 조용히 허용됨

// OK: 선언으로 의도를 명확히
const names2: string[] = [];
names2.push('Kim'); // OK
names2.push(42); // Error: 'number'는 'string'에 할당 불가
```

✅ 의도한 타입이 있다면 선언하자. 선언하면 잘못된 값이 들어오는 위치에서 바로 오류가 난다.

## 핵심 정리

> `noImplicitAny` 상태에서 `[]`나 초기값 없는 `let`은 값이 들어올 때마다 타입이 **진화**하며, 합쳐지는 지점에서는 유니온이 된다.
> 진화는 `noImplicitAny`가 켜져 있어야 동작하며, 클로저 안에서는 쓸 수 없다.

- 타입 진화는 코드 흐름상 편의 기능이다. 의도한 타입이 있다면 명시적으로 선언하는 편이 더 안전하다.
- `noImplicitAny`를 끄면 `any[]`로 고정되어 타입 체크가 무력화되므로 켜둔다.
- 암시적 `any` 오류가 나면 변수에 타입을 직접 선언해서 해결한다.
