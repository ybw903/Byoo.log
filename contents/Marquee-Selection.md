---
title: "React로 사각형 드래그 선택(마퀴) 만들고 드래그 앤 드롭 보드에 적용하기"
date: "2026-10-12"
tags: ["React", "Pointer Events", "dnd-kit", "UX"]
summary: "사각형을 그려 여러 카드를 한 번에 고르는 마퀴 선택을 단계별로 만들고, 드래그 앤 드롭이 있는 보드에 적용할 때 필요한 처리를 예제 코드와 화면으로 설명합니다."
---

파일 탐색기에서 빈 곳을 누른 채 끌면 사각형이 그려지고, 그 안에 위치한 파일이 한꺼번에 선택됩니다. 이런 사각형 드래그 선택을 **마퀴(marquee) 선택**이라고 부릅니다.

> 출처: [위키백과(영문) - Marching ants](https://en.wikipedia.org/wiki/Marching_ants). 선택 영역의 테두리가 움직이는 효과를 설명하는 문서로, 이 효과가 극장 간판(marquee)의 움직이는 조명과 닮아 "marquee selection"이라고도 부른다고 소개합니다.

이 글은 두 부분으로 나뉩니다.

- **1부**에서는 드래그 앤 드롭이 없는 평범한 목록에 마퀴 선택을 만듭니다.
- **2부**에서는 완성한 마퀴를 드래그 앤 드롭이 있는 보드에 적용합니다.

예제는 이 글을 위해 새로 만든 할 일 목록입니다. React의 `useState`와 `useRef`를 써 본 적이 있다면 따라올 수 있도록, 브라우저 API는 나올 때마다 설명합니다. 전체 코드는 [글 끝](#전체-코드)에 있습니다.

화면 이미지는 예제를 실제로 실행해 캡처한 것입니다. **빨간 점은 드래그를 시작한 곳, 화살표는 현재 포인터 위치**이며 설명을 위해 덧그렸습니다. 색과 여백을 정하는 스타일 코드는 본문에서 생략했습니다.

---

## 1부. 마퀴 선택 만들기

체크박스가 있는 할 일 목록에서 시작합니다. 카드가 많아지면 하나씩 누르기 번거로우니, 사각형을 그려 한 번에 선택하게 만들겠습니다.

![체크박스가 있는 할 일 카드 다섯 개가 세로로 놓인 목록](/images/Marquee-Selection-01-list.png)

### 1. 사각형 그리기

마우스, 터치, 펜 입력을 하나로 다루는 브라우저 이벤트를 **포인터 이벤트**라고 합니다. 사각형을 그리는 데는 세 가지 이벤트가 필요합니다.

1. `pointerdown`: 누른 위치를 시작점으로 기억합니다.
2. `pointermove`: 시작점과 현재 위치로 사각형을 만듭니다.
3. `pointerup`: 사각형을 지웁니다.

먼저 점과 사각형의 타입을 정하고, 두 점으로 사각형을 만드는 함수를 작성합니다. 오른쪽 아래뿐 아니라 왼쪽 위로도 끌 수 있으므로, 두 점 중 작은 값을 `left`와 `top`으로 씁니다.

```ts
// geometry.ts
export type Point = { x: number; y: number };
export type Rect = { left: number; top: number; width: number; height: number };

export function toRect(a: Point, b: Point): Rect {
  return {
    left: Math.min(a.x, b.x),
    top: Math.min(a.y, b.y),
    width: Math.abs(a.x - b.x),
    height: Math.abs(a.y - b.y),
  };
}
```

이제 이벤트에 연결합니다.

```tsx
import { useRef, useState } from 'react';
import type { PointerEvent, ReactNode } from 'react';
import { toRect, type Point, type Rect } from './geometry';

export function MarqueeArea({ children }: { children: ReactNode }) {
  const startRef = useRef<Point | null>(null);
  const [marquee, setMarquee] = useState<Rect | null>(null);

  // 화면 좌표를 영역의 왼쪽 위가 (0, 0)인 좌표로 바꾼다
  const getPoint = (event: PointerEvent<HTMLDivElement>): Point => {
    const bounds = event.currentTarget.getBoundingClientRect();
    return { x: event.clientX - bounds.left, y: event.clientY - bounds.top };
  };

  const onPointerDown = (event: PointerEvent<HTMLDivElement>) => {
    if (event.button !== 0) return; // 왼쪽 버튼만
    startRef.current = getPoint(event);
  };

  const onPointerMove = (event: PointerEvent<HTMLDivElement>) => {
    if (!startRef.current) return; // 누르지 않고 지나가는 중
    setMarquee(toRect(startRef.current, getPoint(event)));
  };

  const onPointerUp = () => {
    startRef.current = null;
    setMarquee(null);
  };

  return (
    <div
      className="area"
      onPointerDown={onPointerDown}
      onPointerMove={onPointerMove}
      onPointerUp={onPointerUp}
    >
      {children}
      {marquee && <div className="marquee" style={marquee} />}
    </div>
  );
}
```

- `getBoundingClientRect()`는 요소가 화면의 어디에 얼마만 한 크기로 있는지 알려 줍니다. 이벤트의 `clientX`, `clientY`는 브라우저 창을 기준으로 한 좌표라서, 영역의 시작 위치를 빼야 영역 안에서의 위치가 됩니다.
- 시작점은 화면에 그리는 값이 아니므로 `useRef`에 둡니다. 값이 바뀌어도 다시 렌더링하지 않습니다. 사각형은 화면에 그려야 하므로 `useState`에 둡니다.

사각형이 올바른 위치에 그려지려면 다음 스타일이 필요합니다.

```css
.area {
  position: relative; /* 사각형 위치의 기준 */
  user-select: none; /* 끄는 동안 글자가 선택되지 않게 한다 */
}

.marquee {
  position: absolute;
  border: 1px solid #2563eb;
  background: rgba(37, 99, 235, 0.16);
  pointer-events: none; /* 사각형이 포인터 이벤트를 가로채지 않게 한다 */
}
```

![목록 왼쪽 위에서 시작한 파란 사각형이 카드 세 개 위에 그려진 화면. 카드는 아직 선택되지 않음](/images/Marquee-Selection-02-draw.png)

사각형은 그려지지만 카드는 아직 선택되지 않습니다.

---

### 2. 사각형과 겹치는 카드 선택하기

어떤 요소가 어떤 카드인지 알 수 있도록 카드에 id를 적어 둡니다. `data-`로 시작하는 속성은 HTML 요소에 원하는 정보를 붙일 때 쓰는 표준 방법입니다.

```tsx
<div data-select-id="login">로그인 화면</div>
```

두 사각형은 가로 범위와 세로 범위가 **모두** 겹칠 때 겹친 것입니다.

```ts
export function overlaps(a: Rect, b: Rect): boolean {
  return (
    a.left < b.left + b.width &&
    b.left < a.left + a.width &&
    a.top < b.top + b.height &&
    b.top < a.top + a.height
  );
}
```

이 함수로 목록의 카드를 하나씩 확인해, 겹치는 카드의 id를 모읍니다.

```ts
export function findHits(area: HTMLElement, marquee: Rect): string[] {
  const bounds = area.getBoundingClientRect();
  const hits: string[] = [];

  area.querySelectorAll<HTMLElement>('[data-select-id]').forEach((element) => {
    const rect = element.getBoundingClientRect();
    const rectInArea = {
      left: rect.left - bounds.left,
      top: rect.top - bounds.top,
      width: rect.width,
      height: rect.height,
    };
    if (overlaps(marquee, rectInArea)) {
      hits.push(element.dataset.selectId!);
    }
  });
  return hits;
}
```

선택한 id를 담는 `selected`와 이를 바꾸는 `onSelect`는 부모가 `useState<Set<string>>`으로 관리하고 props로 넘겨줍니다. `pointermove`에서 사각형을 그린 다음 선택도 갱신합니다.

```ts
const rect = toRect(startRef.current, getPoint(event));
setMarquee(rect);
onSelect(new Set(findHits(event.currentTarget, rect)));
```

![사각형과 겹친 카드 세 개가 선택된 화면](/images/Marquee-Selection-03-select.png)

카드가 완전히 들어가지 않고 조금만 걸쳐도 선택됩니다. 위 화면의 "알림 설정"이 그런 경우입니다.

---

### 3. 기존 선택 유지하기

지금은 사각형을 그릴 때마다 선택을 통째로 바꿉니다. 그래서 드래그하기 전에 체크해 둔 카드가 풀립니다.

여기서는 마퀴를 기존 선택에 **더하는 동작**으로 정하겠습니다. 드래그를 시작할 때의 선택을 `baseline`에 저장해 두고, 매번 다음과 같이 계산합니다.

```
현재 선택 = 드래그 전 선택(baseline) + 지금 사각형과 겹치는 카드(hits)
```

```ts
// pointerdown: 드래그 전 선택을 저장한다
baselineRef.current = new Set(selected);

// pointermove: 저장해 둔 선택에 겹치는 카드를 더한다
const hits = findHits(event.currentTarget, rect);
onSelect(new Set([...baselineRef.current, ...hits]));
```

![로그인 화면을 체크한 뒤 사각형을 키우면 세 카드가 추가되고, 줄이면 추가된 카드 중 두 개만 해제되는 세 장면](/images/Marquee-Selection-04-baseline.png)

사각형을 줄이면 "프로필 수정"과 "파일 업로드"는 풀리지만, 처음부터 체크돼 있던 "로그인 화면"은 남습니다. 무엇을 더하고 뺄지 따로 추적하지 않아도 됩니다.

---

### 4. 클릭과 드래그 구분하기

이번에는 목록 헤더에 전체 선택 체크박스를 넣고, 헤더에서도 마퀴를 시작할 수 있게 하겠습니다. 헤더는 `<label>`이라서 어디를 눌러도 체크박스가 바뀝니다.

같은 자리에서 클릭과 드래그가 모두 동작해야 합니다.

![헤더를 클릭하면 카드 다섯 개가 모두 선택되고, 헤더에서 드래그하면 사각형과 겹친 두 개만 선택되는 화면 비교](/images/Marquee-Selection-05-click-drag.png)

먼저 체크박스와 버튼에서는 마퀴를 시작하지 않습니다. `closest()`는 자기 자신부터 부모 방향으로 올라가며 조건에 맞는 요소를 찾습니다.

```ts
const BLOCKED = 'input, button';

if ((event.target as Element).closest(BLOCKED)) return;
```

그 밖의 곳에서는 시작점만 기억해 두었다가, **5px 이상 움직였을 때** 마퀴를 시작합니다. 클릭할 때 손이 조금 흔들리는 정도는 무시하는 것입니다.

이 단계부터는 코드가 길어지므로 `useMarquee`라는 커스텀 훅으로 옮겼습니다. 시작점은 움직인 거리를 잴 화면 좌표(`screen`)와 사각형을 그릴 좌표(`content`)로 나눠 저장합니다.

```ts
const DRAG_THRESHOLD = 5;

const onPointerMove = (event: PointerEvent<HTMLDivElement>) => {
  const start = startRef.current;
  if (!start) return;
  pointerRef.current = { x: event.clientX, y: event.clientY };

  if (!isDraggingRef.current) {
    const distance = Math.hypot(
      event.clientX - start.screen.x,
      event.clientY - start.screen.y,
    );
    if (distance < DRAG_THRESHOLD) return; // 아직은 클릭일 수 있다

    isDraggingRef.current = true;
    baselineRef.current = new Set(selected);
    event.currentTarget.setPointerCapture(event.pointerId);
  }
  update(); // 사각형과 선택을 다시 계산한다
};
```

- `Math.hypot(가로, 세로)`는 두 점 사이의 직선거리를 구합니다.
- 3단계에서 `pointerdown`에 저장하던 `baseline`은 마퀴가 실제로 시작되는 시점에 저장합니다.
- `setPointerCapture()`는 이후의 포인터 이벤트를 이 요소가 계속 받도록 합니다. 덕분에 포인터가 목록 밖으로 나가도 드래그가 끊기지 않고, 밖에서 손을 떼도 `pointerup`을 받을 수 있습니다.

#### 드래그 뒤에 따라오는 클릭 막기

드래그를 마치고 손을 떼면 브라우저는 `pointerup`에 이어 `click`도 보낼 수 있습니다. 이 `click`이 목록 헤더의 `<label>`에 전달되면 전체 선택 체크박스가 바뀌고, **방금 마퀴로 고른 결과가 덮어써집니다.**

`setPointerCapture()`를 쓰면 `click`이 `<label>` 대신 포인터를 붙잡은 요소로 전달되기도 합니다. 다만 부수적인 효과에 기대기보다 의도를 코드로 드러내는 편이 안전하므로, 드래그 직후의 `click`을 직접 막습니다.

```ts
const onPointerUp = () => {
  ignoreClickRef.current = isDraggingRef.current; // 드래그였다면 다음 클릭은 무시
  finish();
};

const onClickCapture = (event: MouseEvent<HTMLDivElement>) => {
  if (!ignoreClickRef.current) return;
  ignoreClickRef.current = false;
  event.preventDefault(); // 체크박스가 바뀌는 기본 동작을 막는다
  event.stopPropagation(); // 안쪽 요소로 전달하지 않는다
};
```

이벤트는 바깥 요소에서 안쪽으로 내려갔다가(캡처 단계) 다시 바깥으로 올라옵니다(버블 단계). `onClick`은 올라올 때, `onClickCapture`는 내려갈 때 실행됩니다. 안쪽 요소의 클릭 핸들러보다 먼저 막아야 하므로 `onClickCapture`를 씁니다.

드래그 뒤에 `click`이 오지 않는 경우도 있습니다. 이때 표시가 남아 있으면 다음번 진짜 클릭이 무시되므로, `pointerdown`에서 `ignoreClickRef`를 `false`로 되돌립니다.

---

### 5. 스크롤되는 목록 지원하기

목록의 높이를 고정하고 안쪽만 스크롤되게 바꾸겠습니다. 요소 두 개를 나눠 씁니다.

```tsx
<div {...containerProps}>            {/* 바깥: 포인터 이벤트를 받는다 */}
  <label>...</label>                 {/* 스크롤되지 않는 헤더 */}

  <div {...viewportProps} style={{ position: 'relative', overflowY: 'auto' }}>
    {/* 카드 목록 */}
    {marquee && <div className="marquee" style={marquee} />}
  </div>
</div>
```

헤더에서도 드래그를 시작해야 하므로 이벤트는 바깥에서 받고, 사각형은 안쪽 스크롤 영역에 그립니다. 앞으로 이 영역을 `viewport`라고 부르겠습니다.

#### 화면 좌표가 아니라 내용 좌표로

이벤트에서 얻는 `clientX`, `clientY`는 **화면 좌표**입니다. 이 값을 시작점으로 저장하면 드래그 도중 스크롤할 때 문제가 생깁니다. 카드는 위로 올라가는데 시작점은 화면의 같은 자리에 남기 때문입니다.

![같은 거리를 스크롤했을 때 화면 좌표에서는 시작 카드인 검색 기능의 선택이 풀리고, 내용 좌표에서는 유지되는 화면 비교](/images/Marquee-Selection-06-scroll.png)

②에서는 처음에 고른 "검색 기능"이 사각형에서 빠졌고, ③에서는 사각형이 내용과 함께 움직여 그대로 남았습니다.

③처럼 만들려면 스크롤 영역에 담긴 내용의 맨 위를 0으로 하는 **내용 좌표**가 필요합니다.

```
내용 좌표 = 화면 좌표 - 스크롤 영역의 시작 위치 + 스크롤한 거리
```

예를 들어 스크롤 영역이 화면 위에서 100px 지점에 있고, 내용을 300px 스크롤했다고 하겠습니다. 화면의 150px 지점을 누르면 내용 좌표는 `150 - 100 + 300 = 350`입니다.

```ts
const clamp = (value: number, min: number, max: number) =>
  Math.min(Math.max(value, min), max);

function toContentPoint(viewport: HTMLElement, screen: Point): Point {
  const bounds = viewport.getBoundingClientRect();
  return {
    x: clamp(screen.x - bounds.left, 0, viewport.clientWidth) + viewport.scrollLeft,
    y: clamp(screen.y - bounds.top, 0, viewport.clientHeight) + viewport.scrollTop,
  };
}
```

`clamp`는 값을 정해진 범위 안에 머물게 하는 함수입니다. 포인터가 목록 밖으로 나가도 사각형은 스크롤 영역 안에 머물러야 합니다. 이 제한이 없으면 사각형이 내용보다 아래로 길어지면서 스크롤할 수 있는 높이까지 늘어납니다.

#### 가장자리에서 자동 스크롤

한 화면에 보이지 않는 카드까지 고르려면 드래그하는 동안 스크롤도 되어야 합니다. 포인터가 위아래 가장자리 40px 안에 들어오면 자동으로 스크롤하고, 가장자리에 가까울수록 속도를 높입니다.

```ts
const SCROLL_EDGE = 40;
const SCROLL_MAX_SPEED = 12;

/** 위로 스크롤하면 음수, 아래로 스크롤하면 양수, 가장자리가 아니면 0 */
function getScrollSpeed(viewport: HTMLElement, pointerY: number): number {
  const { top, bottom } = viewport.getBoundingClientRect();
  const speedAt = (distance: number) =>
    Math.ceil((1 - Math.max(distance, 0) / SCROLL_EDGE) * SCROLL_MAX_SPEED);

  if (pointerY - top < SCROLL_EDGE) return -speedAt(pointerY - top);
  if (bottom - pointerY < SCROLL_EDGE) return speedAt(bottom - pointerY);
  return 0;
}
```

가장자리까지 20px 남았다면 절반 속도인 6px, 가장자리에 닿았다면 최대 속도인 12px씩 움직입니다.

이 함수를 `requestAnimationFrame`으로 반복해서 호출합니다. 브라우저가 다음 화면을 그리기 직전에 함수를 실행해 주는 API입니다.

```ts
const autoScroll = () => {
  const viewport = viewportRef.current;
  if (!viewport) return;
  viewport.scrollTop += getScrollSpeed(viewport, pointerRef.current.y);
  frameRef.current = requestAnimationFrame(autoScroll);
};
```

여기서 놓치기 쉬운 점이 있습니다. 포인터를 가장자리에 **가만히 두면** `pointermove`가 발생하지 않습니다. 하지만 내용은 계속 스크롤되므로 사각형도 계속 커져야 합니다. 그래서 스크롤 영역의 `onScroll`에서도 `update()`를 호출합니다. 자동 스크롤과 마우스 휠 스크롤을 한 번에 처리할 수 있습니다.

![드래그를 시작해 아래쪽 가장자리로 옮기면 자동으로 스크롤되고, 손을 뗀 뒤 맨 위로 돌아가도 앞의 카드가 선택돼 있는 세 장면](/images/Marquee-Selection-07-autoscroll.png)

#### 화면 밖으로 밀려난 카드도 판정하기

"화면에 보이는 카드만 고른다"고 정하면 자동 스크롤과 맞지 않습니다. 아래로 스크롤하는 순간 위로 밀려난 카드의 선택이 풀리기 때문입니다.

따라서 카드의 위치도 내용 좌표로 바꿔 비교합니다. **사각형과 겹치면 지금 화면에 보이는지와 상관없이 선택합니다.** 2단계의 `findHits()`에 스크롤한 거리를 더하면 됩니다.

```ts
function findHits(viewport: HTMLElement, marquee: Rect): string[] {
  const bounds = viewport.getBoundingClientRect();
  const hits: string[] = [];

  viewport.querySelectorAll<HTMLElement>('[data-select-id]').forEach((element) => {
    const rect = element.getBoundingClientRect();
    const rectInContent = {
      left: rect.left - bounds.left + viewport.scrollLeft,
      top: rect.top - bounds.top + viewport.scrollTop,
      width: rect.width,
      height: rect.height,
    };
    if (overlaps(marquee, rectInContent)) {
      hits.push(element.dataset.selectId!);
    }
  });
  return hits;
}
```

이 방식은 카드가 모두 DOM에 있다는 전제로 동작합니다. 보이는 카드만 렌더링하는 가상 스크롤을 쓴다면 카드의 위치를 데이터로 계산해야 합니다.

#### 달라졌을 때만 갱신하기

포인터가 움직여도 겹치는 카드는 그대로인 경우가 많습니다. 직전 결과와 같으면 선택을 갱신하지 않아서 불필요한 렌더링을 줄입니다.

```ts
const hits = findHits(viewport, rect);
const hitsKey = hits.join(' ');
if (hitsKey === lastHitsRef.current) return; // 달라진 것이 없다

lastHitsRef.current = hitsKey;
onSelect(new Set([...baselineRef.current, ...hits]));
```

여기까지가 드래그 앤 드롭이 없는 화면에서 쓸 수 있는 마퀴 선택입니다.

---

## 2부. 드래그 앤 드롭 보드에 적용하기

이제 완성한 마퀴를 할 일 보드에 넣어 보겠습니다.

![할 일, 진행 중, 완료 컬럼에 체크박스가 있는 카드가 놓인 보드](/images/Marquee-Selection-08-board.png)

- 카드를 다른 컬럼으로 끌어다 놓으면 상태가 바뀝니다.
- 선택한 카드는 버튼을 눌러 한꺼번에 옮길 수도 있습니다.

카드를 옮기는 기능은 React용 드래그 앤 드롭 라이브러리인 dnd-kit으로 만들었습니다. `useDraggable`이 돌려주는 `ref`를 요소에 연결하면 그 요소를 끌 수 있습니다.

```tsx
import { useDraggable } from '@dnd-kit/react';

function CardView({ card }: { card: Card }) {
  const { ref } = useDraggable({ id: card.id });
  return <div ref={ref} data-select-id={card.id}>{card.title}</div>;
}
```

마퀴 코드는 dnd-kit의 API를 쓰지 않으므로 다른 라이브러리를 쓰는 화면에도 적용할 수 있습니다. dnd-kit이 궁금하다면 [이전 글](/Dnd-Kit-React-Migration)을 참고해 주세요.

### 6. 카드 드래그와 마퀴 구분하기

1부의 마퀴를 그대로 넣으면 **카드를 끌 때 마퀴도 함께 시작됩니다.** 카드 전체가 이미 드래그 손잡이이기 때문입니다.

![구분하기 전에는 카드를 끌 때 원래 자리에 마퀴가 그려지고 카드가 선택되지만, 구분한 뒤에는 카드만 움직이는 화면 비교](/images/Marquee-Selection-09-conflict.png)

위쪽 화면에서는 "로그인 화면" 카드를 옮기는 중인데, 원래 자리에 마퀴가 그려지고 카드까지 체크됐습니다.

그래서 **어디서 시작했는지**로 구분합니다. 카드에서 시작한 드래그는 라이브러리에 맡기고, 빈 곳에서 시작한 드래그만 마퀴로 다룹니다. 마퀴를 시작하면 안 되는 요소에 `data-no-marquee`라는 표시를 답니다.

```tsx
<div ref={ref} data-select-id={card.id} data-no-marquee>
  {card.title}
</div>
```

그리고 4단계에서 만든 `BLOCKED`에 이 표시를 추가합니다. 마퀴 훅에서 바꿀 곳은 이 한 줄뿐입니다.

```ts
const BLOCKED = 'input, button, [data-no-marquee]';
```

카드 안의 글자나 아이콘을 눌러도 `closest()`가 바깥의 카드를 찾으므로 마퀴가 시작되지 않습니다.

클래스 이름으로도 판정할 수 있지만, 스타일을 고치다가 이름이 바뀌면 판정도 깨집니다. 역할을 나타내는 속성을 따로 두는 편이 안전합니다.

---

## 테스트

`toRect()`나 `overlaps()`처럼 숫자만 계산하는 함수는 단위 테스트로 확인할 수 있습니다. 왼쪽 위로 끌었을 때, 두 사각형이 한쪽 방향으로만 겹칠 때를 각각 작성합니다.

반면 마퀴 전체 동작은 실제 브라우저에서 확인해야 합니다. 단위 테스트에서 자주 쓰는 jsdom은 브라우저를 흉내 낼 뿐 요소의 위치와 크기를 계산하지 않습니다. `getBoundingClientRect()`의 값이 모두 0이라 겹침을 판정할 수 없습니다. 이럴 때는 Playwright처럼 실제 브라우저를 조작하는 도구를 씁니다.

이때 주의할 점이 두 가지 있습니다.

- **클릭으로는 나올 수 없는 결과를 확인합니다.** 컬럼 헤더에서 시작해 모든 카드를 덮으면, 마퀴가 동작하지 않고 헤더만 클릭돼도 똑같이 전체가 선택됩니다. 일부 카드만 덮어야 마퀴가 동작했는지 구분할 수 있습니다.
- **누르려는 지점이 다른 요소에 가려지지 않았는지 확인합니다.** 상단에 고정된 메뉴가 있다면, 스크롤한 뒤 대상이 그 아래에 가려질 수 있습니다. 대상을 화면 가운데로 옮기고 나서 좌표를 잽니다.

---

## 마치며

마퀴 선택에서 사각형을 그리는 코드는 일부일 뿐입니다. 대부분은 기존 기능과 함께 동작하도록 만드는 데 필요한 코드입니다.

1부에서는 마퀴 자체를 만들었습니다.

- 드래그 전 선택을 저장해 두고 **겹치는 카드를 더하는 방식으로** 선택을 계산했습니다.
- **움직인 거리로 클릭과 드래그를 구분하고, 드래그 뒤의 클릭을 막았습니다.**
- 스크롤해도 어긋나지 않도록 **시작점, 사각형, 카드 위치를 모두 내용 좌표로** 계산했습니다.

2부에서는 드래그 앤 드롭 보드에 맞췄습니다.

- 카드를 끄는 동작과 겹치지 않도록 **시작 지점으로 역할을 나눴습니다.**

마퀴를 먼저 독립된 기능으로 완성해 두면, 드래그 앤 드롭이 있는 화면에 넣을 때는 "어디서 시작했는가"만 추가로 판단하면 됩니다.

---

## 전체 코드

1부에서 만든 스크롤 목록을 실행할 수 있는 코드입니다. `BLOCKED`에는 2부에서 추가한 `[data-no-marquee]`도 넣어 두었으므로, 드래그 앤 드롭 보드에서도 같은 훅을 쓸 수 있습니다.

### useMarquee.ts

```ts
import { useEffect, useRef, useState } from 'react';
import type { MouseEvent, PointerEvent } from 'react';

const DRAG_THRESHOLD = 5; // 이만큼 움직여야 드래그로 본다
const SCROLL_EDGE = 40; // 가장자리에서 이 거리 안이면 자동 스크롤
const SCROLL_MAX_SPEED = 12; // 한 프레임에 움직이는 최대 거리
const BLOCKED = 'input, button, [data-no-marquee]'; // 여기서는 마퀴를 시작하지 않는다

type Point = { x: number; y: number };
type Rect = { left: number; top: number; width: number; height: number };

const clamp = (value: number, min: number, max: number) =>
  Math.min(Math.max(value, min), max);

/** 화면 좌표 → 스크롤 영역의 내용 좌표 */
function toContentPoint(viewport: HTMLElement, screen: Point): Point {
  const bounds = viewport.getBoundingClientRect();
  return {
    x: clamp(screen.x - bounds.left, 0, viewport.clientWidth) + viewport.scrollLeft,
    y: clamp(screen.y - bounds.top, 0, viewport.clientHeight) + viewport.scrollTop,
  };
}

/** 두 점을 마주 보는 꼭짓점으로 하는 사각형 */
function toRect(a: Point, b: Point): Rect {
  return {
    left: Math.min(a.x, b.x),
    top: Math.min(a.y, b.y),
    width: Math.abs(a.x - b.x),
    height: Math.abs(a.y - b.y),
  };
}

function overlaps(a: Rect, b: Rect): boolean {
  return (
    a.left < b.left + b.width &&
    b.left < a.left + a.width &&
    a.top < b.top + b.height &&
    b.top < a.top + a.height
  );
}

/** 사각형과 겹치는 카드 id를 모두 모은다 */
function findHits(viewport: HTMLElement, marquee: Rect): string[] {
  const bounds = viewport.getBoundingClientRect();
  const hits: string[] = [];

  viewport.querySelectorAll<HTMLElement>('[data-select-id]').forEach((element) => {
    const rect = element.getBoundingClientRect();
    const rectInContent = {
      left: rect.left - bounds.left + viewport.scrollLeft,
      top: rect.top - bounds.top + viewport.scrollTop,
      width: rect.width,
      height: rect.height,
    };
    if (overlaps(marquee, rectInContent)) {
      hits.push(element.dataset.selectId!);
    }
  });
  return hits;
}

/** 위로 스크롤하면 음수, 아래로 스크롤하면 양수, 가장자리가 아니면 0 */
function getScrollSpeed(viewport: HTMLElement, pointerY: number): number {
  const { top, bottom } = viewport.getBoundingClientRect();
  const speedAt = (distance: number) =>
    Math.ceil((1 - Math.max(distance, 0) / SCROLL_EDGE) * SCROLL_MAX_SPEED);

  if (pointerY - top < SCROLL_EDGE) return -speedAt(pointerY - top);
  if (bottom - pointerY < SCROLL_EDGE) return speedAt(bottom - pointerY);
  return 0;
}

export function useMarquee(
  selected: Set<string>,
  onSelect: (next: Set<string>) => void,
) {
  const viewportRef = useRef<HTMLDivElement>(null);
  const [marquee, setMarquee] = useState<Rect | null>(null);

  const startRef = useRef<{ screen: Point; content: Point } | null>(null);
  const pointerRef = useRef<Point>({ x: 0, y: 0 });
  const isDraggingRef = useRef(false);
  const baselineRef = useRef(new Set<string>());
  const lastHitsRef = useRef('');
  const frameRef = useRef(0);
  const ignoreClickRef = useRef(false);

  // 드래그 도중 컴포넌트가 사라지면 자동 스크롤도 멈춘다
  useEffect(() => () => cancelAnimationFrame(frameRef.current), []);

  const update = () => {
    const viewport = viewportRef.current;
    const start = startRef.current;
    if (!viewport || !start || !isDraggingRef.current) return;

    const rect = toRect(start.content, toContentPoint(viewport, pointerRef.current));
    setMarquee(rect);

    const hits = findHits(viewport, rect);
    const hitsKey = hits.join(' ');
    if (hitsKey === lastHitsRef.current) return; // 달라진 것이 없다
    lastHitsRef.current = hitsKey;
    onSelect(new Set([...baselineRef.current, ...hits]));
  };

  const autoScroll = () => {
    const viewport = viewportRef.current;
    if (!viewport) return;
    viewport.scrollTop += getScrollSpeed(viewport, pointerRef.current.y);
    frameRef.current = requestAnimationFrame(autoScroll);
  };

  const finish = () => {
    cancelAnimationFrame(frameRef.current);
    startRef.current = null;
    isDraggingRef.current = false;
    setMarquee(null);
  };

  const onPointerDown = (event: PointerEvent<HTMLDivElement>) => {
    ignoreClickRef.current = false;
    const viewport = viewportRef.current;
    if (!viewport || event.button !== 0) return; // 왼쪽 버튼만
    if ((event.target as Element).closest(BLOCKED)) return;

    const screen = { x: event.clientX, y: event.clientY };
    startRef.current = { screen, content: toContentPoint(viewport, screen) };
  };

  const onPointerMove = (event: PointerEvent<HTMLDivElement>) => {
    const start = startRef.current;
    if (!start) return;
    pointerRef.current = { x: event.clientX, y: event.clientY };

    if (!isDraggingRef.current) {
      const distance = Math.hypot(
        event.clientX - start.screen.x,
        event.clientY - start.screen.y,
      );
      if (distance < DRAG_THRESHOLD) return; // 아직은 클릭일 수 있다

      isDraggingRef.current = true;
      baselineRef.current = new Set(selected);
      lastHitsRef.current = '';
      event.currentTarget.setPointerCapture(event.pointerId);
      frameRef.current = requestAnimationFrame(autoScroll);
    }
    update();
  };

  const onPointerUp = () => {
    ignoreClickRef.current = isDraggingRef.current;
    finish();
  };

  const onClickCapture = (event: MouseEvent<HTMLDivElement>) => {
    if (!ignoreClickRef.current) return;
    ignoreClickRef.current = false;
    event.preventDefault();
    event.stopPropagation();
  };

  return {
    marquee,
    containerProps: {
      onPointerDown,
      onPointerMove,
      onPointerUp,
      onPointerCancel: finish,
      onClickCapture,
    },
    viewportProps: { ref: viewportRef, onScroll: update },
  };
}
```

### Column.tsx

```tsx
import { useMarquee } from './useMarquee';

type Card = { id: string; title: string; columnId: string };

type Props = {
  cards: Card[];
  selected: Set<string>;
  onSelect: (next: Set<string>) => void;
};

export function Column({ cards, selected, onSelect }: Props) {
  const { marquee, containerProps, viewportProps } = useMarquee(selected, onSelect);

  const toggle = (id: string) => {
    const next = new Set(selected);
    if (!next.delete(id)) next.add(id); // 있으면 빼고, 없으면 넣는다
    onSelect(next);
  };

  const toggleAll = () => {
    const isAllSelected = cards.every((card) => selected.has(card.id));
    onSelect(new Set(isAllSelected ? [] : cards.map((card) => card.id)));
  };

  return (
    <div {...containerProps} style={{ width: 240, userSelect: 'none' }}>
      <label style={{ display: 'block', padding: 12 }}>
        <input
          type="checkbox"
          checked={cards.every((card) => selected.has(card.id))}
          onChange={toggleAll}
        />
        할 일 전체 선택
      </label>

      <div
        {...viewportProps}
        style={{ position: 'relative', height: 320, overflowY: 'auto' }}
      >
        {cards.map((card) => (
          <div
            key={card.id}
            data-select-id={card.id}
            style={{ margin: 12, padding: 12, border: '1px solid #ccc' }}
          >
            <input
              type="checkbox"
              checked={selected.has(card.id)}
              onChange={() => toggle(card.id)}
            />
            {card.title}
          </div>
        ))}

        {marquee && (
          <div
            style={{
              ...marquee,
              position: 'absolute',
              boxSizing: 'border-box',
              border: '1px solid #3b82f6',
              background: 'rgba(59, 130, 246, 0.15)',
              pointerEvents: 'none',
            }}
          />
        )}
      </div>
    </div>
  );
}
```
