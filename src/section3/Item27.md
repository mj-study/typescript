# 아이템27. 비동기 코드에는 콜백 대신 async 함수 사용하기

> 비동기 코드는 콜백보다 **Promise**, Promise를 직접 다루기보다 **`async`/`await`** 를 사용한다.
> 코드가 간결해지고 타입이 잘 추론되며, 함수가 항상 비동기로 동작하도록 강제할 수 있다.

## 1. 콜백 vs Promise vs async/await

콜백(callback) 방식은 중첩이 깊어지고, 실행 순서가 코드 순서와 반대가 된다.

```ts
declare function fetchURL(url: string, callback: (response: string) => void): void;

// X: 콜백 지옥
fetchURL('/user', (user) => {
  fetchURL('/posts', (posts) => {
    fetchURL('/comments', (comments) => {
      console.log(user, posts, comments);
    });
    console.log('2');
  });
  console.log('3');
});
console.log('4');
// 로그 순서: 4 -> 3 -> 2 -> 마지막 콜백
```

`Promise`는 중첩을 줄이고, `async`/`await`는 동기 코드처럼 읽힌다.

```ts
// Promise 체이닝
function loadWithPromise() {
  return fetch('/user')
    .then((user) => fetch('/posts'))
    .then((posts) => fetch('/comments'))
    .catch((error) => console.error(error)); // 이전 단계의 응답에 접근하기 번거롭다
}

// OK: async/await
async function loadWithAsync() {
  try {
    const user = await fetch('/user');
    const posts = await fetch('/posts');
    const comments = await fetch('/comments');
    console.log(user, posts, comments); // 모든 값에 접근 가능
  } catch (error) {
    console.error(error);
  }
}
```

✅ `async`/`await`는 코드 순서와 실행 순서가 같고, `try`/`catch`로 오류를 처리할 수 있다.

## 2. 병렬 요청과 타입 추론: `Promise.all`

서로 의존하지 않는 요청은 `Promise.all`로 동시에 보낸다. 각 값의 타입도 추론된다.

```ts
async function loadAll() {
  const [user, posts, comments] = await Promise.all([
    fetch('/user'),
    fetch('/posts'),
    fetch('/comments'),
  ]);
  user; // 타입: Response
  posts; // 타입: Response
  comments; // 타입: Response
}
```

콜백으로 병렬 처리를 하면 개수를 직접 세고 타입도 직접 선언해야 한다.

```ts
declare function fetchURL(url: string, callback: (response: string) => void): void;

// X: 상태 관리 코드가 늘어난다
function loadAllWithCallback() {
  const urls = ['/user', '/posts', '/comments'];
  const responses: string[] = []; // 직접 타입 선언
  let done = 0;

  urls.forEach((url, i) => {
    fetchURL(url, (response) => {
      responses[i] = response;
      done++;
      if (done === urls.length) {
        console.log(responses);
      }
    });
  });
}
```

✅ `Promise.all`은 `await`와 조합하면 타입 구문 없이 각 결과의 타입이 흐른다.

## 3. `Promise.race`로 타임아웃 만들기

`Promise.race`는 가장 먼저 끝난 Promise의 결과를 따른다.

```ts
function timeout(ms: number): Promise<never> {
  return new Promise((resolve, reject) => {
    setTimeout(() => reject(new Error('timeout')), ms);
  });
}

async function fetchWithTimeout(url: string, ms: number) {
  return Promise.race([fetch(url), timeout(ms)]); // 타입: Promise<Response>
}
```

- `timeout`의 반환 타입 `Promise<never>`는 정상 값을 돌려주지 않는다는 뜻이다.
- `Response | never`는 `Response`가 되므로 반환 타입이 `Promise<Response>`로 추론된다.

✅ `never`는 유니온에서 사라지기 때문에, 타입 구문 없이도 원하는 타입이 나온다.

## 4. Promise를 직접 만들기보다 async 함수 사용하기

선택할 수 있다면 `new Promise`보다 `async` 함수를 사용한다.

```ts
// Promise를 반환하는 일반 함수
function getNumber1(): Promise<number> {
  return Promise.resolve(42);
}

// OK: async 함수는 항상 Promise를 반환한다
async function getNumber2() {
  return 42; // 반환 타입: Promise<number>
}
```

Promise를 반환해도 이중으로 감싸지지 않는다.

```ts
async function getJSON(url: string) {
  const response = await fetch(url);
  return response.json(); // 반환 타입: Promise<any> (Promise<Promise<any>>가 아님)
}
```

✅ `async` 함수는 더 간결하며, 반환값이 항상 Promise임을 보장한다. `setTimeout` 같은 콜백 API를 감쌀 때만 `new Promise`를 쓴다.

## 5. 함수는 항상 동기이거나 항상 비동기여야 한다

캐시가 있으면 콜백을 즉시 호출하는 함수는 동기와 비동기가 섞인다.

```ts
declare function fetchURL(url: string, callback: (response: string) => void): void;

const cache: { [url: string]: string } = {};

// X: 캐시 여부에 따라 동기/비동기가 달라진다
function fetchWithCache(url: string, callback: (text: string) => void) {
  if (url in cache) {
    callback(cache[url]); // 동기 호출
  } else {
    fetchURL(url, (text) => {
      cache[url] = text;
      callback(text); // 비동기 호출
    });
  }
}

let requestStatus: 'loading' | 'success' | 'error';

function getUser(userId: string) {
  fetchWithCache(`/user/${userId}`, () => {
    requestStatus = 'success';
  });
  requestStatus = 'loading'; // 캐시가 있으면 'success'를 다시 덮어쓴다
}
```

`async` 함수로 바꾸면 캐시가 있어도 항상 비동기로 동작한다.

```ts
const cache2: { [url: string]: string } = {};

// OK: 항상 비동기
async function fetchWithCache2(url: string) {
  if (url in cache2) {
    return cache2[url];
  }
  const response = await fetch(url);
  const text = await response.text();
  cache2[url] = text;
  return text;
}

let requestStatus2: 'loading' | 'success' | 'error';

async function getUser2(userId: string) {
  requestStatus2 = 'loading';
  await fetchWithCache2(`/user/${userId}`);
  requestStatus2 = 'success'; // OK: 순서가 보장된다
}
```

✅ `async` 함수는 값을 바로 반환해도 `await` 이후의 코드는 비동기로 실행되므로, 동작이 일관된다.

## 핵심 정리

> 콜백보다 Promise와 `async`/`await`를 사용하면 코드가 간결해지고 타입 추론이 잘 된다.
> 함수는 항상 동기 또는 항상 비동기로 만들며, `async`는 후자를 보장한다.

- 독립적인 요청은 `Promise.all`, 타임아웃은 `Promise.race`를 사용한다.
- `new Promise`는 콜백 API를 감쌀 때처럼 꼭 필요한 경우에만 쓴다.
- `fetch`는 HTTP 404, 500 응답에서 reject되지 않으므로 실무에서는 `response.ok`를 확인한다.
