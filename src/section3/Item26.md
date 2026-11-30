# 아이템26. 함수형 기법과 라이브러리로 타입 흐름 유지하기

> 반복문 대신 `map`, `filter`, `reduce` 같은 함수형 기법과 Lodash 같은 라이브러리를 쓰면 **타입 정보가 끊기지 않고 흘러간다**.
> 직접 구현한 반복문은 타입 선언과 단언이 늘지만, 내장 함수와 라이브러리는 타입 추론이 대신해 준다.

## 1. 반복문으로 객체 만들기

CSV 문자열을 파싱해서 객체 배열로 만드는 예제로 비교한다.

```ts
const csvData = 'name,age\nKim,30\nLee,25';
const rawRows = csvData.split('\n');
const headers = rawRows[0].split(',');
```

반복문 방식은 중간 변수에 타입을 직접 달아야 한다.

```ts
// X: 반복문 + 직접 타입 선언
const rowsLoop: { [column: string]: string }[] = [];
for (const row of rawRows.slice(1)) {
  const values = row.split(',');
  const rowObj: { [column: string]: string } = {};
  for (let i = 0; i < headers.length; i++) {
    rowObj[headers[i]] = values[i];
  }
  rowsLoop.push(rowObj);
}
```

✅ 반복문은 코드가 길고, 결과 타입을 개발자가 직접 선언해야 한다.

## 2. 함수형 기법으로 바꾸기

`map`과 `reduce`를 쓰면 코드가 짧아지고 타입도 추론된다.

```ts
// OK: map + reduce
const rowsFn = rawRows.slice(1).map((rowStr) =>
  rowStr
    .split(',')
    .reduce(
      (row, val, i) => (row[headers[i]] = val, row),
      {} as { [column: string]: string } // 초깃값에만 타입 단언
    )
);
// 타입: { [column: string]: string }[]
```

- 변수 선언과 `push`가 사라지고 표현식 하나로 끝난다.
- 결과 타입은 `reduce`의 초깃값에서 추론된다.

✅ 함수형 기법은 입력에서 출력으로 타입이 이어지므로 중간 선언이 줄어든다.

## 3. 라이브러리로 더 간결하게

Lodash의 `zipObject`는 키 배열과 값 배열을 묶어 객체를 만들어 준다.

```ts
import _ from 'lodash';

// OK: 선언과 단언이 모두 사라짐
const rowsLodash = rawRows
  .slice(1)
  .map((rowStr) => _.zipObject(headers, rowStr.split(',')));
// 타입: _.Dictionary<string>[]
```

✅ 라이브러리는 이미 타입이 정의되어 있으므로 별도 단언 없이 타입이 흐른다.

## 4. 타입 흐름이 이어지는 이유

복잡한 변환에서 차이가 크게 드러난다. 선수 목록을 팀별로 묶어 연봉 상위 선수를 뽑는 예제다.

```ts
interface Player {
  name: string;
  team: string;
  salary: number;
}

declare const rosters: { [team: string]: Player[] };
```

### 반복문 방식

```ts
// X: 중간 변수마다 타입을 직접 선언
const allPlayers: Player[] = [];
for (const players of Object.values(rosters)) {
  allPlayers.push(...players);
}

const sorted = allPlayers.sort((a, b) => b.salary - a.salary);
const bestPaid: Player[] = [];
const seen = new Set<string>();
for (const p of sorted) {
  if (!seen.has(p.team)) {
    seen.add(p.team);
    bestPaid.push(p);
  }
}
```

### 함수형 + Lodash 방식

```ts
// OK: 체이닝으로 타입이 이어짐
const bestPaid2 = _(rosters)
  .values() // Player[][]
  .flatten() // Player[]
  .sortBy((p) => -p.salary) // Player[]
  .groupBy((p) => p.team) // Dictionary<Player[]>
  .mapValues((players) => players[0]) // Dictionary<Player>
  .values() // Player[]
  .value(); // Player[]
```

- 각 단계의 입력과 출력 타입이 추론되어 중간 선언이 필요 없다.
- 단계마다 타입을 확인하면서 읽을 수 있다.

✅ 체이닝은 매 단계에서 타입이 이어져 복잡한 변환도 타입 선언 없이 안전하다.

## 5. 내장 함수 활용하기

최신 표준 라이브러리에도 비슷한 함수가 있다. 라이브러리 없이 쓸 수 있다면 내장 함수를 우선한다.

```ts
const nested = [[1, 2], [3, 4]];

const flat = nested.flat(); // OK: 타입 number[]
const total = flat.reduce((a, b) => a + b, 0); // OK: number

const entries = Object.entries({ a: 1, b: 2 }); // 타입: [string, number][]
const obj = Object.fromEntries(entries); // OK: { [k: string]: number }
```

⚠️ `Array.prototype.flat`, `Object.fromEntries` 등은 `tsconfig.json`의 `lib`(또는 `target`)에 해당 버전이 포함되어야 타입이 인식된다.

✅ 새 내장 함수를 쓸 때는 `lib` 설정을 확인하고, 타입 선언이 없으면 직접 반복문을 쓰는 대신 선언을 보강한다.

## 핵심 정리

> 반복문보다 `map`·`reduce`·`flat` 같은 함수형 기법과 Lodash 같은 라이브러리를 쓰면 타입이 끊기지 않고 흐른다.
> 직접 반복문을 짜면 타입 선언과 단언이 늘어나고 실수할 여지도 커진다.

- 변환 코드를 짤 때는 반복문과 변수 선언보다 표현식과 체이닝을 먼저 고려한다.
- `reduce`에서는 초깃값에만 타입 단언을 쓰고, 나머지는 추론에 맡긴다.
- 라이브러리는 타입 선언 파일(`@types/lodash` 등)이 있어야 타입이 흐르므로 함께 설치한다.
