## Diffable Data Sources를 사용한 컬렉션 뷰 업데이트

### 개요
컬렉션 뷰는 섹션과 아이템의 형태로 데이터를 표시하며, 데이터를 표시하는 앱은 이 섹션과 아이템을 뷰에 삽입합니다. 앱은 또한 섹션과 아이템을 삭제하거나 이동해야 할 수도 있습니다. 예를 들어, 이 프로젝트의 샘플 앱은 컬렉션 뷰에 레시피를 표시하며, 사용자는 레시피를 추가 및 삭제하고, 즐겨찾기로 표시할 수 있습니다. 이러한 작업을 지원하기 위해 샘플 앱은 컬렉션 뷰 내에서 데이터의 삽입, 삭제, 이동 및 업데이트를 처리합니다.

앱에서 컬렉션 뷰를 채울 때 UICollectionViewDataSource 프로토콜을 채택하는 커스텀 데이터 소스를 생성할 수 있습니다. 컬렉션 뷰의 정보를 최신 상태로 유지하기 위해 데이터가 변경된 부분을 확인하고, 그 변경 사항에 따라 배치 업데이트를 수행해야 합니다. 이는 삽입, 삭제 및 이동의 신중한 조정을 요구하는 과정입니다.

이 과정의 복잡성을 피하기 위해 샘플 앱은 UICollectionViewDiffableDataSource 객체를 사용합니다. Diffable data source는 섹션과 아이템 식별자의 목록을 저장하여 컬렉션 뷰에 포함된 각 섹션과 아이템의 정체성을 나타냅니다. 이 식별자는 안정적이며 변경되지 않습니다. 반면, UICollectionViewDataSource를 준수하는 커스텀 데이터 소스는 안정적이지 않은 인덱스와 인덱스 경로를 사용합니다. 이들은 섹션과 아이템의 위치를 나타내며, 데이터 소스가 컬렉션 뷰의 콘텐츠를 추가, 제거 및 재배열할 때 변경될 수 있습니다. 그러나 식별자를 사용하면 diffable data source는 컬렉션 뷰 내의 위치를 알지 못해도 섹션이나 아이템을 참조할 수 있습니다.

> 참고: 이 샘플은 컬렉션 뷰를 사용하여 데이터를 표시하지만, 여기서 다루는 개념은 테이블 뷰에도 적용됩니다. 테이블 뷰에서 diffable data source를 사용하는 방법에 대한 자세한 내용은 UITableViewDiffableDataSource를 참조하세요.

값을 식별자로 사용하려면 해당 데이터 타입이 Hashable 프로토콜을 준수해야 합니다. 해싱은 Set, Dictionary 및 스냅샷(NSDiffableDataSourceSnapshot 및 NSDiffableDataSourceSectionSnapshot 인스턴스)과 같은 데이터 컬렉션이 값을 키로 사용하여 빠르고 효율적인 조회를 할 수 있도록 합니다. Hashable 타입은 Equatable 프로토콜도 준수하므로, 식별자는 올바르게 동등성을 구현해야 합니다. 자세한 내용은 Equatable을 참조하세요.

식별자가 해시 가능하고 동등성을 가지므로, diffable data source는 현재 스냅샷과 다른 스냅샷 간의 차이를 확인할 수 있습니다. 그런 다음 이러한 차이에 따라 컬렉션 뷰 내에서 섹션과 아이템을 삽입, 삭제 및 이동할 수 있으며, 배치 업데이트를 수행하는 커스텀 코드를 작성할 필요가 없습니다.

> 중요한 점: 두 개의 식별자가 동등한 경우 항상 동일한 해시 값을 가져야 합니다. 그러나 그 반대는 참이 아닙니다. 동일한 해시 값을 가진 두 값은 반드시 동등할 필요는 없습니다. 이러한 상황을 해시 충돌이라고 합니다. 효율성을 높이려면 다른 해시 값을 가진 불일치 식별자가 있는지 확인하세요. 피할 수 없는 경우를 제외하고, 해시 충돌의 수를 최소화해야 합니다. 그렇지 않으면 데이터 컬렉션에서 조회 성능이 저하될 수 있습니다.

### Diffable Data Source 정의

이 샘플 프로젝트에서는 RecipeListViewController가 컬렉션 뷰에 레시피 목록을 표시합니다. 컨트롤러가 레시피를 표시하기 전에 diffable data source를 저장할 인스턴스 변수를 정의합니다.

```swift
private var recipeListDataSource: UICollectionViewDiffableDataSource<RecipeListSection, Recipe.ID>!
```

