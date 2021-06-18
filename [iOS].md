## 설계
### 뷰컨트롤러 흐름
> 앱 구조를 설계하기 위해 뷰컨트롤러의 흐름을 먼저 생각해봤다.
<img width="981" alt="스크린샷 2021-06-07 오후 10 12 57" src="https://user-images.githubusercontent.com/74946802/121022775-9ff0f280-c7dd-11eb-9e9e-a91207de6f6e.png">

### 아키텍쳐
- MVVM
> 왜 MVVM인가?
```
사실 본 프로젝트를 진행하는 것에 있어서 아키텍처 선택에 큰 고민은 필요없었다.
IssueTracker App을 만들기 위해 ViewController의 흐름을 작성해보니, 필요한 ViewController의 수가 적지 않았기때문이다.
ViewController가 많아짐에 따라 App이 커지면 MVC와 MVP패턴은 한계를 가진다.
MVC패턴의 대표적인 단점으로 앱이 커질수록 View와 Model사이의 의존성이 높아진다는 점 때문에 코드의 흐름이 복잡해지고(지저분해지고?) 코드 수정이 어려워진다.
MVP패턴 역시 View와 Model사이의 의존성은 어떻게 해결된다고 하더라도 App이 커질수록 View와 Presenter의 의존성이 높아진다.
엄밀히 따져보면 큰 구조의 App일수록 MVC와 MVP의 단점은 그 맥락이 같다.
```
```
그렇기 때문에 MVVM으로 자연스럽게 선택했다. 
일단 View(View, ViewController, UIKit을 사용하는 Level)를 명확하게 분리할 수 있다는 점은 구조가 복잡해질 수록 큰 장점이다.
대표적으로 테스트코드를 작성하기 용이하다는 장점이 있을 수 있지만, 그런 것을 떠나 코드의 흐름을 따라가는 게 쉬워진다.
즉, Massive ViewController를 피해 가독성측면에서 많은 이점을 누릴 수 있다.
뿐만 아니라, ViewModel을 활용하여 데이터와 뷰사이의 흐름(로직)을 관리할 수 있기 때문에 View와 Model사이의 의존성을 없앨 수 있다.
이러한 장점들 덕분에 비교적 코드를 수정하는 데 있어서 어려움이 없는 편이다.
코드 한줄을 수정하면 10개의 객체를 따라가며 수정해야하는 지긋지긋한 연쇄수정의 늪에서 빠져나올 수 있다고 해야할까?
겪어본 사람은 알 것이다.
```
```
물론 VIPER나 RIBs와 같은 구조도 고려해볼 수 있으나, 이론적으로 너무나도 완벽한(?) 이 구조들은 진입장벽이 어마어마하게 높다.
사실 MVVM구조 조차도 ViewModel의 역할&범위에 대해서 논쟁이 많고, 아직 그 부분에 대해서도 완벽하게 이해했다고 말하기 어렵기 때문에 
VIPER, RIBs 등은 이론적으로 학습하고 추후에 도전해보는 것이 좋지 않을까?
(MVC, MVP, MVVM 등의 용어가 중요한 것이 아니라, 만들고자 하는 앱에 필요한 구조를 선택하는 것이 중요하다.)
```

