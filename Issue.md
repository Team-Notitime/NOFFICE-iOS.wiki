## 중첩 클로저 캡처 문제
### ❌ 잘못된 사용
```swift
reactor.state.map { $0.todos }
    .distinctUntilChanged()
    .withUnretained(self)
    .map { owner, todos in
        EditTodoConverter
            .convertToTodo(todos: todos) { todo in
                owner.reactor.action.onNext(.deleteTodo(todo)) // ❌
            }
    }
    .bind(to: baseView.collectionView.sectionBinder)
    .disposed(by: disposeBag)
```
- closure 캡쳐는 상위 스코프 내에서 일어난다.
- `convertToTodo` 후행 클로저의 상위 스코프는 `map { }` 이다.
- `map { }`에서 `.withUnretained(self)`구문을 통해 `self`를 약한 참조로 변경하였지만 `convertToTodo`의 클로저가 `self(owner)`에 대해 캡쳐하면서 암시적으로 강한 참조로 변경된다.

### ✅ 올바른 사용
```swift
reactor.state.map { $0.todos }
    .distinctUntilChanged()
    .withUnretained(self)
    .map { owner, todos in
        EditTodoConverter
            .convertToTodo(todos: todos) { [weak owner] todo in
                owner?.reactor.action.onNext(.deleteTodo(todo))
            }
    }
    .bind(to: baseView.collectionView.sectionBinder)
    .disposed(by: disposeBag)
```
- 중첩된 클로저 내부에서도 상위 스코프에서 캡쳐할 내용을 `weak`으로 명시해준다.


### ➕ 추가내용
```swift
reactor.state.map { $0.timeOptions }
    .withUnretained(self)
    .map { owner, options in
        EditNotificationConverter.convertToTimeOption(
            options: options,
            selectedOptions: owner.reactor.currentState
                .selectedTimeOptions,
            onSelect: { [weak owner] option in
                guard let owner = owner else { return false } // ✅
                
                let isOptionAlreadySelected = owner.reactor.currentState
                    .selectedTimeOptions
                    .contains(option)
                
                // ...
                
                return !isOptionAlreadySelected
            }
        )
    }
    .bind(to: baseView.timeOptionCollectionView.sectionBinder)
    .disposed(by: disposeBag)
```
- 중첩된 클로저 내에서 `weak`을 사용한 후 `guard let` 구문을 사용하는 것은 가능하다.

```swift
baseView.addTodoButton.onTap
    .withUnretained(self)
    .subscribe(onNext: { owner, _ in
        UIView.animate(withDuration: 0.25) {
            owner.baseView.newTodoTextField.layer.opacity = 1.0
        }
        
        owner.baseView.newTodoTextField.textField.becomeFirstResponder()
    })
    .disposed(by: disposeBag)
```
- ❓ 의문점. `UIView.animation` 클로저의 경우, 상위 스코프의 owner를 재사용해도 캡처 문제가 발생하지 않았다. 왜 일까?
- 단, self를 그대로 캡처하면 문제가 발생했다.