RecipeListViewController는 recipeListDataSource를 RecipeListSection을 섹션 식별자 타입으로, Recipe.ID를 아이템 식별자 타입으로 선언합니다. 이러한 식별자 타입은 데이터 소스가 포함하는 값의 타입을 알려줍니다.

섹션 식별자 타입으로 recipeListDataSource는 RecipeListSection을 사용합니다. 이 열거형은 Int 타입의 원시 값을 가지며(스위프트에서 Int는 해시 가능함), 각 열거형 케이스는 컬렉션 뷰의 섹션을 식별합니다. 샘플에서는 하나의 섹션(main)만 있으며, 이는 레시피 목록을 표시합니다.

```swift
private enum RecipeListSection: Int {
    case main
}
```

아이템 식별자 타입으로 recipeListDataSource는 Recipe.ID를 사용합니다. 이 타입은 다음과 같이 정의된 Recipe 구조체에서 가져옵니다:

```swift
struct Recipe: Identifiable, Codable {
    var id: Int
    var title: String
    var prepTime: Int   // 초 단위.
    var cookTime: Int   // 초 단위.
    var servings: String
    var ingredients: String
    var directions: String
    var isFavorite: Bool
    var collections: [String]
    fileprivate var addedOn: Date? = Date()
    fileprivate var imageNames: [String]
}
```

이 구조체는 Identifiable 프로토콜을 준수하며, 이 프로토콜은 구조체에 id 속성을 포함할 것을 요구합니다. Identifiable을 준수함으로써 Recipe 구조체는 자동으로 연관 타입 ID를 노출합니다. 이 타입은 구조체의 id 속성 선언에 따라 결정되며, 이 타입은 해시 가능해야 합니다. 따라서 샘플 앱은 Recipe.ID를 아이템 식별자 타입으로 사용할 수 있습니다.

> 참고: Recipe 구조체는 Hashable 프로토콜을 준수하지 않습니다. 이 구조체가 해시 가능할 필요는 없습니다. 왜냐하면 diffable data source와 스냅샷에 저장된 아이템은 완전한 레시피 구조체가 아니라 레시피 식별자(각 레시피에 대해 기본 데이터 저장소에서 제공하는 Recipe.ID 값)이기 때문입니다.

recipeListDataSource에 Recipe.ID를 아이템 식별자 타입으로 사용하는 것은 데이터 소스와 이에 적용된 스냅샷이 완전한 레시피 데이터를 포함하지 않고 Recipe.ID 값만 포함함을 의미합니다. 이 접근 방식은 컬렉션 뷰에 레시피를 표시할 때 diffable data source의 성능을 최적화합니다. 왜냐하면 식별자 타입이 단순하고 해시 가능하기 때문입니다.

### Diffable Data Source 구성

diffable data source의 데이터를 컬렉션 뷰에 채우기 전에 샘플 앱은 데이터 소스를 구성합니다. 앱은 UICollectionViewDiffableDataSource 인스턴스를 생성하고, 컬렉션 뷰의 셀을 구성하고 반환하는 클로저인 셀 프로바이더를 설정합니다.

RecipeListViewController는 configureDataSource()라는 헬퍼 메서드에서 recipeListDataSource를 구성합니다. 뷰 컨트롤러는 viewDidLoad() 메서드에서 이 메서드를 호출합니다.

configureDataSource() 메서드는 셀 등록을 생성하고 각 셀을 레시피 데이터로 구성하는 핸들러 클로저를 제공합니다. 이 클로저는 Recipe 인스턴스를 받아 셀을 구성합니다.

> 참고: 셀 등록의 아이템 타입은 diffable data source가 사용하는 아이템 식별자 타입과 일치할 필요가 없습니다.

다음으로, configureDataSource()는 UICollectionViewDiffableDataSource 인스턴스를 생성하고 셀 프로바이더 클로저를 정의합니다. 이 클로저는 레시피의 식별자를 받습니다. 그런 다음 식별자를 사용하여 기본 데이터 저장소에서 레시피를 검색하고 레시피 구조체를 셀 등록의 핸들러 클로저에 전달합니다.

```swift
private func configureDataSource() {
    // diffable data source가 사용할 셀 등록 생성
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

    // diffable data source와 그 셀 프로바

이더 생성
    recipeListDataSource = UICollectionViewDiffableDataSource(collectionView: collectionView) {
        collectionView, indexPath, identifier -> UICollectionViewCell in
        // `identifier`는 `Recipe.ID`의 인스턴스입니다.
        // 이를 사용하여 기본 데이터 저장소에서 레시피를 검색합니다.
        let recipe = dataStore.recipe(with: identifier)!
        return collectionView.dequeueConfiguredReusableCell(using: recipeCellRegistration, for: indexPath, item: recipe)
    }
}
```

