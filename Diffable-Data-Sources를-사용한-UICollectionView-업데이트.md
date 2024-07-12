## Diffable Data Sources를 사용한 UICollectionView 업데이트

### 개요
컬렉션 뷰는 섹션과 아이템의 형태로 데이터를 표시하며, 이를 효율적으로 관리하기 위해 UICollectionViewDiffableDataSource를 사용할 수 있습니다. Diffable Data Source는 데이터 변경 사항을 추적하고 쉽게 업데이트할 수 있도록 도와줍니다.

### 핵심 개념
1. **Diffable Data Source**: 안정적인 식별자를 사용하여 섹션과 아이템을 관리합니다.
2. **식별자(Identifier)**: Hashable 프로토콜을 준수해야 하며, 데이터 변경을 효율적으로 관리할 수 있습니다.
3. **스냅샷(Snapshot)**: 컬렉션 뷰의 현재 상태를 나타내며, 스냅샷 간의 차이를 계산하여 변경 사항을 적용합니다.

### Diffable Data Source 설정

#### 데이터 모델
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

#### 섹션 및 데이터 소스 정의
```swift
private enum RecipeListSection: Int {
    case main
}

private var recipeListDataSource: UICollectionViewDiffableDataSource<RecipeListSection, Recipe.ID>!
```

### Diffable Data Source 구성

#### 셀 등록 및 데이터 소스 초기화
```swift
private func configureDataSource() {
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

    recipeListDataSource = UICollectionViewDiffableDataSource(collectionView: collectionView) { collectionView, indexPath, identifier -> UICollectionViewCell in
        let recipe = dataStore.recipe(with: identifier)!
        return collectionView.dequeueConfiguredReusableCell(using: recipeCellRegistration, for: indexPath, item: recipe)
    }
}
```

### 데이터 로드 및 스냅샷 적용
```swift
private func loadRecipeData() {
    guard let recipeIds = recipeSplitViewController.selectedRecipes?.recipeIds() else { return }
    
    var snapshot = NSDiffableDataSourceSnapshot<RecipeListSection, Recipe.ID>()
    snapshot.appendSections([.main])
    snapshot.appendItems(recipeIds, toSection: .main)
    recipeListDataSource.applySnapshotUsingReloadData(snapshot)
}
```

### 데이터 변경 처리

#### 데이터 변경 알림 등록
```swift
NotificationCenter.default.addObserver(
    self,
    selector: #selector(selectedRecipesDidChange(_:)),
    name: .selectedRecipesDidChange,
    object: nil
)
```

#### 데이터 변경 시 스냅샷 적용
```swift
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
```swift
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

### 결론
Diffable Data Sources를 사용하면 UICollectionView의 데이터를 효율적으로 관리하고 업데이트할 수 있습니다. 안정적인 식별자를 사용하여 데이터의 일관성을 유지하고, 스냅샷을 통해 변경 사항을 손쉽게 반영할 수 있습니다. 이 접근 방식은 특히 데이터의 빈번한 추가, 삭제 및 수정이 필요한 앱에서 매우 유용합니다.