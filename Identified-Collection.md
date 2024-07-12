# ``IdentifiedCollections``

컬렉션의 Identifiable 요소를 다루기 위한 데이터 구조 라이브러리입니다. 사용하기 편리하고 성능이 뛰어납니다.

## 개요

### 동기

애플리케이션 상태에서 요소 컬렉션을 모델링할 때 표준 `Array`를 쉽게 사용할 수 있습니다. 그러나 애플리케이션이 복잡해짐에 따라 이 접근 방식은 잘못된 요소에 대한 변경을 일으키거나 심지어 크래시를 발생시킬 수 있습니다. 😬

예를 들어, SwiftUI에서 "Todos" 애플리케이션을 작성하려면 개별 todo를 Identifiable 값 타입으로 모델링할 수 있습니다:

```swift
struct Todo: Identifiable {
  var description = ""
  let id: UUID
  var isComplete = false
}
```

그리고 앱의 뷰 모델에서 배열로 이 todos를 보관할 수 있습니다:

```swift
class TodosViewModel: ObservableObject {
  @Published var todos: [Todo] = []
}
```

뷰는 이러한 todos의 목록을 간단하게 렌더링할 수 있으며, 이들이 식별 가능하므로 `List`의 `id` 매개변수를 생략할 수 있습니다:

```swift
struct TodosView: View {
  @ObservedObject var viewModel: TodosViewModel
  
  var body: some View {
    List(self.viewModel.todos) { todo in
      ...
    }
  }
}
```

배포 대상이 최신 버전의 SwiftUI로 설정되어 있다면, 각 행에 todo에 대한 변경 가능한 접근 권한을 부여하기 위해 리스트에 바인딩을 전달하고 싶을 수 있습니다. 이것은 간단한 경우에는 작동하지만, API 클라이언트나 분석과 같은 부작용을 도입하거나 단위 테스트를 작성하고자 할 때는 이 로직을 뷰 모델로 옮겨야 합니다. 그러면 각 행은 뷰 모델로 자신의 작업을 전달할 수 있어야 합니다.

행의 완료된 토글이 변경될 때 뷰 모델에 일부 엔드포인트를 도입할 수 있습니다:

```swift
class TodosViewModel: ObservableObject {
  ...
  func todoCheckboxToggled(at id: Todo.ID) {
    guard let index = self.todos.firstIndex(where: { $0.id == id })
    else { return }
    
    self.todos[index].isComplete.toggle()
    // TODO: API 클라이언트를 사용하여 백엔드에서 todo 업데이트
  }
}
```

이 코드는 간단하지만 작업을 수행하기 위해 배열을 완전히 순회해야 할 수 있습니다.

아마도 행이 뷰 모델로 인덱스를 전달하여 인덱스 서브스크립트를 통해 직접 todo를 수정하는 것이 더 성능이 좋을 수 있습니다. 그러나 이는 뷰를 더 복잡하게 만듭니다:

```swift
List(self.viewModel.todos.enumerated(), id: \.element.id) { index, todo in
  ...
}
```