### 라이브러리
- RxSwift
- RxCocoa
- RxGesture
- RxDataSources
- NSObject+Rx
- Alamofire
> RxSwift와 함께하는 비동기 처리
```
RxSwift는 왜 사용해야하는가? 라고 묻는다면... 사실 명확한 이유는 없는 것 같다.
조금 더 강하게 말하자면 굳이 RxSwift를 사용해야하는 이유는 없다.
RxSwift를 사용해야지만 구현 가능한 비동기처리 같은 건 없기 때문이다.
기존 코코아 방식으로도 충분히 모든 비동기 처리가 가능하다.
```
```
그럼에도 RxSwift를 활용하는 이유는 코드의 깔끔함측면에서 압도적인 장점을 지니기 때문이다.
물론 RxSwift를 모르는 사람은 코드가 깔끔해질수록 가독성이 떨어지는 역설적인 상황을 마주할 수도 있지만 ㅎㅎ
개인적으로는 코드가 간결해지는 것에 욕심이 많고, 객체지향보다는 함수형 프로그래밍에 관심이 많기 때문에 RxSwift는 완벽한 선택지다!
즉, RxSwift는 필수가 아니기 때문에 굳이 선택할 필요가 있는 것은 아니라고 생각한다.
개인적으로 욕심이 있는 것이 아니라면 코코아 방식으로 비동기 로직을 처리해도 좋을 것 같다!
```
```
RxSwift를 사용해서 프로젝트를 진행한 건 이번이 세 번째였다.
아, 번개장터 과제전형 때도 RxSwift를 사용했으니 네 번째인가?
물론 아직 갈길이 멀었지만, Rx를 Rx답게 사용한 것은 네 번 중에 이번이 처음인 것 같다.
RxCocoa(subject, relay)도 제대로 활용한 듯한 느낌에서 오는 뿌듯함(?) 
물론 일주일 뒤에 다시 코드를 돌아보면 말도 안되는 코드도 많고 수정하고 싶은 욕구가 솟아오르겠지만,
그건 그 나름대로 내가 발전했다는 의미일테니, 그 때가서 수정해보자 ㅎㅎ
```

### 의존성 관리도구
- CocoaPods
> CocoaPods vs Carthage vs SPM
```
Carthage!!!!를 써보고 싶었는데, 자연스럽게 CocoaPods으로 손이갔다.
이번 프로젝트는 구현해야하는 내용에 비해 시간이 많이 짧다고 느껴졌기 때문에, 익숙한 툴을 선택했다.
CocoaPods은 설정도 간편하고 지원하는 라이브러리도 많기 때문에 좋지만, 워크스페이스의 빌드속도를 느껴보면 속이 타들어간다.
```
```
배포가 목표인 다음 프로젝트에선 Carthage를 반드시 도입해보고자한다.
설정에 있어서 시간이 조금 더 걸리겠지만, 탈워크스페이스는 iOS개발자에게 가장 큰 축복 중에 하나가 아닌가?
SPM은 왜 언급을 안하냐면... 버그도 많고 라이브러리 지원도 안되고... 솔직히 아직 쓸 수 있는 단계는 아닌 것 같다.
```
## 구현
### AutoLayout 확인 (UI 및 Constraints Conflict 여부)
- iPod touch
- iPhone SE 
- iPhone 8
- iPhone 12

#### Step1. 로그인 뷰 컨트롤러
- [x] 로그인 화면
- [x] github OAuth
- [ ] Apple 로그인
- [ ] 일반 로그인
- [ ] 회원가입
> 진행상황 (로그인 후 -> 대기화면 -> 이슈리스트로 넘어감)
<img src="https://user-images.githubusercontent.com/74946802/122524155-c3743280-d052-11eb-833f-9047a93be785.gif" width="290" height="600"> 
 
```
OAuth2 github 로그인 구현 완료
서버에서 200코드 받아서 로그인 처리 완료될 때까지 대기화면 상태
로그인 완료 후 IssueListViewController로 이동
```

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
> 진행상황 (Open상태인 Issue API요청하여 View 그려주기)
<img src="https://user-images.githubusercontent.com/74946802/122524645-5b721c00-d053-11eb-818d-da87c4de3316.gif" width="290" height="600">
<img src="https://user-images.githubusercontent.com/74946802/121769394-523e0680-cb9e-11eb-9b8b-4c2f819bda3a.png" width="290" height="600">
<img src="https://user-images.githubusercontent.com/74946802/121769400-5538f700-cb9e-11eb-8bcb-36de558d7651.png" width="290" height="600"> 

```
(1).label의 text길이에 따라, 각 Issue에 할당된 label의 count에 따라 StackView 안에서 dynamic width를 어떻게 처리해야할까?
   -> peddingView(배경색과 같은 UIView)를 넣어줘서 처리하면 쉽게 처리 가능
(2). 화면을 당겼을 때 Title과 회색선(UIView) 사이에 SearchController를 넣으면 Constraint는 어떻게 조정하는가?
   -> NavigationController를 이용하면 쉽게 처리 가능하며, 간단한 설정을 통해 navigationItem과 line을 보이지 않게 처리 가능
```

