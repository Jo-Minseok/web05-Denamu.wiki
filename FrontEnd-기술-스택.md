<h1>코드 관련</h1>
<h3>DX Settings</h3>
<a href="https://eslint.org"><h3>ESlint</h3></a>
<a href="https://prettier.io"><h3>Prettier</h3></a>

<h1>Package manager</h1>
<b>npm</b> 사용예정

<h1>Module bundler</h1>
<b>Vite (React, TypeScript + SWC)</b>

<h1>Language</h1>
<b>TypeScript</b>

<h1>State management</h1>
<b>Zustand + React Query</b>

<h1>Data fetching</h1>
<b>axios</b>
<details>
<summary>axios 선정이유</summary>
<div>
axios vs fetch

- axios는 반환값이 json이므로 따로 변환과정이 필요가 없어짐
- 예외처리가 간편함
- axios는 따로 라이브러리를 추가해야하고 fetch는 기본적으로 들어가있음

→ 좀 더 빠른 개발을 위해 axios선정
</div>
</details>
<h1>Routing</h1>
<b>react router</b>

<h1>CSS Styling & Animation</h1>
<b>Tailwind CSS</b>
<b>framer motion + claude</b>
<details>
<summary>Tailwind 선정이유</summary>
<div>
1. css in css vs css in js
- 동적스타일링이 크게 필요가 없음
- css in css가 성능적으로 조금 더 우세함
- 파일을 별도로 관리하여 유지보수가 편함

→ css in css 승

1. scss vs tailwind
- scss
    - css문법에 중첩이 가능해져 코드 가독성을 향상시킴
    - 변수선언 or 믹스인을 통해 재사용성이 높음
    - 모듈화를 통해 큰 프로젝트에서 스타일 관리가 편함
    - 클래스명을 항상 생각해야함…
- tailwind 장점
    - 미리 정의된 유틸리티 클래스를 사용하므로 개발 속도가 빨라짐
    - JIT컴파일러를 통해 사용된 클래스만 포함된 css가 생성되어 스타일 파일의 크기를 줄일수 있음
    - 반응형 디자인이 편함
    - 커스텀이 어려움

최대한 빠르게 개발을 달릴 예정이며 제공되는 유틸리티 클래스만 이용해도 충분하기 때문에 tailwind 선정
</div>
</details>

<details>
<summary>framer motion 선정이유</summary>
<div>

### Anime.js

- 용량이 작음
- css, dom, svg 등 다양한 대상에 애니메이션 적용 가능

React와 통합이 어려움

### React Spring

- react와 잘 맞음
- useSpring훅을 이용하며 유연한 애니메이션 구현이 가능함

문법이 어려움

### **Framer Motion**

- 사용하기 쉬움
- 예제와 documentaion이 잘 되어있음

용량이 큼 but 쓰기 쉽고 학습이 편리해서 선정
</div>
</details>