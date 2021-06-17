### 뷰컨트롤러 흐름
<img width="981" alt="스크린샷 2021-06-07 오후 10 12 57" src="https://user-images.githubusercontent.com/74946802/121022775-9ff0f280-c7dd-11eb-9e9e-a91207de6f6e.png">

### 아키텍쳐
- MVVM
> 왜 MVVM인가?
```
실제로 MVC, MVP, MVVM, VIPER 등의 용어가 중요한 것이 아니라, 만들고자 하는 앱에 필요한 구조를 선택하는 것이 중요!
```

### 라이브러리
- RxSwift
- RxCocoa
- RxGesture
- RxDataSources
- NSObject+Rx
- Alamofire

### AutoLayout 확인 (UI 및 Constraints Conflict 여부)
- iPod touch
- iPhone SE 
- iPhone 8
- iPhone 12

#### Step1. 로그인 뷰 컨트롤러
- [x] 로그인 화면
- [x] github OAuth
- [ ] Apple OAuth
- [ ] 일반 로그인
- [ ] 회원가입
#### 진행상황 (로그인 후 -> 대기화면 -> 이슈리스트로 넘어감)
<img src="https://user-images.githubusercontent.com/74946802/121653064-43d8e780-cad7-11eb-80a7-ce8d136c92c4.png" width="290" height="600"> 
<img src="https://user-images.githubusercontent.com/74946802/121657115-142bde80-cadb-11eb-9a77-5a0dc354c656.png" width="290" height="600"> 
<img src="https://user-images.githubusercontent.com/74946802/121657120-168e3880-cadb-11eb-8f40-d7784bd0bbe8.png" width="290" height="600"> 

#### Step2. 이슈리스트 뷰 컨트롤러
- [x] 네트워크 연동
- [x] 이슈리스트 화면
- [x] label 스텍뷰
- [x] SearchController
- [x] filter button
- [x] 화면 당기면 SearchController 보이게 구현
- [x] 이슈 클릭하면 디테일 뷰컨트롤러로 이동 구현
- [ ] Selection
- [ ] Slide Delete/Close
#### 진행상황 (API에서 Open 이슈 받아와서 뷰 그리기)
<img src="https://user-images.githubusercontent.com/74946802/121769394-523e0680-cb9e-11eb-9b8b-4c2f819bda3a.png" width="290" height="600">
<img src="https://user-images.githubusercontent.com/74946802/121769400-5538f700-cb9e-11eb-8bcb-36de558d7651.png" width="290" height="600"> 

#### Step3. 필터 뷰 컨트롤러
- [x] 필터 화면
- [x] selected/deselected
- [x] 필터 기능
#### 진행상황 (M2 누르고 저장 누르면 milestone M2만 필터된 상황)
<img src="https://user-images.githubusercontent.com/74946802/122221781-960d7480-ceec-11eb-9b89-940a8aa7dba5.png" width="290" height="600">
<img src="https://user-images.githubusercontent.com/74946802/122221790-986fce80-ceec-11eb-868a-b6dc94ca9916.png" width="290" height="600">

#### Step4. 새로운 이슈 생성
- [x] UI 구현
- [ ] 저장 버튼 기능구현
- [ ] 추가정보 추가하기 버튼(다형성 구현)
- [x] 마크 다운 미리보기 기능구현
- [ ] UIMenuController 사진 넣기
- [ ] 추가정보 뷰컨트롤러
#### 진행상황 (미리보기 누르면 마크다운으로 뷰 그리기)
<img src="https://user-images.githubusercontent.com/74946802/122221793-99a0fb80-ceec-11eb-901a-fdd5f147cf5a.png" width="290" height="600">
<img src="https://user-images.githubusercontent.com/74946802/122221796-9a399200-ceec-11eb-9233-d77b3567f9a3.png" width="290" height="600">
