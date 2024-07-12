원본
[Apple Updating Collection Views Using Diffable Data Sources](https://developer.apple.com/documentation/uikit/views_and_controls/collection_views/updating_collection_views_using_diffable_data_sources)

### 컬렉션 뷰 데이터 관리

#### 개요
컬렉션 뷰는 데이터를 섹션과 아이템 형태로 표시하며, 이를 통해 앱은 데이터를 삽입, 삭제, 이동할 수 있습니다. 예를 들어, 샘플 앱은 레시피를 컬렉션 뷰에 표시하고, 사용자는 레시피를 추가, 삭제, 즐겨찾기로 표시할 수 있습니다. 이러한 작업을 위해 컬렉션 뷰 내 데이터의 삽입, 삭제, 이동 및 업데이트를 처리해야 합니다.

#### UICollectionViewDataSource
컬렉션 뷰를 채울 때는 `UICollectionViewDataSource` 프로토콜을 채택한 커스텀 데이터 소스를 생성합니다. 데이터를 최신 상태로 유지하려면 변경된 부분을 확인하고 배치 업데이트를 수행해야 합니다. 이는 삽입, 삭제, 이동을 신중하게 조정하는 과정을 필요로 합니다.

#### UICollectionViewDiffableDataSource
이 과정의 복잡성을 줄이기 위해 샘플 앱은 `UICollectionViewDiffableDataSource` 객체를 사용합니다. Diffable data source는 섹션과 아이템 식별자의 목록을 저장하여 각 섹션과 아이템의 정체성을 나타냅니다. 이는 인덱스와 인덱스 경로를 사용하는 커스텀 데이터 소스와 달리, 안정적이고 변경되지 않는 식별자를 사용합니다. 식별자를 사용하면 컬렉션 뷰 내 위치를 몰라도 섹션이나 아이템을 참조할 수 있습니다.

#### 테이블 뷰에도 적용 가능
이 개념은 테이블 뷰에도 적용됩니다. 테이블 뷰에서 diffable data source를 사용하는 방법에 대한 자세한 내용은 `UITableViewDiffableDataSource`를 참조하세요.

#### Hashable 프로토콜
식별자로 값을 사용하려면 해당 데이터 타입이 `Hashable` 프로토콜을 준수해야 합니다. 해싱은 Set, Dictionary 및 스냅샷(NSDiffableDataSourceSnapshot 및 NSDiffableDataSourceSectionSnapshot 인스턴스)과 같은 데이터 컬렉션이 값을 키로 사용하여 빠르고 효율적인 조회를 할 수 있도록 합니다. Hashable 타입은 `Equatable` 프로토콜도 준수하므로, 식별자는 올바르게 동등성을 구현해야 합니다.

#### 해시와 동등성
식별자가 해시 가능하고 동등성을 가지므로, diffable data source는 현재 스냅샷과 다른 스냅샷 간의 차이를 확인할 수 있습니다. 그런 다음 이러한 차이에 따라 컬렉션 뷰 내에서 섹션과 아이템을 삽입, 삭제 및 이동할 수 있습니다. 이를 통해 배치 업데이트를 수행하는 커스텀 코드를 작성할 필요가 없습니다.

#### 중요한 점
- 두 개의 식별자가 동등한 경우 항상 동일한 해시 값을 가져야 합니다. 반면, 동일한 해시 값을 가진 두 값은 반드시 동등할 필요는 없습니다. 이를 해시 충돌이라고 합니다.
- 효율성을 높이기 위해 해시 충돌의 수를 최소화해야 합니다. 해시 충돌이 많으면 데이터 컬렉션에서 조회 성능이 저하될 수 있습니다.

### Diffable Data Source 정의 

#### 개요
이 샘플 프로젝트에서는 `RecipeListViewController`가 컬렉션 뷰에 레시피 목록을 표시합니다. 이를 위해 diffable data source를 저장할 인스턴스 변수를 정의합니다.

```swift
private var recipeListDataSource: UICollectionViewDiffableDataSource<RecipeListSection, Recipe.ID>!
```

`RecipeListViewController`는 `RecipeListSection`을 섹션 식별자 타입으로, `Recipe.ID`를 아이템 식별자 타입으로 선언합니다. 이 식별자 타입은 데이터 소스가 포함하는 값의 타입을 알려줍니다.

#### 섹션 식별자
섹션 식별자로 `RecipeListSection`을 사용합니다. 이 열거형은 `Int` 타입의 원시 값을 가지며 각 섹션을 식별합니다. 샘플에서는 하나의 섹션(main)만 있으며, 이는 레시피 목록을 표시합니다.

```swift
private enum RecipeListSection: Int {
    case main
}
```

#### 아이템 식별자
아이템 식별자로 `Recipe.ID`를 사용합니다. 이 타입은 다음과 같이 정의된 `Recipe` 구조체에서 가져옵니다:

```swift
struct Recipe: Identifiable, Codable {
    var id: Int
    var title: String
    var prepTime: Int
    var cookTime: Int
    var servings: String
    var ingredients: String
    var directions: String
    var isFavorite: Bool
    var collections: [String]
    fileprivate var addedOn: Date? = Date()
    fileprivate var imageNames: [String]
}
```

이 구조체는 `Identifiable` 프로토콜을 준수하며, 이로 인해 자동으로 `id` 속성을 노출합니다. 이 속성은 해시 가능해야 하며, 따라서 `Recipe.ID`를 아이템 식별자 타입으로 사용할 수 있습니다.

#### Hashable 프로토콜
`Recipe` 구조체는 `Hashable` 프로토콜을 준수하지 않습니다. diffable data source와 스냅샷에 저장된 아이템은 레시피 식별자(`Recipe.ID`)만 포함하며, 전체 레시피 데이터를 포함하지 않기 때문에 해시 가능할 필요가 없습니다.

#### 최적화
`recipeListDataSource`에 `Recipe.ID`를 아이템 식별자 타입으로 사용하는 것은 데이터 소스와 스냅샷이 `Recipe.ID` 값만 포함함을 의미합니다. 이 접근 방식은 컬렉션 뷰의 성능을 최적화합니다. 식별자 타입이 단순하고 해시 가능하기 때문입니다.

### Diffable Data Source 구성 

#### 데이터 소스 구성
1. **데이터 소스 생성**
   - `RecipeListViewController`는 `configureDataSource()` 메서드에서 diffable data source를 설정합니다. 이 메서드는 `viewDidLoad()` 메서드에서 호출됩니다.
   
2. **셀 등록**
   - `configureDataSource()` 메서드는 셀 등록을 생성하고 각 셀을 레시피 데이터로 구성하는 클로저를 제공합니다.

```swift
private func configureDataSource() {
    // 셀 등록 생성
    let recipeCellRegistration = UICollectionView.CellRegistration<UICollectionViewListCell, Recipe> { cell, indexPath, recipe in
        var contentConfiguration = UIListContentConfiguration.subtitleCell()
        contentConfiguration.text = recipe.title
        contentConfiguration.secondaryText = recipe.subtitle
        contentConfiguration.image = recipe.smallImage
        contentConfiguration.imageProperties.cornerRadius = 4
        contentConfiguration.imageProperties.maximumSize = CGSize(width: 60, height: 60)
        
        cell.contentConfiguration = contentConfiguration
        
        if recipe.isFavorite {
            let image = UIImage(systemName: "heart.fill")
            let accessoryConfiguration = UICellAccessory.CustomViewConfiguration(customView: UIImageView(image: image),
                                                                                 placement: .trailing(displayed: .always),
                                                                                 tintColor: .secondaryLabel)
            cell.accessories = [.customView(configuration: accessoryConfiguration)]
        } else {
            cell.accessories = []
        }
    }

    // diffable data source 생성 및 셀 프로바이더 설정
    recipeListDataSource = UICollectionViewDiffableDataSource(collectionView: collectionView) {
        collectionView, indexPath, identifier -> UICollectionViewCell in
        let recipe = dataStore.recipe(with: identifier)!
        return collectionView.dequeueConfiguredReusableCell(using: recipeCellRegistration, for: indexPath, item: recipe)
    }
}
```

#### 데이터 로드
1. **데이터 초기 로드**
   - `RecipeListViewController`는 `loadRecipeData()` 메서드를 호출하여 데이터 소스에 데이터를 초기 로드합니다. 이 메서드는 레시피 식별자의 목록을 검색하고 `NSDiffableDataSourceSnapshot` 인스턴스를 생성합니다.

```swift
private func loadRecipeData() {
    // 선택된 사이드바 항목에 따라 레시피 식별자 목록을 검색
    guard let recipeIds = recipeSplitViewController.selectedRecipes?.recipeIds()
    else { return }
    
    // 스냅샷 생성 및 데이터 추가
    var snapshot = NSDiffableDataSourceSnapshot<RecipeListSection, Recipe.ID>()
    snapshot.appendSections([.main])
    snapshot.appendItems(recipeIds, toSection: .main)
    recipeListDataSource.applySnapshotUsingReloadData(snapshot)
}
```

#### 중요한 점
- 각 아이템 식별자는 스냅샷 내에서 고유해야 하며, 여러 위치에 나타날 수 없습니다.
- 섹션 식별자도 고유해야 하며, 스냅샷 내 여러 위치에 존재할 수 없습니다.

이 을 통해 Diffable Data Source 구성과 데이터를 컬렉션 뷰에 로드하는 방법을 쉽게 이해하고 적용할 수 있기를 바랍니다.

### 아이템 삽입, 삭제 및 이동 

#### 데이터 변경 유형
사용자는 레시피 데이터를 두 가지 방법으로 변경할 수 있습니다:
1. **데이터 컬렉션 자체의 변경**: 레시피 추가, 제거, 재정렬
2. **기존 아이템의 속성 변경**: 레시피 이름 변경, 즐겨찾기 표시

#### 데이터 컬렉션 변경 처리
- 새로운 스냅샷을 생성하고 이를 diffable data source에 적용합니다.
- 데이터 소스는 현재 스냅샷과 새로운 스냅샷을 비교하여 변경 사항을 결정하고 컬렉션 뷰에 적용합니다.
- 데이터 변경 사항은 앱에서 감지하여 스냅샷을 업데이트합니다.

#### NotificationCenter 사용
- 앱은 `NotificationCenter`를 사용하여 데이터 변경 사항을 보고합니다.
- 예: 사용자가 레시피를 추가/제거한 후 `selectedRecipesDidChange` 알림을 전송합니다.
- `RecipeListViewController`는 해당 알림을 관찰하고 처리합니다.

```swift
NotificationCenter.default.addObserver(
    self,
    selector: #selector(selectedRecipesDidChange(_:)),
    name: .selectedRecipesDidChange,
    object: nil
)

@objc
private func selectedRecipesDidChange(_ notification: Notification) {
    guard
        let userInfo = notification.userInfo,
        let selectedRecipeIds = userInfo[NotificationKeys.selectedRecipeIds] as? [Recipe.ID]
    else { return }
    
    var snapshot = NSDiffableDataSourceSnapshot<RecipeListSection, Recipe.ID>()
    snapshot.appendSections([.main])
    snapshot.appendItems(selectedRecipeIds, toSection: .main)
    recipeListDataSource.apply(snapshot, animatingDifferences: true)
    selectRecipeIfNeeded()
}
```

#### 기존 아이템 업데이트
- 데이터 변경 시 `recipeDidChange` 알림을 전송하여 다른 부분에 알림을 보냅니다.
- `RecipeListViewController`는 해당 알림을 관찰하고 변경된 아이템만 업데이트합니다.

```swift
NotificationCenter.default.addObserver(
    self,
    selector: #selector(recipeDidChange(_:)),
    name: .recipeDidChange,
    object: nil
)

@objc
private func recipeDidChange(_ notification: Notification) {
    guard
        let userInfo = notification.userInfo,
        let recipeId = userInfo[NotificationKeys.recipeId] as? Recipe.ID,
        recipeListDataSource.indexPath(for: recipeId) != nil
    else { return }
    
    var snapshot = recipeListDataSource.snapshot()
    snapshot.reconfigureItems([recipeId])
    recipeListDataSource.apply(snapshot, animatingDifferences: true)
}
```

#### 경량 데이터 구조로 스냅샷 채우기
- 식별자를 저장하는 대신, 경량 데이터 구조를 사용해 스냅샷을 채울 수 있습니다.
- 예: `SidebarViewController`에서 사용

```swift
private struct SidebarItem: Hashable {
    let title: String
    let type: SidebarItemType
    
    enum SidebarItemType {
        case standard, collection, expandableHeader
    }
}

private func createSnapshotOfStandardItems() -> NSDiffableDataSourceSectionSnapshot<SidebarItem> {
    let items = [
        SidebarItem(title: StandardSidebarItem.all.rawValue, type: .standard),
        SidebarItem(title: StandardSidebarItem.favorites.rawValue, type: .standard),
        SidebarItem(title: StandardSidebarItem.recents.rawValue, type: .standard)
    ]
    return createSidebarItemSnapshot(.standardItems, items: items)
}
```

#### 한계점 및 트레이드오프
- 데이터 구조로 스냅샷을 채우면 diffable data source가 정체성을 추적할 수 없습니다.
- 변경 시 이전 아이템을 삭제하고 새로운 아이템을 삽입하는 것으로 인식합니다.
- `reconfigureItems(:)` 또는 `reloadItems(:)` 메서드를 사용할 수 없습니다.
- 애니메이션이 필요한 경우 성능 저하 및 UI 상태 손실 가능성 존재.

#### 권장 사항
- 데이터 소스는 가능한 한 식별자로 채우는 것이 좋습니다.
- 식별자가 중요하지 않은 간단한 사용 사례에만 데이터 구조를 사용하세요.

```mermaid
graph TD
    A[DataStore] -->|provides data| B[UICollectionViewDiffableDataSource]
    B -->|populates| C[UICollectionView]
    C -->|displays| D[UICollectionViewCell]
    E[RecipeListViewController] -->|configures| B
    E -->|triggers data load| A
    E -->|updates snapshot| B
    B -->|updates collection view| C
    E -->|listens for notifications| F[NotificationCenter]
    F -->|notifies changes| E
    E -->|handles changes| B
    
    G[RecipeSplitViewController] -->|provides selected recipes| E
    E -->|requests recipes| G
    G -->|fetches data| A
    G -->|listens for notifications| F
    F -->|notifies changes| G
    G -->|posts selected recipes change| F
    G -->|displays recipe details| H[RecipeDetailViewController]

    H -->|requests recipe data| A
    G -->|provides recipe data| H
    H -->|updates UI| H
    H -->|listens for notifications| F

    subgraph Recipe Handling
        E
        G
        H
    end

    subgraph Data Handling
        A
        B
        C
        D
    end

    subgraph Notifications
        F
    end
```