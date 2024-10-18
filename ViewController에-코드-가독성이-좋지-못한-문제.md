## 문제 상황
ViewController에 뷰 관련 코드와 데이터 바인딩 관련 코드가 모두 포함되어 있어 코드의 가독성이 좋지 못했습니다. ViewController가 많은 역할을 맡아서, 코드의 양이 많아짐에 따라 코드 유지보수와 관리가 어려워지는 문제가 발생했습니다.

## 원인 분석
ViewController에 뷰 관련 코드와 데이터 바인딩 관련 코드가 모두 포함되어 있었습니다. ViewController에 많은 역할을 할당하게 되어 코드의 양이 많아졌습니다.

## 해결 방안
별도의 View 파일을 생성하여, UI 관련 코드를 View 파일로 옮기고, ViewController는 주로 데이터 바인딩 처리 로직에만 집중하도록 분리했습니다.

ViewController의 초기화 시점에 명시한 제네릭 타입의 View 객체의 인스턴스를 생성하고, loadView 시점에 View를 교체해 줄 수 있도록 코드를 작성했습니다.
```swift
final class HomeViewController: BaseViewController<HomeView> {


}
```

```swift
class BaseViewController<RootView: UIView>: UIViewController {
    
    let rootView: RootView
    
    init() {
        self.rootView = RootView()
        super.init(nibName: nil, bundle: nil)
    }
    
    required init?(coder: NSCoder) {
        fatalError("init(coder:) has not been implemented")
    }
    
    override func loadView() {
        view = rootView
    }

    ...
    
}
```

이로 인해 코드의 가독성 향상 및 유지보수와 관리가 용이해지게 개선할 수 있었습니다.