이 정도는 괜찮지만, 현재는 컴파일되지 않습니다. [Swift Evolution](https://github.com/apple/swift-evolution/blob/main/proposals/0312-indexed-and-enumerated-zip-collections.md)은 곧 변경될 수 있지만, 그동안 `List`와 `ForEach`는 `RandomAccessCollection`을 전달해야 합니다. 이는 또 다른 배열을 구성하여 가장 간단하게 달성할 수 있습니다:

```swift
List(Array(self.viewModel.todos.enumerated()), id: \.element.id) { index, todo in
  ...
}
```

이것은 컴파일되지만, 우리는 성능 문제를 뷰로 옮긴 것에 불과합니다: 이 본문이 평가될 때마다 전체 새로운 배열이 할당될 가능성이 있습니다.

그러나 열거된 컬렉션을 이러한 뷰에 직접 전달할 수 있다 하더라도, 인덱스로 Identifiable 요소는 많은 다른 문제를 일으킵니다.

인덱스 서브스크립트를 통해 요소를 변경하는 모든 뷰 모델 메서드의 성능을 크게 향상시키고 단순화할 수는 있지만:

```swift
class TodosViewModel: ObservableObject {
  ...
  func todoCheckboxToggled(at index: Int) {
    self.todos[index].isComplete.toggle()
    // TODO: API 클라이언트를 사용하여 백엔드에서 todo 업데이트
  }
}
```

이 엔드포인트에 비동기 작업을 추가할 때 나중에 이 인덱스를 사용하지 않도록 주의해야 합니다. 인덱스는 안정적인 식별자가 아닙니다: todos는 언제든지 이동하고 제거될 수 있으며, "Buy lettuce"를 식별하는 인덱스가 순간적으로 "Call Mom"을 식별할 수 있거나, 더 나쁘게는 완전히 유효하지 않은 인덱스가 되어 애플리케이션이 크래시될 수 있습니다!

```swift
class TodosViewModel: ObservableObject {
  ...
  func todoCheckboxToggled(at index: Int) async {
    self.todos[index].isComplete.toggle()
    
    do {
      // ❌ 잘못된 todo를 업데이트하거나 크래시할 수 있습니다!
      self.todos[index] = try await self.apiClient.updateTodo(self.todos[index]) 
    } catch {
      // 오류 처리
    }
  }
}
```

비동기 작업을 수행한 후 특정 todo에 접근해야 할 때는 배열을 순회하는 작업을 반드시 수행해야 합니다:

```swift
class TodosViewModel: ObservableObject {
  ...
  func todoCheckboxToggled(at index: Int) async {
    self.todos[index].isComplete.toggle()
    
    // 1️⃣ 비동기 작업을 시작하기 전에 todo의 id 참조를 가져옵니다
    let id = self.todos[index].id
  
    do {
      // 2️⃣ 백엔드에서 todo를 업데이트합니다
      let updatedTodo = try await self.apiClient.updateTodo(self.todos[index])
              
      // 3️⃣ 비동기 작업이 끝난 후 todo의 업데이트된 인덱스를 찾습니다
      let updatedIndex = self.todos.firstIndex(where: { $0.id == id })!
      
      // 4️⃣ 올바른 todo를 업데이트합니다
      self.todos[updatedIndex] = updatedTodo
    } catch {
      // 오류 처리
    }
  }
}
```

### 소개: 식별된 컬렉션

식별된 컬렉션은 Identifiable 요소 컬렉션을 편리하고 성능 좋게 다루기 위한 데이터 구조를 제공하여 이러한 모든 문제를 해결하도록 설계되었습니다.

대부분의 경우, `Array`를 `IdentifiedArray`로 단순히 교체할 수 있습니다:

```swift
import IdentifiedCollections

class TodosViewModel: ObservableObject {
  @Published var todos: IdentifiedArrayOf<Todo> = []
  ...
}
```

그리고 비동기 작업이 수행된 후에도 식별자 기반 서브스크립트를 통해 요소를 직접 변경할 수 있습니다. 순회가 필요 없습니다:

```swift
class TodosViewModel: ObservableObject {
  ...
  func todoCheckboxToggled(at id: Todo.ID) async {
    self.todos[id: id]?.isComplete.toggle()
    
    do {
      // 1️⃣ 백엔드에서 todo를 업데이트하고 식별된 배열에서 이를 변경합니다.
      self.todos[id: id] = try await self.apiClient.updateTodo(self.todos[id: id]!)
    } catch {
      // 오류 처리
    }

    // 2️⃣단계는 없습니다 😆
  }
}
```

또한 식별된 배열을 `List`와 `ForEach`와 같은 뷰에 아무런 문제 없이 전달할 수 있습니다:

```swift
List(self.viewModel.todos) { todo in
  ...
}
```

식별된 배열은 SwiftUI 애플리케이션뿐만 아니라
[Composable Architecture](https://github.com/pointfreeco/swift-composable-architecture)로 작성된 애플리케이션과 통합되도록 설계되었습니다.

### 설계

`IdentifiedArray`는 애플의 [Swift Collections](https://github.com/apple/swift-collections)의 [`OrderedDictionary`](https://github.com/apple/swift-collections/blob/main/Documentation/OrderedDictionary.md) 타입을 감싼 경량 래퍼입니다.
많은 동일한 성능 특성과 설계 고려 사항을 공유하지만, 애플리케이션 상태에서 Identifiable 요소 컬렉션을 유지하는 문제를 해결하는 데 더 적합합니다.

`IdentifiedArray`는 불변성을 깨뜨릴 수 있는 `OrderedDictionary`의 세부 정보를 노출하지 않습니다. 예를 들어, `OrderedDictionary<ID, Identifiable>`는 키와 일치하지 않는 식별자를 가진 값을 자유롭게 가질 수 있으며, 여러 값이 동일한 id를 가질 수 있지만 `IdentifiedArray`는 이러한 상황을 허용하지 않습니다.

[`OrderedSet`](https://github.com/apple/swift-collections/blob/main/Documentation/OrderedSet.md)와는 달리,
`IdentifiedArray`는 `Element` 타입이 `Hashable` 프로토콜을 준수할 것을 요구하지 않습니다. 이는 어렵거나 불가능할 수 있으며, 해싱 품질 등의 문제를 제기할 수 있습니다.

`IdentifiedArray`는 심지어 `Element`가 `Identifiable`을 준수할 필요도 없습니다. SwiftUI의 `List`와 `ForEach` 뷰가 요소의 식별자로

 `id` 키 경로를 사용하는 것처럼,
`IdentifiedArray`는 키 경로로 구성할 수 있습니다:

```swift  
var numbers = IdentifiedArray(id: \Int.self)
```

### 성능

`IdentifiedArray`는 `OrderedDictionary`의 성능 특성을 일치시키도록 설계되었습니다.
[Swift Collections Benchmark](https://github.com/apple/swift-collections-benchmark)으로 벤치마크되었습니다:

![](https://github.com/pointfreeco/swift-identified-collections/blob/main/.github/benchmark.png)

### 설치

Identified Collections를 Xcode 프로젝트에 패키지 종속성으로 추가할 수 있습니다.

[https://github.com/pointfreeco/swift-identified-collections](https://github.com/pointfreeco/swift-identified-collections)

Identified Collections를 [SwiftPM](https://swift.org/package-manager/) 프로젝트에서 사용하려면 `Package.swift`에 `dependencies` 절을 추가하면 됩니다:

``` swift
dependencies: [
  .package(url: "https://github.com/pointfreeco/swift-identified-collections", from: "0.5.0")
],
```

## 주제

### Collections

- ``IdentifiedArray``
