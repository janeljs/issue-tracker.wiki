# FE 프로젝트 정리

## Page

- Login Page (`/`)
- Main Page (issue List) (`/main`)
- Create Issue Page (`/create`)
- Detail Issue Page (`/detail/${issueNumber}`)
- Label Page (`/label`)
- Milestone Page (`/milestone`)

## Store

- Login Informtion Store
- Issue Information Store
- Label Information Store
- Mile Information Store

---

## 기술스택

- TypeScript
- React
- Recoil
- Material UI

---

## 시도 및 공부 한 것

- Suspense 를 이용한 로딩처리

  리액트 컴포넌트에서 비동기 처리하는 과정에서 interrupt해서 suspense fallback을 보여준다.

- 로그인시 400 error 

  User Agent

  백엔드에서 iOS와 프론트의 `User Agent`가 다르기 때문에 각자 설정해놓고 커스텀한 값을 ex)FE-issueTracker1 같은 것으로 수정해서 보내달라고 하셨다. 

  그래서 POST에 header에 그렇게 넣어서 보냈는데 400에러가 계속 발생했다 ..??

  request header를 봤는데 User Agent가 우리가 보낸 값이아닌  Mozilla~~~~ 이런식의 default값으로 변경돼서 전송되는 것이었다. 브라우저에서 기본설정값이 기본값으로 변경해서 보내는 것이었기 때문!

  해결방법은 내가 network탭에서 `User Agent`를 커스텀하는 값을 입력해서 전송하는 것이었지만 그러면 내 로컬에서만 작동하는 api이기 때문에 백엔드에서 수정해주셨다!

## 공부할 것

- lazy Import (추후 내용추가 예정)
  - 동적 import 
  - 코드 스플리팅
- Error Boundaries를 이용한 에러처리
- 이미지 multipart로 서버와 통신하는 것
- 다른 사이트는 로그인을 하면 어떻게 기억할까?
- 로그인이 되고난 후에 토큰을 issue가져오는 api 헤더에 넣어야되는데 로그인 ->issue가져오기 이 순서대로 할 수 있을 지?? - 해법 찾아오기 
- lazy import도 어떻게 동작하는지 학습 & vanilla JS 레이지 로딩

## 해결한 문제들 및 해결 못한 문제들 (진행중..)

- react-Icon을 import해서 사용했는데 우리는 하나의 아이콘만 사용함에도 모든 아이콘을 import해오는 문제가 발생 (해결 못함)

- position: absolute 로 위치 설정할 때 반응형일 때는 어떻게 해야될까?? 

  => px이 아닌 %로 설정해서 해결

## 고민 

모달창을 메인 이슈 페이지 & 이슈 생성 페이지 & 이슈 디테일 페이지 에서 재사용하고 있다보니 위치 설정하는 것이 쉽지 않았다. 

4개에 탭에서 하나의 모달창을 공유해서(내용만 바뀌게) 사용하는 상태이기 때문에 각각의 탭의 type(라벨,마일스톤, 담당자..)에 따라서 모달의 위치를 다르게 설정해줘야 됐다.  

현재는 props로 어떤 페이지에서 사용되는지 어떤 type(라벨,마일스톤, 담당자..)인지를 비교해서 각각에 맞는 위치를 설정해주고있다. (`position: absolute`) 

> 공용되는 컴포넌트를 위치 조정할 때 어떤 방식이 좋을까?

