# 아이템28. 클래스와 커링 기법으로 새로운 추론 영역 만들기

> 타입 매개변수가 여러 개일 때, 일부만 명시하고 나머지를 추론하게 할 수는 없다.
> **클래스**나 **커링(currying)** 으로 타입 매개변수를 두 단계로 나누면, 하나는 명시하고 다른 하나는 추론할 수 있다.

## 1. 문제: 제네릭은 부분 추론이 안 된다

API 경로에 따라 응답 타입이 달라지는 함수를 만든다고 하자.

```ts
interface User {
  name: string;
}

interface Post {
  title: string;
}

interface API {
  '/users': User[];
  '/posts': Post[];
}

declare function fetchAPI<T, Path extends keyof T>(path: Path): Promise<T[Path]>;
```

`T`는 직접 알려주고 `Path`는 인자에서 추론하고 싶지만, 허용되지 않는다.

```ts
fetchAPI<API>('/users'); // Error: 2개의 타입 인수가 필요한데 1개를 가져옴
fetchAPI<API, '/users'>('/users'); // OK: 하지만 경로를 두 번 써야 한다
```

타입 매개변수에 기본값을 주면 에러는 사라지지만, 추론이 되는 것은 아니다.

```ts
declare function fetchAPI2<T, Path extends keyof T = keyof T>(path: Path): Promise<T[Path]>;

const users = fetchAPI2<API>('/users'); // 타입: Promise<User[] | Post[]>
```

✅ 타입 인수를 하나라도 명시하면 나머지는 추론되지 않고, 기본값이 있으면 기본값이 사용된다.

## 2. 해결 1: 클래스 사용하기

클래스의 타입 매개변수와 메서드의 타입 매개변수로 나눈다.

```ts
class ApiFetcher<T> {
  fetch<Path extends keyof T>(path: Path): Promise<T[Path]> {
    return fetch(String(path)).then((response) => response.json());
  }
}

const fetcher = new ApiFetcher<API>(); // T는 명시

const users = fetcher.fetch('/users'); // OK: Promise<User[]>
const posts = fetcher.fetch('/posts'); // OK: Promise<Post[]>
fetcher.fetch('/comments'); // Error: '/comments'는 keyof API에 할당 불가
```

✅ `T`는 인스턴스를 만들 때 한 번만 정하고, `Path`는 메서드를 호출할 때마다 추론된다.

## 3. 해결 2: 커링 사용하기

커링은 함수가 함수를 반환하게 해서 호출을 여러 단계로 나누는 기법이다.

```ts
function apiFetcher<T>() {
  return <Path extends keyof T>(path: Path): Promise<T[Path]> =>
    fetch(String(path)).then((response) => response.json());
}

const fetchFromApi = apiFetcher<API>(); // 1단계: T 명시

const users = fetchFromApi('/users'); // 2단계: Path 추론, Promise<User[]>
fetchFromApi('/comments'); // Error: '/comments'는 keyof API에 할당 불가
```

한 줄로 이어서 호출할 수도 있다.

```ts
const posts = apiFetcher<API>()('/posts'); // OK: Promise<Post[]>
```

✅ 첫 번째 호출은 타입을 고정하고, 두 번째 호출에서 새로운 추론이 시작된다.

## 4. 커링의 장점: 지역 타입 공유

커링의 바깥 함수는 타입 별칭을 만들어 두고 안쪽 함수들이 함께 쓰는 공간이 된다.

```ts
function createApi<T>() {
  type Path = keyof T & string; // 지역 타입 별칭
  const cache: { [path: string]: unknown } = {};

  return {
    async get<P extends Path>(path: P): Promise<T[P]> {
      if (!(path in cache)) {
        const response = await fetch(path);
        cache[path] = await response.json();
      }
      return cache[path] as T[P]; // OK
    },
    clear(path: Path) {
      delete cache[path];
    },
  };
}

const api = createApi<API>();
api.get('/users'); // OK: Promise<User[]>
api.clear('/posts'); // OK
api.clear('/comments'); // Error
```

✅ 반복되는 타입 표현식은 지역 타입 별칭으로 한 번만 정의할 수 있다.

## 5. 클래스 vs 커링

| 구분 | 클래스 | 커링 |
| --- | --- | --- |
| 타입 고정 시점 | `new ApiFetcher<API>()` | `apiFetcher<API>()` |
| 추론 시점 | 메서드 호출 | 반환된 함수 호출 |
| 지역 타입 별칭 | 클래스 본문에 선언 불가 | 바깥 함수에 선언 가능 |
| 어울리는 상황 | 상태와 메서드가 여러 개 | 함수 하나 또는 간단한 객체 |

✅ 두 방법의 원리는 같으므로, 코드베이스 스타일에 맞춰 선택한다.

## 핵심 정리

> 제네릭 타입 인수는 부분만 추론할 수 없다.
> 클래스나 커링으로 단계를 나누면, 앞 단계에서 타입을 명시하고 뒷 단계에서 새로 추론하게 할 수 있다.

- 타입 매개변수 기본값은 추론을 대신하지 않으므로, 반환 타입이 넓어질 수 있다.
- `response.json()`은 `any`를 반환하므로 `T`가 실제 응답과 일치하는지는 검사되지 않는다. 외부 데이터는 런타임 검증을 고려한다.
