### UIKit에 대한 간단한 소개
- Construct and manage a graphical, event-driven user interface for your iOS, iPadOS, or tvOS app.
- 2008년 iOS SDK와 함께 Cocoa Touch Framework의 일부로 공개
- Cocoa (Touch) Framework
  - AppKit(UIKit), Foundation, CoreData, CoreAnimation, etc
  - <img width="600" src="https://media.oss.navercorp.com/user/4078/files/c7c343dd-bd26-47d7-a6c5-4173273035de">
- Objective-C Runtime을 기반으로 동작
- Objective-C 최상위 클래스인 NSObject를 상속
![image](https://media.oss.navercorp.com/user/4078/files/d05b1830-a2b9-4926-93e8-950ccccf4c21)


### WWDC 2018 A Tour of UICollectionView
- UIKit 내 강력한 도구 중 하나인 UICollectionView를 구성하는 핵심 요소들에 대해 설명하는 세션
  - Layout: Where, 컨텐츠를 어디에 표시할지
  - DataSource: What, 컨텐츠로 무엇을 표시할지 <- 주로 살펴볼 요소
  - Delegate: 하이라이팅, 선택, 표시 이벤트 등
- DataSource의 3가지 핵심 동작은 간단하고 직관적
  - 섹션의 수, 섹션 내 아이템의 수, 화면에 표시할 셀 
<img width="600" src="https://media.oss.navercorp.com/user/4078/files/03f8ad98-ea7c-437f-a16e-c74f71c1968e">

- `performBatchUpdates(_:completion:)`
  - DataSource, UICollectionView, 애니메이션 업데이트를 한 번에 처리하는 클로저
  - Index 기반으로 삽입/삭제/이동 업데이트 처리
  - 정해진대로 써야하고 예외가 발생할 수도 있음
  - 예외가 발생하는 경우
    - 동일한 위치에 대해 이동 후 삭제 혹은 추가
    - 동일한 위치로 2개 이상 이동
    - 잘못된 index 참조
  - 올바른 DataSource 업데이트 방법
    - 이동은 삭제와 삽입으로 분해하기
    - 효율적 처리를 위해 모든 삽입과 삭제는 결합하기
    - 삭제는 내림차순, 삽입은 오름차순으로
  - 아무튼 어렵다

- Apple says 'UICollectionView 잘 이해하고 쓰시면서 awesome한 앱 많이 만들어주세요'
- 하지만 현실의 앱은 복잡해져가고, DataSource를 다루는 Controller의 일도 너무 많아짐
<img width="600" alt="Screenshot 2024-04-12 at 09 27 17" src="https://media.oss.navercorp.com/user/4078/files/f9626845-b99d-4824-85ea-271edd5cf912">

  - 문제 해결을 위해 열심히 코드도 읽고 구글링도 해보지만 결국 `reloadData()`의 유혹에 빠지게됨
  - 문제의 원인은 Source of truth
  - DataSource와 UI가 각각 상태를 갖고 있다보니 이를 일치시키는 작업이 필수적인데 이는 어렵고 에러도 발생하기 쉬움
  - 또한 필연적으로 데이터가 여기저기 존재하게 되는데 이 중 무엇이 진짜 데이터일지?

### WWDC 2019 Advances in UI Data Sources
- UIKit팀 개발자인 Steve Breen이 진행한 세션
- UI 상태에 대한 선언적 접근 방식을 제안
  - Automatic Diffing을 통한 간단한 업데이트
  - 동기화 버그, 예외, 크래시 완벽하게 방지 가능
  - Identifier와 snapshot을 통한 데이터 모델의 간소화
- 이러한 접근 방식을 제안한 이유는 기존 방식을 그대로 유지하기엔 현실세계와 앱이 너무 복잡해졌기 때문
  - 그래서 DiffableDataSource와 Snapshot이라는 개념을 제안
  - `performBatchUpdates()`에서 에러가 발생하기 쉬운 Index 기반의 업데이트 방식을 대체
  - UICollectionViewDiffableDataSource, UITableViewDiffableDataSource와 같은 새로운  등장
  - 방식 요약
    - Hashable한 타입의 원소들로 이뤄진 DiffableDataSource 생성
      - 화면에 표시할 셀 처리도 담당
    - DataSource에 대한 빈 Snapshot을 생성하거나, DataSource로부터 현재 상태의 Snapshot 얻기
    - 필요에 따른 Snapshot 수정
    - 변경된 Snapshot을 DiffableDataSource에 적용(apply)
```
enum Section {
    case main
}

struct Item: Hashable {
    let id: Int
    let title: String
}

class ViewController: UIViewController {
    private var collectionView: UICollectionView!
    private var dataSource: UICollectionViewDiffableDataSource<Section, Item>!
    
    override func viewDidLoad() {
        super.viewDidLoad()
        configureCollectionView()
        configureDataSource()
        applyInitialSnapshots()
    }
}

private func configureDataSource() {
    dataSource = UICollectionViewDiffableDataSource<Section, Item>(collectionView: collectionView) { (collectionView, indexPath, item) -> UICollectionViewCell? in
        let cell = collectionView.dequeueReusableCell(withReuseIdentifier: "cell", for: indexPath)
        cell.contentView.backgroundColor = .blue
        return cell
    }
    
    collectionView.register(UICollectionViewCell.self, forCellWithReuseIdentifier: "cell")
}

private func applyInitialSnapshots() {
    var snapshot = NSDiffableDataSourceSnapshot<Section, Item>()
    snapshot.appendSections([.main])
    let items = (1...20).map { Item(id: $0, title: "Item \($0)") }
    snapshot.appendItems(items, toSection: .main)
    dataSource.apply(snapshot, animatingDifferences: false)
}

```

### Hashable(Equatable) 그리고 Identifiable
  - Hashable (Equatable)
    - A type that can be hashed into a Hasher to produce an integer hash value.
    - Equatable
      - A type that can be compared for value equality.
  - Swift의 대표 타입들
    - Class
      - Reference Type
      - Hashable: Hasher를 통한 hash 함수 직접 구현 필요
        - Equatable: Hashable을 통해 만들어진 hashValue로 비교하는게 제일 좋음!
      - equality(==): Equatable에 의해 결정 동등(equality)하지만 동일(identical)하지 않을 수 있음
      - identical(===): 메모리 주소로 결정 (Identifiable 구현과 무관)
    - Class: NSObject (Cocoa 프레임워크)
      - equality(==)와 identity(===)의 기본 동작은 메모리 주소에 대한 해시값으로 이뤄짐 (동일성만 비교)
      - 필요에 따라 equality(==) 오버라이드 가능
        - 우선순위: `static func ==` -> `override func isEqual(_:)`
    - Struct
      - Value Type
      - 타입 내 프로퍼티가 모두 기본형이면 Hashable 채택만으로 충분
      - 근데 값타입에 identity...?
        - 그래서 Identifiable이 등장
        - Hashable한 타입의 `id`라는 인스턴스 프로퍼티 제공을 통해 identity 비교 가능


### WWDC 2019 SwiftUI Essentials
- UIKit
  - 명령형(Imperative)으로 동작
    - 명시적인 명령을 통해 결과 달성
  - 라면을 처음 끓여보는 친구에게 방법 알려주기
    - 물을 끓인다, 면을 넣는다, 분말 스프와 건더기 스프를 넣는다, 3~4분 정도 기다린다, 맛있게 먹는다
  - 쉬운 요리는 문제 없다. 하지만 굉장히 복잡한 요리라면?
    - 길고 복잡해지고 중간에 한 스텝이라도 삐끗하면 망함

- SwiftUI
  - 선언형(Declarative)으로 동작
    - 원하는 것을 설명하여 결과 달성
  - 김밥천국에서 라면 주문하는 것과 같음
    - 라면, 치즈라면, 만두라면, 짬뽕라면 등등
    - 특별히 요청하지 않는한 면의 삶기, 물의 양 등은 주방장님의 최적의 형태로 제공됨
    - 대신 어떤 메뉴가 있는지, 각 메뉴가 어떤 형태로 서빙이 되는지 미리 알아야 할 필요가 있음

- 정리
  - View는 struct이기 때문에 상속도 없음
  - View는 시간이 지나면서 명령형 이벤트 기반 코드를 사용하여 업데이트하는 지속적으로 존재하는 객체가 아님
  - 입력에 대한 함수로서 선언적으로 정의됨


### WWDC 2019 Data Flow Through SwiftUI
- Principles of Data Flow
  - 어떤 뷰가 데이터를 읽는다는 것은, 뷰와 데이터 사이에 의존이 생기는 것
  - 즉, 데이터가 변경될 때마다 새로운 값을 반영하기 위해 뷰를 변경해야함
  - 뷰 계층에서 읽는 모든 데이터에는 원본(source of truth)이 있음 
  - 원본은 뷰 계층에 있을수도 있고, 외부에 있을수도 있음
  - 그리고 이러한 원본은 반드시 하나만 존재해야 함

이러한 원칙을 만족하면서 필요한 작업을 할 수 있게 도와주는 도구들이 SwiftUI에 존재함

- `@State`
  - 특정 뷰에 의해 소유되고 관리되는 속성을 정의할 때 사용
  - SwiftUI.View는 struct이기 때문에 immutable (read only)
  - 변경이 필요한 프로퍼티에 선언하면 SwiftUI가 이 속성에 대한 스토리지를 만들고 관리함
  - 변경이 이뤄지면 그 뷰와 계층 구조를 따라 모든 자식 뷰에 대한 재계산이 이뤄짐
  - 변경이 된 부분만 다시 렌더링하기 때문에 효율적으로 이뤄짐
  - 뷰는 일련의 이벤트가 아니라 상태에 대한 함수 (Views are a function of state, not of a sequence of events.)

- `@Binding`
  - 원본 데이터에 대한 의존을 카피하지 않고 명시적으로 정의
  - 상위 뷰에 선언된 원본 데이터를 하위 뷰가 읽거나 변경해야하는 경우
  - 카피를 하거나 @State로 선언을 하면 원본이 하나만 존재해야 한다는 원칙이 깨지게 됨

- Combine.Publishers (외부 변경)
  - Combine.Publisher를 통해 외부 소스에서 발생한 이벤트 처리 가능

- `@ObservedObject` (외부 데이터)
  - View 외부에 존재하는 참조 타입 데이터의 변경에 대해 SwiftUI에 알려주는 방법
  - 해당 클래스는 프로토콜 ObservableObject를 채택해야 하고, 변경 전파가 필요한 속성에 대해 @Published 정의 필요

- `@Environment`
  - 앱 전역에서 접근이 필요한 경우에 사용