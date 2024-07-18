## Import
- 애플 프레임워크(first party)
- 모듈
- 라이브러리 (third party)
순으로 구분해서 작성한다.
```swift
import UIKit
// ✓
import DesignSystem
import Assets
// ✓
import SnapKit
import Then
```

## Class
- class 바로 밑 줄은 띄우지 않는다.
```swift
// ❌
public class BaseButton: UIControl {

    public typealias ViewBuilder = () -> [UIView]

// ✅
public class BaseButton: UIControl {
    public typealias ViewBuilder = () -> [UIView]
```

- 주석이 바로 밑에 위치하는 것은 허용한다.
```swift
public class SignupTermsView: BaseView {
    // MARK: UI Constant
    private let additionalPagePadding: CGFloat = 14
```

## Variable
- 변수 선언은 한 줄 씩 여백을 둔다
```swift
// ❌
private var headerComponents: [UIView] = []
private var contentComponents: [UIView] = []
private var footerComponents: [UIView] = []

// ✅
private var headerComponents: [UIView] = []

private var contentComponents: [UIView] = []
private var footerComponents: [UIView] = []
```
- 단, 두 변수의 연관성이 아주 높을 경우 붙여쓰기를 허용한다.
```swift
private var _onTap: PublishSubject<Void> = PublishSubject()
public var onTap: Observable<Void> {
    return _onTap.asObservable()
}
```

## UI declaration
- 관련 컴포넌트들은 ``// - 대문자 시작`` 주석으로 구분한다.
```swift
// MARK: UI Component
// - Padding view
lazy var contentView = UIView()
    
// - Page title
lazy var pageTitleLabel = UILabel().then {
    $0.text = "약관에 동의해주세요"
    $0.setTypo(.heading3)
    $0.textColor = .grey800
}
    
// - Page description
lazy var pageDescriptionLabel = UILabel().then {
    $0.text = "여러분의 개인정보와 서비스 이용 권리를 잘 지켜드릴게요."
    $0.setTypo(.body1m)
    $0.textColor = .grey600
    $0.numberOfLines = 0
}
```

## Setup
- 컴포넌트 별로 한 줄씩 여백을 둔다.
```swift
// ❌
public override func setupHierarchy() {
    addSubview(contentView)
    contentView.addSubview(pageTitleLabel)
    contentView.addSubview(pageDescriptionLabel)
}

public override func setupLayout() {
    contentView.snp.makeConstraints {
        $0.top.bottom.equalToSuperview()
        $0.left.right.equalToSuperview().inset(GlobalViewConstant.pagePadding)
    }
    pageTitleLabel.snp.makeConstraints {
        $0.top.equalToSuperview()
            .offset(FunnelConstant.spacingUnit * 2)
        $0.left.right.equalToSuperview()
            .inset(additionalPagePadding)
    }
    pageDescriptionLabel.snp.makeConstraints {
        $0.top.equalTo(pageTitleLabel.snp.bottom)
            .offset(FunnelConstant.spacingUnit)
        $0.left.right.equalToSuperview()
            .inset(additionalPagePadding)
    }
}

// ✅
public override func setupHierarchy() {
    addSubview(contentView)

    contentView.addSubview(pageTitleLabel)

    contentView.addSubview(pageDescriptionLabel)
}

public override func setupLayout() {
    contentView.snp.makeConstraints {
        $0.top.bottom.equalToSuperview()
        $0.left.right.equalToSuperview().inset(GlobalViewConstant.pagePadding)
    }

    pageTitleLabel.snp.makeConstraints {
        $0.top.equalToSuperview()
            .offset(FunnelConstant.spacingUnit * 2)
        $0.left.right.equalToSuperview()
            .inset(additionalPagePadding)
    }

    pageDescriptionLabel.snp.makeConstraints {
        $0.top.equalTo(pageTitleLabel.snp.bottom)
            .offset(FunnelConstant.spacingUnit)
        $0.left.right.equalToSuperview()
            .inset(additionalPagePadding)
    }
}
```

## Snapkit
- offset, inset은 한 줄 내려서 작성한다.
```swift
// ❌
$0.top.equalTo(allAgreeCheckBox.snp.bottom).offset(FunnelConstant.spacingUnit * 1.5)

// ✅
$0.top.equalTo(allAgreeCheckBox.snp.bottom)
    .offset(FunnelConstant.spacingUnit * 1.5)
```