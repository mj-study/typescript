# 아이템23. 일관성 있는 별칭 사용하기

> 별칭(alias)을 만들면 타입 좁히기가 원본과 별칭 사이에서 끊길 수 있다.
> 별칭은 일관되게 사용하고, 구조 분해 할당을 활용하면 타입 체커와 코드 가독성 모두 이점을 얻는다.

## 1. 별칭과 타입 좁히기

객체의 속성을 변수에 담아 별칭을 만들면, 원본 속성에 대한 좁히기와 별칭이 분리될 수 있다.

```ts
interface Coordinate {
  x: number;
  y: number;
}

interface BoundingBox {
  x: [number, number];
  y: [number, number];
}

interface Polygon {
  exterior: Coordinate[];
  holes: Coordinate[][];
  bbox?: BoundingBox; // 선택적 속성
}

function isPointInPolygon(polygon: Polygon, pt: Coordinate) {
  const box = polygon.bbox; // 별칭 생성
  if (polygon.bbox) {
    if (pt.x < box.x[0] || pt.x > box.x[1]) { // Error: box는 undefined일 수 있음 (TS 4.4 미만)
      return false;
    }
  }
  // ...
}
```

- `polygon.bbox`는 `if` 안에서 `BoundingBox`로 좁혀졌다.
- 하지만 `box`는 원본이 아니라 별칭이라, 이전 버전 TypeScript에서는 좁혀진 정보가 전달되지 않는다.

✅ 별칭을 만든 뒤 원본 속성으로 조건을 검사하면 타입 좁히기가 어긋날 수 있다.

## 2. 별칭을 일관되게 사용하기

별칭을 만들었다면 **조건 검사와 사용 모두 별칭으로** 통일한다.

```ts
function isPointInPolygon(polygon: Polygon, pt: Coordinate) {
  const box = polygon.bbox;
  if (box) { // OK: 별칭으로 검사
    if (pt.x < box.x[0] || pt.x > box.x[1]) { // OK: box는 BoundingBox
      return false;
    }
  }
  // ...
}
```

원본과 별칭이 섞이면 코드를 읽는 사람도 두 이름이 같은 값인지 헷갈린다.

```ts
function isPointInPolygon(polygon: Polygon, pt: Coordinate) {
  const box = polygon.bbox;
  if (polygon.bbox) { // X: 원본으로 검사하고
    console.log(box.x); // X: 별칭으로 사용 -> 일관성 없음
  }
}
```

✅ 별칭을 정했다면 검사와 사용에 같은 이름을 쓴다. 원본과 별칭을 섞지 않는다.

## 3. 구조 분해 할당 활용하기

구조 분해(destructuring) 문법을 쓰면 별칭을 더 간결하고 일관되게 만들 수 있다.

```ts
function isPointInPolygon(polygon: Polygon, pt: Coordinate) {
  const { bbox } = polygon; // 구조 분해로 별칭 생성
  if (bbox) {
    const { x, y } = bbox; // 중첩 구조 분해
    if (pt.x < x[0] || pt.x > x[1] || pt.y < y[0] || pt.y > y[1]) {
      return false; // OK
    }
  }
  // ...
}
```

- 속성 이름과 변수 이름이 같아서 별칭 관계가 한눈에 보인다.
- 원본 이름을 다시 쓸 일이 줄어 불일치 실수가 줄어든다.

✅ 구조 분해는 이름을 일관되게 유지하면서 별칭을 만드는 가장 간결한 방법이다.

## 4. 별칭 사용 시 주의사항

### 4-1. 선택적 속성의 경계

선택적 속성(`bbox?`)은 `undefined`일 수 있으므로, 구조 분해 후에도 반드시 검사해야 한다.

```ts
function area(polygon: Polygon) {
  const { bbox } = polygon;
  const [minX] = bbox.x; // Error: bbox는 undefined일 수 있음
  
  if (bbox) {
    const [minX2] = bbox.x; // OK
  }
}
```

### 4-2. 객체가 변경될 수 있는 경우

별칭은 원본의 **참조**를 복사한다. 함수 호출 등으로 원본이 바뀌면 별칭은 변경 전 값을 가리킨다.

```ts
function fn(polygon: Polygon) {
  const box = polygon.bbox;
  if (box) {
    polygon.bbox = undefined; // 원본 변경
    box.x; // OK: 별칭은 여전히 BoundingBox를 가리킴 (이전 참조)
  }
}
```

반대로 TypeScript는 함수 호출이 속성을 무효화할지 알 수 없어서 보수적으로 판단한다.

```ts
function expand(polygon: Polygon) {
  polygon.bbox = { x: [0, 1], y: [0, 1] };
  polygon.bbox; // 타입: BoundingBox (좁혀짐)
  
  someFunction(polygon); // 속성이 바뀌었을 수 있음
  polygon.bbox; // 타입: BoundingBox (TS는 좁혀진 상태를 유지)
}

declare function someFunction(p: Polygon): void;
```

⚠️ TypeScript는 함수 호출이 속성 값을 바꿀 수 있다는 점을 추적하지 않는다. 좁혀진 타입이 실제 값과 어긋날 수 있다.

### 4-3. `const`로 선언하기

별칭은 `const`로 선언해야 재할당 없이 좁히기가 안정적으로 유지된다.

```ts
function f(polygon: Polygon) {
  let box = polygon.bbox; // X: let은 재할당 가능
  if (box) {
    box = undefined; // 재할당하면 좁히기가 무의미해짐
  }
}

function g(polygon: Polygon) {
  const box = polygon.bbox; // OK: const로 고정
  if (box) {
    box.x; // OK
  }
}
```

✅ 별칭은 `const`로 선언하고, 속성 변경이 있는 코드에서는 좁히기 결과를 맹신하지 않는다.

## 5. 실전 예제: 선택적 속성 다루기

```ts
interface User {
  name: string;
  profile?: {
    email: string;
    address?: { city: string };
  };
}

// X: 원본과 별칭이 뒤섞임
function bad(user: User) {
  const profile = user.profile;
  if (user.profile) {
    return profile.email; // Error (TS 4.4 미만)
  }
}

// OK: 구조 분해 + 별칭 통일
function good(user: User) {
  const { profile } = user;
  if (profile) {
    const { email, address } = profile;
    return `${email} (${address?.city ?? '주소 없음'})`; // OK
  }
  return '프로필 없음';
}
```

✅ 구조 분해 후 별칭으로만 검사하고 사용하면 코드가 짧고 안전해진다.

## 핵심 정리

> 별칭은 타입 좁히기를 방해할 수 있으므로 **한 번 정한 이름을 일관되게** 사용한다.
> 구조 분해 할당을 활용하면 별칭을 간결하게 만들고 불일치 실수를 줄일 수 있다.

- 별칭을 만들었다면 조건 검사와 사용 모두 별칭으로 통일한다. 원본과 별칭을 섞지 않는다.
- 선택적 속성은 구조 분해 후에도 `undefined` 검사를 해야 한다.
- 별칭은 `const`로 선언한다. 함수 호출이 속성을 바꿀 수 있다는 점은 TypeScript가 추적하지 못하므로, 좁혀진 타입을 맹신하지 않는다.
- TypeScript 4.4부터는 `const` 별칭을 통한 조건 좁히기가 일부 개선되었지만, 일관된 사용 습관은 여전히 유효하다.