### Diffable Data Source에 식별자 로드

diffable data source를 구성한 후, RecipeListViewController는 헬퍼 메서드 loadRecipeData()를 호출하여 데이터 소스에 데이터를 초기 로드합니다. 이는 차례로 컬렉션 뷰에 레시피를 채웁니다. 이 메서드는 레시피 식별자의 목록을 검색하고 NSDiffableDataSourceSnapshot 인스턴스를 생성합니다. 그런 다음 메인 섹션과 레시피 식별자를 스냅샷에 추가합니다. 마지막으로 메서드는 applySnapshotUsingReloadData(_:)를 호출하여 스냅샷을 데이터 소스에 적용하여, 차이를 계산하거나 변경 사항을 애니메이션으로 표시하지 않고 컬렉션 뷰를 스냅샷의 데이터 상태로 리셋합니다.

```swift
private func loadRecipeData() {
    // 선택된 사이드바 항목(예: 모든 레시피 또는 즐겨찾기)에 따라 결정된 레시피 식별자 목록을 검색합니다.
    guard let recipeIds = recipeSplitViewController.selectedRecipes?.recipeIds()
    else { return }
    
    // 새로운 스냅샷에 레시피 식별자를 추가하여 컬렉션 뷰를 업데이트하고, 스냅샷을 diffable data source에 적용합니다.
    var snapshot = NSDiffableDataSourceSnapshot<RecipeListSection, Recipe.ID>()
    snapshot.appendSections([.main])
    snapshot.appendItems(recipeIds, toSection: .main)
    recipeListDataSource.applySnapshotUsingReloadData(snapshot)
}
```

> 중요한 점: 각 아이템 식별자는 스냅샷 내에서 고유해야 합니다. 따라서 아이템 식별자는 스냅샷 내의 여러 위치에 나타날 수 없습니다. 섹션 식별자도 마찬가지로 고유해야 하며, 스냅샷 내의 여러 위치에 존재할 수 없습니다.

### 아이템 삽입, 삭제 및 이동

샘플 앱을 사용하는 사람들은 레시피 데이터를 다음과 같이 두 가지 유형으로 변경할 수 있습니다:
1. 데이터 컬렉션 자체의 변경: 레시피 추가, 제거 또는 재정렬.
2. 기존 아이템의 속성 변경: 레시피 이름 변경 또는 즐겨찾기로 표시.

데이터 컬렉션의 변경 사항을 처리하려면, 앱은 현재 데이터 컬렉션 상태를 나타내는 새로운 스냅샷을 생성하고 이를 diffable data source에 적용합니다. 데이터 소스는 현재 스냅샷과 새로운 스냅샷을 비교하여 변경 사항을 결정합니다. 그런 다음 이러한 변경 사항에 따라 컬렉션 뷰에 필요한 삽입, 삭제 및 이동 작업을 수행합니다.

Diffable data source는 현재 스냅샷과 새로운 스냅샷 간의 차이를 결정할 수 있지만, 데이터 컬렉션의 변경 사항을 모니터링하지 않습니다. 대신, 앱은 데이터 변경 사항을 감지하고 새로운 스냅샷을 적용하여 diffable data source에 변경 사항을 알려야 합니다.

> 참고: 앱은 NotificationCenter와 Combine과 같은 다양한 메커니즘을 사용하여 다른 부분에 데이터 변경 사항을 보고할 수 있습니다. 이 샘플에서는 NotificationCenter를 사용합니다.

예를 들어, 사용자가 레시피를 추가하거나 제거한 후 다른 부분에 레시피 목록이 변경되었음을 알리기 위해 샘플 앱은 selectedRecipesDidChange 알림을 전송하는 NotificationCenter를 사용합니다. 이를 받기 위해 RecipeListViewController는 selectedRecipesDidChange(_:)를 선택기로 하는 알림 관찰자를 추가합니다.

```swift
NotificationCenter.default.addObserver(
    self,
    selector: #selector(selectedRecipesDidChange(_:)),
    name: .selectedRecipesDidChange,
    object: nil
)
```

selectedRecipesDidChange(_:)는 loadRecipeData()와 유사하지만, applySnapshotUsingReloadData(_:) 대신 알림이 제공하는 선택된 레시피 식별자의 목록을 적용하기 위해 apply(_:animatingDifferences:)를 사용합니다. apply(_:animatingDifferences:) 메서드는 컬렉션 뷰에 표시된 데이터를 완전히 리셋하는 대신 점진적 업데이트를 수행합니다. 그리고 animatingDifferences가 true이므로, 컬렉션 뷰는 변경 사항을 애니메이션으로 표시합니다.