#### Step3. 필터 뷰 컨트롤러
- [x] 필터 화면
- [x] selected/deselected
- [x] 필터 기능
> 진행상황 (M2 누르고 저장 누르면 milestone M2만 필터된 상황)
<img src="https://user-images.githubusercontent.com/74946802/122524657-5dd47600-d053-11eb-8ee5-31cd7e6b2770.gif" width="290" height="600">
<img src="https://user-images.githubusercontent.com/74946802/122221781-960d7480-ceec-11eb-9b89-940a8aa7dba5.png" width="290" height="600">
<img src="https://user-images.githubusercontent.com/74946802/122221790-986fce80-ceec-11eb-868a-b6dc94ca9916.png" width="290" height="600">

```
(1). FilterViewController에서 선택한 데이터를 어떻게 이전 ViewController로 전달할 수 있는가?
   -> Delegate Pattern을 통해 처리
(1-1). 그렇다면 왜 Delegate Pattern인가?
   -> 여러 객체에서 같은 데이터를 받아서 처리해야한다면 Notification도 좋은 선택일 수 있다.
   -> 다만, 단일객체에서 단일객체로의 데이터 전달이라면 Delegate Pattern이 더 좋은 선택일 수 있다.
   -> 엄격한 syntax로 에러를 방지해주며, 코드(로직)를 따라가기 쉬워지며, 데이터 전달 과정을 관리해주는 제 3의 객체가 필요없다.
   -> 물론 하나의 객체가 여러 객체로부터 데이터를 전달받을 경우엔 오히려 코드가 복잡해질 수 있기 때문에 조심하는 것이 좋을 것 같다.
(1-2). Delegate Proxy?
   -> Delegate를 처리하는 코드가 한 곳으로 응집되는 효과를 가질 수 있기 때문에 가독성 측면에서 좋다.
   -> 다만, 구현에 보다 시간이 걸리기 때문에 추후 리팩토링 과정에서 적용할 예정이다.
   -> Rx를 활용한다면 Delegate Proxy를 사용하는 것이 코드 흐름상 자연스럽고 가독성 측면에서 유리한 점이 많을 것 같다.
```

#### Step4. 새로운 이슈 생성
- [x] UI 구현
- [ ] 저장 버튼 기능구현
- [ ] 추가정보 추가하기 버튼(다형성 구현)
- [x] 마크 다운 미리보기 기능구현
- [ ] UIMenuController 사진 넣기
- [ ] 추가정보 뷰컨트롤러
> 진행상황 (미리보기 누르면 마크다운으로 뷰 그리기)
<img src="https://user-images.githubusercontent.com/74946802/122524665-5f9e3980-d053-11eb-9f12-17e41b9446c8.gif" width="290" height="600">
<img src="https://user-images.githubusercontent.com/74946802/122221793-99a0fb80-ceec-11eb-901a-fdd5f147cf5a.png" width="290" height="600">
<img src="https://user-images.githubusercontent.com/74946802/122221796-9a399200-ceec-11eb-9233-d77b3567f9a3.png" width="290" height="600">

#### Step5. 추가정보 선택
- [x] UI 구현
- [x] 버튼에 따라 다른 정보 bind
- [ ] 저장 버튼 기능구현
- [ ] 선택/비선택 정보 구분
> 진행상황 (어떤 버튼을 누르냐에 따라 저장 가능한 추가 정보 뷰 그리기)
<img src="https://user-images.githubusercontent.com/74946802/122524669-6167fd00-d053-11eb-97df-6012cc9b662f.gif" width="290" height="600">
<img src="https://user-images.githubusercontent.com/74946802/122520935-34195000-d04f-11eb-97d8-989cfc464c5a.png" width="290" height="600">
<img src="https://user-images.githubusercontent.com/74946802/122520944-35e31380-d04f-11eb-811a-deb3234b528a.png" width="290" height="600">

```
Button Status에 따라 서버에 다른 API 요청하여 Data를 View에 Bind
```