# 아이템30. 엄격하게 생성하고, 너그럽게 사용하기

> 함수의 **매개변수 타입은 넓게**, **반환 타입은 좁게** 설계한다.
> 입력은 다양한 형태를 허용하되, 출력은 하나의 정규화된 형태로 돌려주면 사용하기 편하다.

## 1. 원칙: 입력은 너그럽게, 출력은 엄격하게

매개변수가 느슨하면 호출하기 편하고, 반환 타입이 엄격하면 결과를 쓰기 편하다.

```ts
interface LngLat {
  lng: number;
  lat: number;
}

interface LonLat {
  lon: number;
  lat: number;
}

// 입력: 여러 형태를 허용
type LngLatLike = LngLat | LonLat | [number, number];
```

같은 위치를 세 가지 방식으로 전달할 수 있다.

```ts
declare function setCenter(center: LngLatLike): void;

setCenter({ lng: 127, lat: 37.5 }); // OK
setCenter({ lon: 127, lat: 37.5 }); // OK
setCenter([127, 37.5]); // OK
```

✅ 호출하는 쪽의 형태가 다양하다면, 매개변수 타입을 유니온으로 넓혀서 변환 부담을 없앤다.

## 2. 반환 타입까지 느슨하면 사용하기 불편하다

반환 타입을 입력과 같은 `LngLatLike`로 만들면, 호출자가 매번 형태를 판별해야 한다.

```ts
declare function getCenterLoose(): LngLatLike;

const center = getCenterLoose();
center.lat; // Error: '[number, number]'에는 'lat' 속성이 없음
```

반환 타입을 하나로 고정하면 바로 사용할 수 있다.

```ts
declare function getCenter(): LngLat;

getCenter().lat; // OK
getCenter().lng; // OK
```

✅ 반환 타입이 유니온이면 사용하는 쪽에서 매번 타입 좁히기가 필요하다.

## 3. 입력을 정규화하는 함수 만들기

느슨한 입력은 함수 안에서 한 번만 표준 형태로 변환한다.

```ts
function toLngLat(value: LngLatLike): LngLat {
  if (Array.isArray(value)) {
    const [lng, lat] = value; // 타입: [number, number]
    return { lng, lat };
  }
  if ('lon' in value) {
    return { lng: value.lon, lat: value.lat }; // 타입: LonLat
  }
  return value; // 타입: LngLat
}
```

- `Array.isArray`로 튜플을 먼저 걸러낸다.
- `in` 연산자로 `LonLat`과 `LngLat`을 구분한다.

✅ 정규화 함수 하나를 두면 나머지 코드는 표준 타입(`LngLat`)만 다루면 된다.

## 4. 선택적 속성은 입력에만 사용하기

일부 속성만 바꾸는 함수는 입력 타입에서 선택적 속성을 허용한다. 하지만 내부 상태와 반환 타입에서는 모든 속성이 채워져 있어야 한다.

```ts
// 출력용: 모든 속성이 필수
interface Camera {
  center: LngLat;
  zoom: number;
  bearing: number;
}

// 입력용: 모든 속성이 선택, center는 느슨한 타입 허용
interface CameraOptions {
  center?: LngLatLike;
  zoom?: number;
  bearing?: number;
}
```

```ts
let current: Camera = { center: { lng: 0, lat: 0 }, zoom: 1, bearing: 0 };

function setCamera(options: CameraOptions): void {
  current = {
    center: options.center ? toLngLat(options.center) : current.center,
    zoom: options.zoom ?? current.zoom,
    bearing: options.bearing ?? current.bearing,
  };
}

function getCamera(): Camera {
  return current;
}

setCamera({ zoom: 10 }); // OK: 일부만 전달
setCamera({ center: [127, 37.5], bearing: 90 }); // OK

getCamera().zoom.toFixed(1); // OK: zoom은 항상 number
```

반환 타입에 선택적 속성을 쓰면 호출자가 `undefined`를 처리해야 한다.

```ts
// X: 반환 타입이 느슨함
declare function getCameraLoose(): CameraOptions;

getCameraLoose().zoom.toFixed(1); // Error: 'zoom'이 undefined일 수 있음
```

✅ 선택적 속성은 입력 타입에, 필수 속성은 출력 타입에 둔다.

## 5. 입력과 출력 타입을 분리하는 방법

두 타입을 따로 쓰면 중복되므로, 유틸리티 타입으로 파생한다.

```ts
// 출력 타입에서 입력 타입을 만들기
type CameraOptions2 = Partial<Omit<Camera, 'center'>> & {
  center?: LngLatLike; // center만 느슨하게 교체
};

const options: CameraOptions2 = { zoom: 5, center: { lon: 127, lat: 37.5 } }; // OK
```

✅ 엄격한 출력 타입을 기준으로 입력 타입을 파생하면, 두 타입이 어긋나지 않는다.

## 핵심 정리

> 매개변수는 넓게, 반환 타입은 좁게 설계한다.
> 느슨한 입력은 한 번 정규화해서 내부에서는 엄격한 타입만 다룬다.

- 입력 타입은 유니온과 선택적 속성으로 넓히고, 반환 타입은 하나의 정규화된 형태로 고정한다.
- 입력이 느슨해질수록 정규화 함수가 필요하며, 이 함수가 변환 코드를 한곳에 모아 준다.
- 같은 타입을 입력과 출력에 함께 쓰고 있다면, 분리할 수 있는지 먼저 검토한다.
