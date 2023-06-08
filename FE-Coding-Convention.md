# **FE Coding Convention**

## CSS Style Guide

- 초기파일 : styled-normalize
- 공백을 최소화하고 가독성을 위한 줄바꿈을 하지않습니다.
- 선언 순서를 지킵니다.

<br>

## React Style Guide

### 네이밍

- **Filename**: Component 파일명으로 PascalCase를 사용하고 Non-component 파일명은 camelCase를 사용합니다.
    
    ```
    // bad 👎🏻
    import Footer from './Footer/Footer';
    import Footer from './Footer/index';
    
    // good 👍🏻
    import Footer from './Footer';
    
    ```
    
    ```
    // good 👍🏻
    fetchApi.js
    utilityFile.js
    cookieHelperjs
    
    ```
    
- **Directory Name** : 기본 directory Name 은 camelCase를 사용하며, Component 를 포함하는 directory의 경우 PascalCase를 사용합니다.
    
    ```
    📦 front-end
    ├─ assets
    ├─ public
    ├─ components
    │  └─ Button
    │     ├─ Button.tsx
    │     ├─ Button.stories.ts
    │     └─ index.ts
    ├─ pages
    ├─ styles
    └─ utils
    
    ```
    
- **Reference Name**: Component 는 PascalCase를 사용하고 해당 인스턴스에는 camelCase를 사용합니다.
    
    ```
    // bad 👎🏻
    import reservationCard from './ReservationCard';
    const ReservationItem = <ReservationCard />;
    
    // good 👍🏻
    import ReservationCard from './ReservationCard';
    const reservationItem = <ReservationCard />;
    
    ```
    
- **Props Name**: 항상 camelCase를 사용하고 prop 값이 React 구성 요소인 경우 PascalCase를 사용합니다.
    
    ```
    // bad 👎🏻
    <Foo
    	UserName="hello"
    	phone_number={12345678}
    />
    
    // good 👍🏻
    <Foo
    	userName="hello"
    	phoneNumber={12345678}
    	Component={SomeComponent}
    />
    
    ```
    
- **interface Name**: PascalCase를 사용합니다.
    
    ```
    // good 👍🏻
    interface AdminUser {
      name: string;
      id: number;
      email: string;
    }
    ```
    
- inline style 은 camelCase를 사용합니다.
    
    ```
    <div style={{ fontSize: '1rem', fontWeight: '700' }}></div>
    
    ```
    

### JSX 구문

- 속성에는 항상 큰따옴표(`"`)를 사용하고 다른 모든 JS에는 작은따옴표(`'`)를 사용합니다.
    
    ```
    // bad 👎🏻
    <Foo bar='bar' />
    
    // good 👍🏻
    <Foo bar="bar" />
    
    // bad 👎🏻
    <Foo style={{ left: "20px" }} />
    
    // good 👍🏻
    <Foo style={{ left: '20px' }} />
    
    ```
    

### 태그

- 자동으로 닫히는 태그에는 항상 하나의 공백을 포함합니다.
    
    ```
    // bad 👎🏻
    <Foo/>
    // bad 👎🏻
    <Foo
    />
    
    // good 👍🏻
    <Foo />
    
    ```
    
- JSX 중괄호를 공백으로 채우지 않습니다.
    
    ```
    // bad 👎🏻
    <Foo bar={ baz } />
    
    // good 👍🏻
    <Foo bar={baz} />
    
    ```
    
- JSX 태그는 항상 괄호로 묶여야 합니다.
    - return문이 한 줄일 때는 생략 가능합니다.
    
    ```
    // good 👍🏻
    render() {
    	return (
    		<MyComponent variant="long body" foo="bar">
    			<MyChild />
    		</MyComponent>
    	);
    }
    
    ```
    
- `<img/>` 태그를 사용할 때는 `alt` 가 항상 뒤에 따라오며 “image”, “photo”, “picture” 과 같은 단어는 생략합니다.
    - 예시: `alt=”dogPhoto”` 일 경우 `alt=”dog”`로 표현합니다.
    
    ```
    // bad 👎🏻
    <img src="hello.jpg" />
    
    // good 👍🏻
    <img src="hello.jpg" alt="Me waving hello" />
    
    // good 👍🏻
    <img src="hello.jpg" alt="" />
    
    ```
    
- 자식이 없는 태그는 항상 자동으로 닫힙니다.
    
    ```
    // bad 👎🏻
    <Foo variant="stuff"></Foo>
    
    // good 👍🏻
    <Foo variant="stuff" />
    
    ```
    
- 구성 요소에 **여러 줄** 속성이 있는 경우 새 줄에서 해당 태그를 닫습니다.
    
    ```
    // bad 👎🏻
    <Foo
    	bar="bar"
    	baz="baz" />
    
    // good 👍🏻
    <Foo
    	bar="bar"
    	baz="baz"
    />
    
    ```
    
- 배열의 인덱스를 `key`로 사용하지않고 최대한 `id`를 사용합니다.
    
    ```
    // bad 👎🏻
    {todos.map((todo, index) =>
    	<Todo
    		{...todo}
    		key={index}
    	/>
    )}
    
    // good 👍🏻
    {todos.map(todo => (
    	<Todo
    		{...todo}
    		key={todo.id}
    	/>
    ))}
    
    ```
    

### import 순서

- builtin - external - parent - sibling - index 순으로 `import`문을 분리합니다.
    
    ```
    import React from 'react';
    
    import { PropTypes } from 'prop-types';
    import styled from 'styled-components/native';
    
    import ErrorImg from '../../assets/images/error.png';
    import colors from '../../styles/colors';
    
    ```
    

## Bug Avoidance

- props는 읽기 전용으로 사용하며, 직접 수정하지 않습니다.
- console.log()를 모두 지웁니다.
- `null` 또는 `undefined` 값을 체크할땐 [Optional Chaining](https://www.jondjones.com/frontend/javascript/js-tips/how-to-enable-optional-chaining-within-your-javascript-project/)을 활용합니다.

## Architecture & Clean code

- 유틸리티 파일을 만들어서 중복을 피합니다.
- 하나의 파일에 하나의 리액트 컴포넌트를 생성합니다.
- 한 화면에 보이지 않는 함수는 더 작은 단위로 분리합니다.
- 구조 분해 할당을 활용합니다.
- 반복되어 import되는 이름을 줄이기 위해 각 폴더에 index.js 파일을 만듭니다.
- 가능하다면 컴포넌트 안에서 함수를 생성하지 않습니다. (순수 뷰 개념)
- 부모 컴포넌트가 아닌 다른 컴포넌트의 함수를 사용하지 않습니다. (의존성 역전을 피한다)

## 주석 컨벤션

- 주석은 아래의 컨벤션에 맞게 작성하며 그 외에 필요없는 주석은 삭제합니다.

```jsx
TODO(name): contents
```

- TODO: 해야될 내용
- NOTE: 알려야될 내용
- BUG: 에러 관련 내용
- FIXME: 수정해야될 내용

## 페어프로그래밍 컨벤션

- div 불필요할 땐 fragment 를 사용합니다.
- children이 불필요할 땐 셀프클로징 태그를 사용합니다.
- export 방식은 default 를 사용합니다.
- imort는 절대경로를 사용합니다.
- 코드선언순서는 interface - tsx -defaultProps - style 로 선언합니다.