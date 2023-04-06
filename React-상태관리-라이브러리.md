# [redux](https://hanamon.kr/redux%EB%9E%80-%EB%A6%AC%EB%8D%95%EC%8A%A4-%EC%83%81%ED%83%9C-%EA%B4%80%EB%A6%AC-%EB%9D%BC%EC%9D%B4%EB%B8%8C%EB%9F%AC%EB%A6%AC/)
자바스크립트 상태 관리 라이브러리로, react에서만 쓰이지는 않지만 react 상태 관리를 하기 위해 가장 대중적으로 쓰인다.
- store: 전역상태를 저장하는 단 하나의 공간. 객체 형태로 저장되며 Reducer를 통해서 접근할 수 있다.
- Action: 앱에서 스토어에 운반할 데이터. state를 바꾸는 방식. 객체 형식으로 되어있다.
- Dispatch: Action을 발생시키는 것. action 객체를 파라미터로 받는다.
- Reducer: 변화를 일으키는 함수. Action의 결과로 state를 어떤식으로 바꿀지 구체적으로 정의하는 부분. Reducer에 전달한 후 Reducer가 Store의 상태를 업데이트 한다.

## 비동기 작업에 관련된 미들웨어 라이브러리
### redux-thunk [참고](https://react.vlpt.us/redux-middleware/04-redux-thunk.html)
redux-thunk는 리덕스에서 비동기 작업을 처리 할 때 가장 많이 사용하는 미들웨어입니다. 이 미들웨어를 사용하면 액션 객체가 아닌 함수를 디스패치 할 수 있습니다.

