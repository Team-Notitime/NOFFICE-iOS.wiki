## DTO 관련
- Usecase와 서버 스키마 간의 의존성 제거를 위해서
Param, Result 추후에 struct로 정의 필요
현재는 Openapi generated로 생성된 dto에 의존
```swift
public typealias GetMemberParam = Operations.getMember.Input
public typealias GetMemberResult = Components.Schemas.MemberResponse

public typealias LoginParam = Operations.login.Input
public typealias LoginResult = Components.Schemas.SocialAuthResponse

public typealias ReissueParam = Operations.reissue.Input
public typealias ReissueResult = Components.Schemas.TokenResponse

public protocol MemberRepositoryInterface { 
    func getMember(_ param: GetMemberParam) -> Observable<GetMemberResult>
    
    func login(_ param: LoginParam) -> Observable<LoginResult>
    
    func reissue(_ param: ReissueParam) -> Observable<ReissueResult>
}
```