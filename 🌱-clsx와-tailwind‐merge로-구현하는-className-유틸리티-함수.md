# 소개

React와 Tailwind CSS를 함께 사용할 때 클래스명을 관리하려면 몇 가지 도구가 필요하다. 대표적으로 `clsx`와 `tailwind-merge`가 있다. 이 둘을 조합해 편리한 유틸 함수를 만들 수 있다.

## 필요한 라이브러리

먼저 필요한 의존성을 설치한다.

```bash
npm install clsx tailwind-merge
```

- `clsx`: 조건부 클래스명 처리를 위한 유틸리티 라이브러리
- `tailwind-merge`: Tailwind CSS 클래스 충돌을 해결해주는 라이브러리

### clsx

`clsx`는 다양한 형식의 조건부 클래스명을 처리할 수 있다.

```tsx
// 배열, 객체, 조건부 표현식 등 다양한 입력 처리
clsx('default', { active: isActive }, ['additional', isExtra && 'extra'])
```

### tailwind-merge

`tailwind-merge`는 Tailwind CSS 클래스 간의 충돌을 스마트하게 해결해주는 라이브러리다. 특히 React나 Vue 같은 컴포넌트 기반 UI 개발에서 재사용 가능한 컴포넌트를 만들 때 매우 유용하다.

예를 들어, 기본 스타일이 있는 재사용 가능한 입력 컴포넌트를 만드는 경우를 살펴보자.

```tsx
// tailwind-merge 없이 구현한 경우
function Input(props) {
    const className = `border rounded px-2 py-1 ${props.className || ''}`
    return <input {...props} className={className} />
}

// 특정 상황에서 패딩을 변경하고 싶은 경우
function CustomInput(props) {
    return (
        <Input
            {...props}
            className="p-3" // 패딩만 변경하고 싶음
        />
    )
}
```

이 경우 결과적으로 `border rounded px-2 py-1 p-3`라는 클래스가 생성되지만, CSS Cascade 방식 때문에 `p-3`이 무시된다. 클래스의 순서와 관계없이 `px-2`와 `py-1`을 제거하지 않는 한 `p-3` 스타일을 적용할 수 없다.

> CSS Cascade 방식에서는 같은 명시도(specificity)를 가진 스타일이 충돌할 때 CSS 파일에서 나중에 정의된 스타일이 우선적용된다.
**MDN Web Docs - Introducing the CSS Cascade: Cascading Order, 5. Order of appearance**
> 

`tailwind-merge`를 사용하면 이 문제를 쉽게 해결할 수 있다.

```tsx
function Input(props) {
    // twMerge를 사용하면 props.className이 충돌하는 클래스를 덮어쓸 수 있음
    const className = twMerge('border rounded px-2 py-1', props.className)
    return <input {...props} className={className} />
}
```

이제 `CustomInput`이 렌더링될 때, 클래스는 `border rounded p-3`가 되어 의도한 대로 패딩이 적용된다. 이는 `tailwind-merge`가 충돌하는 클래스를 자동으로 해결하고 나머지는 그대로 유지하기 때문이다.

## cn 함수 구현

두 라이브러리를 조합해 다음과 같이 `cn`(className merger) 함수를 구현할 수 있다.

```tsx
import { type ClassValue, clsx } from 'clsx'
import { twMerge } from 'tailwind-merge'

export function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
```

## 주요 기능과 장점

cn 함수의 큰 장점은 클래스 이름 충돌을 자동으로 해결해준다는 점이다. 예를 들어 다음과 같은 상황이 있다고 해보자.

```tsx
// cn 없이 사용할 경우
<div className={`p-4 ${className} text-red-500`}>
  {/* className으로 'p-8'이 전달되면?
     결과: "p-4 p-8 text-red-500"
     => 두 패딩이 충돌하고, 어떤 게 적용될지 CSS 우선순위에 따라 달라짐 */}
</div>

// cn 사용
<div className={cn("p-4", className, "text-red-500")}>
  {/* className으로 'p-8'이 전달되면?
     결과: "p-8 text-red-500"
     => tailwind-merge가 동일한 속성의 클래스를 자동으로 해결 */}
</div>
```

또한 조건부 스타일링을 더욱 깔끔하게 작성할 수 있다. 기존의 템플릿 리터럴 방식보다 가독성이 훨씬 좋아진다.

```tsx
// cn 없이 사용할 경우
<button className={`
  px-4 py-2 
  ${isActive ? 'bg-blue-500' : 'bg-gray-500'}
  ${isDisabled && 'opacity-50 cursor-not-allowed'}
`}>
  Click me
</button>

// cn 사용
<button className={cn(
  "px-4 py-2",
  isActive ? "bg-blue-500" : "bg-gray-500",
  isDisabled && "opacity-50 cursor-not-allowed"
)}>
  Click me
</button>
```

# references

https://github.com/dcastil/tailwind-merge/blob/v2.5.4/docs/what-is-it-for.md

https://developer.mozilla.org/en-US/docs/Web/CSS/Cascade#cascading_order