```swift
@objc
private func selectedRecipesDidChange(_ notification: Notification) {
    // 알림의 `userInfo` 딕셔너리에서 선택된 레시피 식별자의 스냅샷을 생성하고, 이를 diffable data source에 적용합니다.
    guard
        let userInfo = notification.userInfo,
        let selectedRecipeIds = userInfo[NotificationKeys.selectedRecipeIds] as? [Recipe.ID]
    else { return }
    
    var snapshot = NSDiffableDataSourceSnapshot<RecipeListSection, Recipe.ID>()
    snapshot.appendSections([.main])
    snapshot.appendItems(selectedRecipeIds, toSection: .main)
    recipeListDataSource.apply(snapshot, animatingDifferences: true)

    // 이 샘플 앱의 설계로 인해 보조(상세) 뷰 컨트롤러에 표시된 선택된 레시피가
    // 새로운 스냅샷에 존재하지만 스냅샷을 적용하기 전에는 컬렉션 뷰에 존재하지 않을 수 있습니다.
    // 예를 들어, 즐겨찾기 목록을 표시하는 동안 사용자가 `isFavorite` 버튼을 탭하여 선택된 레시피의 즐겨찾기 상태를 변경하면
    // 레시피가 즐겨찾기 목록에서 제거됩니다. 버튼을 다시 탭하면 레시피가 목록에 다시 나타납니다.
    // 이 시나리오에서는 선택된 레시피가 컬렉션 뷰에서 선택된 상태로 표시되도록 다시 선택해야 합니다.
    selectRecipeIfNeeded()
}
```

### 기존 아이템 업데이트

기존 아이템의 속성이 변경될 때, 앱은 diffable data source에서 현재 스냅샷을 검색하고 reconfigureItems(_:) 또는 reloadItems(_:)를 호출합니다. 그런 다음 업데이트된 스냅샷을 데이터 소스에 적용하여 지정된 아이템의 표시를 업데이트합니다.

다시 말해, 데이터 변경 사항을 감지하는 것은 diffable data source가 아니라 앱의 책임입니다.

레시피가 변경되었을 때 다른 부분에 이를 알리기 위해 샘플 앱은 recipeDidChange 알림을 전송합니다. RecipeListViewController는 recipeDidChange(_:)를 선택기로 하는 관찰자를 추가하여 알림을 받습니다.

```swift
NotificationCenter.default.addObserver(
    self,
    selector: #selector(recipeDidChange(_:)),
    name: .recipeDidChange,
    object: nil
)
```

recipeDidChange 알림은 단일 레시피 데이터가 변경되었음을 나타냅니다. 한 레시피만 변경되었기 때문에 컬렉션 뷰에 표시된 전체 레시피 목록을 업데이트할 필요가 없습니다. 대신, 샘플 앱은 변경된 레시피를 표시하는 셀만 업데이트합니다. 예를 들어, 사용자가 레시피를 즐겨찾기로 표시하면 해당 레시피 옆에 하트 아이콘이 나타납니다. 사용자가 즐겨찾기에서 해제하면 하트 아이콘이 사라집니다.

최신 레시피 데이터로 셀을 업데이트하기 위해, recipeDidChange(_:) 메서드는 diffable data source가 알림이 제공하는 레시피 식별자를 포함하고 있는지 확인합니다. 그런 다음 데이터 소스에서 현재 스냅샷을 검색하고 레시피 식별자를 전달하여 reconfigureItems(_:)를 호출합니다. 이 호출은 데이터 소스에 해당 레시피 식별자로 식별된 셀의 데이터를 업데이트하도록 지시합니다. 마지막으로, recipeDidChange(_:)는 업데이트된 스냅샷을 데이터 소스에 적용합니다.

```swift
@objc
private func recipeDidChange(_ notification: Notification) {
    guard
        // `userInfo` 딕셔너리에서 `recipeId`를 가져옵니다.
        let userInfo = notification.userInfo,
        let recipeId = userInfo[NotificationKeys.recipeId] as? Recipe.ID,
        // 데이터 소스가 해당 레시피를 포함하고 있는지 확인합니다.
        recipeListDataSource.indexPath(for: recipeId) != nil
    else { return }
    
    // diffable data source의 현재 스냅샷을 가져옵니다.
    var snapshot = recipeListDataSource.snapshot()
    // 컬렉션 뷰에 표시된 레시피의 데이터를 업데이트합니다.
    snapshot.reconfigureItems([recipeId])
    recipeListDataSource.apply(snapshot, animatingDifferences: true)
}
```

