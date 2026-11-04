# 아이템21. 한꺼번에 객체 생성하기

> 객체의 타입은 생성 시점에 결정되며, 나중에 속성을 하나씩 추가하면 타입 오류가 발생한다.
> 객체는 한꺼번에 만들고, 조건부 속성이나 병합이 필요하면 전개 연산자(`...`)를 사용한다.

## 1. 속성을 나중에 추가하면 생기는 문제

```ts
const pt = {};

pt.x = 3; // Error: '{}' 형식에 'x' 속성이 없음
pt.y = 4; // Error: '{}' 형식에 'y' 속성이 없음
```

`pt`의 타입은 `{}`로 추론되므로, 선언 이후에 속성을 추가할 수 없다.

### 타입 단언으로 우회하기

```ts
interface Point {
  x: number;
  y: number;
}

const pt2 = {} as Point; // OK: 컴파일은 통과
pt2.x = 3;
pt2.y = 4;
```

하지만 이 방식은 안전하지 않다. 속성을 하나라도 빼먹어도 오류가 나지 않는다.

```ts
const pt3 = {} as Point;
pt3.x = 3;
// y를 빼먹었지만 오류 없음
console.log(pt3.y.toFixed(2)); // 런타임 에러: undefined
```

✅ `{}`로 시작해서 속성을 채우는 방식은 타입 시스템의 보호를 포기하는 것이다.

## 2. 객체를 한꺼번에 생성하기

```ts
// OK: 한꺼번에 선언하면 타입이 정확히 추론됨
const pt4 = {
  x: 3,
  y: 4,
}; // 타입: { x: number; y: number }

// OK: 타입 선언을 사용하면 누락 시 오류 발생
const pt5: Point = {
  x: 3,
  y: 4,
};

const pt6: Point = {
  x: 3,
}; // Error: 'y' 속성이 'Point' 형식에 없음
```

✅ 객체는 한꺼번에 만들면 타입 추론이 정확하고, 누락도 컴파일 시점에 잡힌다.

## 3. 작은 객체를 조합해 큰 객체 만들기

여러 객체를 합칠 때는 `Object.assign` 대신 전개 연산자(`...`)를 사용한다.

```ts
const pt7 = { x: 3, y: 4 };
const id = { name: 'Pythagoras' };

// X: 타입이 제대로 합쳐지지 않음
const namedPoint = {};
Object.assign(namedPoint, pt7, id);
namedPoint.name; // Error: '{}' 형식에 'name' 속성이 없음
```

```ts
// OK: 전개 연산자로 한꺼번에 생성
const namedPoint2 = { ...pt7, ...id };
namedPoint2.name; // OK: string
// 타입: { name: string; x: number; y: number }
```

전개 연산자는 타입에 안전한 방식으로 객체를 합친다. 타입 단언도 필요 없다.

✅ 객체 병합에는 `Object.assign`보다 전개 연산자를 사용한다.

## 4. 점진적으로 객체 만들기

전개 연산자를 사용하면 각 단계마다 타입이 갱신되며 객체를 점진적으로 만들 수 있다.

```ts
const pt8 = { x: 3, y: 4 };
const id2 = { name: 'Pythagoras' };

const namedPoint3 = { ...pt8, ...id2 };

const pt9 = { x: 3, y: 4 };
const pt3D = { ...pt9, z: 5 };
// 타입: { z: number; x: number; y: number }
```

값을 덮어쓰는 경우에도 타입이 따라간다.

```ts
const base = { x: 1, y: 2 };
const next = { ...base, x: 10 }; // 타입: { x: number; y: number }
```

✅ 전개 연산자는 스프레드된 객체의 타입을 그대로 반영하여 새로운 타입을 만든다.

## 5. 조건부 속성 추가하기

속성을 추가할지 말지 조건에 따라 결정해야 한다면, 전개 연산자와 `null`/`{}`를 함께 사용한다.

```ts
declare let hasMiddle: boolean;

const firstLast = { first: 'Harry', last: 'Truman' };

// OK: 조건에 따라 속성 추가
const president = { ...firstLast, ...(hasMiddle ? { middle: 'S' } : {}) };
// 타입: { middle?: string; first: string; last: string }
```

`null`이나 `undefined`를 전개해도 오류가 없으므로 더 간결하게 쓸 수 있다.

```ts
const president2 = { ...firstLast, ...(hasMiddle && { middle: 'S' }) };
// 타입: { middle?: string; first: string; last: string }
```

여러 속성을 조건부로 추가하는 경우에도 같은 방식을 쓴다.

```ts
declare let hasDates: boolean;

const nameTitle = { name: 'Khufu', title: 'Pharaoh' };

const pharaoh = {
  ...nameTitle,
  ...(hasDates ? { start: -2589, end: -2566 } : {}),
};
// 타입: { start?: number; end?: number; name: string; title: string }
```

✅ 조건부 속성은 전개 연산자로 한꺼번에 표현하면 옵셔널 속성으로 정확히 추론된다.

## 6. 유니온으로 추론되는 경우

일부 TypeScript 버전·구성에서는 조건부 전개 결과가 유니온으로 추론될 수 있다.

```ts
// 유니온으로 추론되는 경우: 속성이 있거나 없거나
// { first: string; last: string } | { middle: string; first: string; last: string }
```

이 경우 옵셔널 속성이 필요하다면 헬퍼 함수를 사용한다.

```ts
function addOptional<T extends object, U extends object>(
  a: T,
  b: U | null
): T & Partial<U> {
  return { ...a, ...b };
}

const president3 = addOptional(
  firstLast,
  hasMiddle ? { middle: 'S' } : null
);
president3.middle; // OK: string | undefined
```

✅ 유니온으로 나오면 읽기 불편하므로, 헬퍼 함수로 옵셔널 속성 형태를 유지한다.

## 7. 비교: 나쁜 방법 vs 좋은 방법

| 상황 | X | OK |
| --- | --- | --- |
| 객체 생성 | `const o = {}; o.x = 1;` | `const o = { x: 1 };` |
| 객체 병합 | `Object.assign(a, b)` | `{ ...a, ...b }` |
| 조건부 속성 | `if (c) obj.k = v` | `{ ...obj, ...(c ? { k: v } : {}) }` |
| 타입 우회 | `{} as T` | `const o: T = { ... }` |

✅ 객체는 한 번에 만들고, 이후 변경이 필요하면 새 객체를 만든다.

## 핵심 정리

> 객체는 속성을 하나씩 추가하지 말고 한꺼번에 생성하여 타입 추론의 이점을 얻는다.
> 객체를 합치거나 조건부 속성을 추가할 때는 전개 연산자(`...`)를 사용한다.

- `{}`로 시작해서 속성을 채우는 방식은 타입 단언이 필요해 안전하지 않다.
- 전개 연산자로 객체를 합치면 타입이 자동으로 계산되어 단언이 필요 없다.
- 조건부 속성은 `...(cond ? { k: v } : {})` 또는 `...(cond && { k: v })`로 표현하면 옵셔널 속성이 된다.