### redux-saga [참고](https://react.vlpt.us/redux-middleware/10-redux-saga.html)
redux-saga의 경우엔, 액션을 모니터링하고 있다가, 특정 액션이 발생하면 이에 따라 특정 작업을 하는 방식으로 사용합니다. 여기서 특정 작업이란, 특장 자바스크립트를 실행하는 것 일수도 있고, 다른 액션을 디스패치 하는 것 일수도 있고, 현재 상태를 불러오는 것 일수도 있습니다. redux-saga는 redux-thunk로 못하는 다양한 작업들을 처리 할 수 있습니다. 예를 들자면
- 비동기 작업을 할 때 기존 요청을 취소 처리 할 수 있습니다
- 특정 액션이 발생했을 때 이에 따라 다른 액션이 디스패치되게끔 하거나, 자바스크립트 코드를 실행 할 수 있습니다.
- 웹소켓을 사용하는 경우 Channel 이라는 기능을 사용하여 더욱 효율적으로 코드를 관리 할 수 있습니다 [(참고)](https://medium.com/@pierremaoui/using-websockets-with-redux-sagas-a2bf26467cab)
- API 요청이 실패했을 때 재요청하는 작업을 할 수 있습니다.

### redux-observable
### redux-promise
[redux-thunk](https://github.com/reduxjs/redux-thunk), [redux-saga](https://github.com/redux-saga/redux-saga), [redux-observable](https://redux-observable.js.org/), [redux-promise-middleware](https://www.npmjs.com/package/redux-promise-middleware)

## Redux Reference
- [벨로퍼트 블로그](https://react.vlpt.us/redux/)

# [recoil](https://velog.io/@fltxld3/Redux-%EC%99%80-Recoil-%EB%B9%84%EA%B5%90)
context API 기반으로 구현된 함수형 컴포넌트에서만 사용 가능한 페이스북에서 만든 라이브러이이다. Recoil은 방향그래프를 정의하고 리액트 트리에 붙이는데, 이 그래프의 뿌리(atom)으로부터 순수함수(selector)를 거쳐 컴포넌트로 흐른다. 동시성모드(Concurrent Mode)등 여러 React기능들과 호환가능하다. 상태정의는 증분 및 분산되어 code splitting이 가능하다. js로 작성되어 있다는 단점이 있다.
- Atoms: Recoil에서 상태의 단위를 의미한다. 업데이트, 구독이 가능하다. atom이 업데이트되면 각각의 구독된 컴포넌트는 새로운 값을 반영해서 리렌더링된다. Atoms에는 고유한 키가 필요하고, 이 키는 전역적으로 고유해야 한다.
- Selector: Selector는 atoms나 다른 selectors를 입력으로 받는 순수 함수(pure function) 이다. 상위 atoms이나 selectors가 업데이트 될 경우 하위 selectors도 재 실행된다. 컴포넌트는 atom 뿐만 아니라 selectors를 구독할 수 있고, 구독하고 있는 selectors가 변경되면 구독한 컴포넌트도 리렌더링된다. Selectors는 상태를 기반으로 데이터를 계산하고 최소한의 상태 집합만 atoms에 저장하고, 파생 데이터는 selector에서 계산하면서 불필요한 상태를 만들어내지 않는다. 

# jotai
recoil에서 영감을 받아 제작된 상태관리 라이브러리. recoil이 2.17mb 크기인 것에 비해 jotai는 830kb로 크기가 작다. atom에 key 값을 넣어줄 필요가 없어 코드의 길이가 줄어드는 장점이 있다. recoil이 다운로드 수는 2.5배정도 많지만 
recoil에 비해 업데이트가 활발하게 진행되고 있다. 

# zustand
redux에서 영감을 받아 제작된 라이브러리. 187kb로 Redux Toolkit가 11.8mb인것에 비해 크기가 매우 작으며 provider가 없어서 사용법이 간단하다. subscribe 기능을 사용하면 자주 렌더링되는 항목에 대해서 렌더링을 유발하지 않고 변경하는 기능도 존재한다.

## [jotai와 zustand 사용법 비교](https://kir93.tistory.com/entry/React-%EC%B0%A8%EC%84%B8%EB%8C%80-%EC%83%81%ED%83%9C%EA%B4%80%EB%A6%AC-%EB%9D%BC%EC%9D%B4%EB%B8%8C%EB%9F%AC%EB%A6%AC-Zustandredux-toolkit-vs-JotaiRecoil)
### jotai
- useState + useContext 대체하는 경우
- code splitting이 중요한 경우
- react suspense를 활용하고 싶은 경우

### zustand
- react 외에서도 사용해야 되는 경우
- redux devtools를 선호하는 경우 

# React-query
서버의 값을 클라이언트에 가져오거나, 캐싱, 값 업데이트, 에러핸들링 등 비동기 과정을 더욱 편하게 하기 위해 사용한다.
서버로 부터 값을 가져오거나 업데이트 하는 로직을 store 내부에 개발하는 경우가 많다 보니 어느 순간부터 store에 클라이언트 데이터와 서버 데이터가 공존 하게 된다. 그 데이터가 서로 상호작용하면서 서버 데이터도 클라이언트 데이터도 아닌 끔찍한 혼종이 탄생하게 된다. 그래서 react-query를 사용함으로 서버, 클라이언트 데이터를 분리하는 것이다.

## [장점](https://kyounghwan01.github.io/blog/React/react-query/basic/#react-query-%E1%84%8C%E1%85%A1%E1%86%BC%E1%84%8C%E1%85%A5%E1%86%B7)
- 캐싱
- get을 한 데이터에 대해 update를 하면 자동으로 get을 다시 수행한다. (예를 들면 게시판의 글을 가져왔을 때 게시판의 글을 생성하면 게시판 글을 get하는 api를 자동으로 실행)
- 데이터가 오래 되었다고 판단되면 다시 get (invalidateQueries)
- 동일 데이터 여러번 요청하면 한번만 요청한다. (옵션에 따라 중복 호출 허용 시간 조절 가능)
- 무한 스크롤 ([Infinite Queries (opens new window)](https://react-query.tanstack.com/guides/infinite-queries))
- 비동기 과정을 선언적으로 관리할 수 있다.
- react hook과 사용하는 구조가 비슷하다.