diffable data source는 업데이트된 스냅샷과 현재 스냅샷을 비교하고, 변경 사항을 적용합니다.

 이 경우, 변경된 레시피를 표시하는 아이템을 재구성하라는 요청을 처리합니다. 요청을 이행하기 위해 데이터 소스는 셀 프로바이더 클로저를 호출하여 업데이트된 레시피를 검색하고 최신 레시피 데이터로 셀을 구성합니다. 그리고 스냅샷을 적용할 때 animatingDifferences가 true이면 컬렉션 뷰는 셀의 시각적 변경 사항을 애니메이션으로 표시하여 하트 아이콘을 표시하거나 숨깁니다.

### 경량 데이터 구조로 스냅샷 채우기

식별자를 저장하는 대신, diffable data source와 스냅샷을 경량 데이터 구조로 채우는 방법도 있습니다. 데이터 구조 접근 방식은 편리하고 일부 상황에 적합할 수 있지만, 상당한 제한 사항과 트레이드오프가 있습니다. 예를 들어, Hashable과 Equatable 구현은 변경될 수 있는 구조체의 모든 속성을 포함해야 합니다. 구조체의 데이터가 변경되면 더 이상 이전 버전과 같지 않으며, 이는 diffable data source가 새로운 스냅샷을 적용할 때 변경 사항을 결정하는 데 사용됩니다.

샘플 앱은 이 접근 방식을 사용하여 사이드바에 아이템을 표시합니다. SidebarViewController에서 커스텀 구조체 SidebarItem은 사이드바 아이템의 속성을 정의합니다. 속성은 title과 type입니다.

```swift
private struct SidebarItem: Hashable {
    let title: String
    let type: SidebarItemType
    
    enum SidebarItemType {
        case standard, collection, expandableHeader
    }
}
```

이 속성들의 조합은 각 사이드바 아이템의 해시 값을 결정하며, 속성 값이 변경되지 않기 때문에 이 SidebarItem 구조체로 스냅샷을 채우는 것은 허용 가능한 사용 사례입니다.

```swift
private func createSnapshotOfStandardItems() -> NSDiffableDataSourceSectionSnapshot<SidebarItem> {
    let items = [
        SidebarItem(title: StandardSidebarItem.all.rawValue, type: .standard),
        SidebarItem(title: StandardSidebarItem.favorites.rawValue, type: .standard),
        SidebarItem(title: StandardSidebarItem.recents.rawValue, type: .standard)
    ]
    return createSidebarItemSnapshot(.standardItems, items: items)
}
```

이 접근 방식의 단점은 diffable data source가 정체성을 추적할 수 없다는 것입니다. 기존 아이템이 변경될 때마다 diffable data source는 이 변경을 이전 아이템을 삭제하고 새로운 아이템을 삽입하는 것으로 인식합니다. 결과적으로 컬렉션 뷰는 아이템에 연결된 중요한 상태를 잃습니다. 예를 들어, 아이템의 속성이 변경될 때마다 선택된 아이템이 선택 해제되며, 데이터 소스는 아이템을 삭제하고 새로운 아이템을 추가했다고 인식합니다.

또한 스냅샷을 적용할 때 animatingDifferences가 true인 경우, 모든 변경 사항은 이전 셀을 애니메이션으로 제거하고 새로운 셀을 애니메이션으로 추가하는 과정을 필요로 하며, 이는 성능에 부정적인 영향을 미치고 셀 내의 애니메이션과 같은 UI 상태를 잃을 수 있습니다.

또한, 데이터 구조로 스냅샷을 채울 때 reconfigureItems(_:) 또는 reloadItems(_:) 메서드를 사용할 수 없습니다. 이러한 메서드는 올바른 식별자를 필요로 하기 때문입니다. 변경된 데이터 구조로 새 스냅샷을 적용하는 것만이 기존 아이템의 데이터를 업데이트하는 유일한 메커니즘이며, 이는 diffable data source가 각 변경된 아이템에 대해 삭제 및 삽입을 수행하게 합니다.

diffable data source와 스냅샷에 데이터 구조를 직접 저장하는 것은 많은 실제 사용 사례에 대해 견고한 솔루션이 아닙니다. 데이터 소스는 정체성을 추적할 수 있는 능력을 잃기 때문입니다. 이 접근 방식은 간단한 사용 사례(예: 이 샘플의 사이드바 아이템) 또는 아이템의 정체성이 중요하지 않은 경우에만 사용하세요. 다른 모든 사용 사례에 대해, 또는 어떤 접근 방식을 사용할지 확실하지 않은 경우에는 diffable data source와 스냅샷을 올바른 식별자로 채우세요.