## INDEX

### misc
### 0-9
### A
### B
### C
- create :  Observable.create<T>{emitter : ObservableEmitter<T> -> {}}  emitter의 OnNext나 onError, onComplete 를 직접 호출 하여  데이타를 발생 할 수 있는 생성 함 수 입니다.  
### D
 - Disposable interface :  subscribe 에서 반환 되고, Observable 에 더이상 데이타를 발행 하지 않도록 구독을 해지 하는 함수 입니다. 
 보통 Observable Contract 에 따르면 onComplete 가 호출 되면 자동으로 dispose()를 호출해서 구독 관계를 해지 합니다. dispose()와 isDispose()를 포함 하고 있습니다.   
 
### E
### F
- fromArray : Observable.fromArray(T...)  배열의 원소를 발행 해주는 함수 입니다. T... 형태의 인자를 받기 때문에 여러개의 인자를 전달 할 수 있지만 여러개의 배열을 전달 하면 배열의 개별 인자가 아닌 각각의 배열을 발행 합니다.
- fromCallable : _//TODO_
- fromFuture : _//TODO_   
- fromPublisher : _//TODo_
- fromIterable : Observable.fromIterable(Iterable<? extends T> source) Iterable 인터페이스를 구현한 객체의 내부 원소를 발행 하여 줍니다. 
  - 코틀린의 Array는 fromArray를 쓰지 않고 이 fromIterable을  쓰는데 ar.iterator()를 쓰지 않고. Observable.fromIterable(ar.toList()) 을 씁니다.  
  - 코틀린의 List는 역시 fromIterable 을 쓰는데 역시 Iterator()를 쓰지 않고.  fromIterable(li) 를 사용합니다.
### G
### H
### I
### J
- just : Observable.Just(T!, ... )  주어진 아이템들을 발행 해줍니다. 원형에서 볼 수 있듯이 null 을 파라미터로 줄 수 없습니다. 단 Rxjava 에서 인자는 10개까지만 가능하다. 
### K
### L
### M
- Maybe : 하나의 원소만 발행 가능한 Observable의 특수한 형태 입니다. 하지만 Single 이 하나를 발행 하고 바로 종료 되는 것과 다르게 Maybe는 하나도 발행 되지 않고 종료 하는 것도 가능 합니다. 그래서 OnSuccess, OnComplete, onError 세가지 이벤트를 가집니다.   
### N
### O
- Observable  :  데이타가 발생 하는 클래스. 각종 생성 함수 들을 가지고 있다.
### P
### Q
### R
### S
- Single : 단일 원소만 말행하고 종료되는 Observable 의 특수한 형태 입니다. _단 Observable 의 하위 구현체 거나 한건 아닙니다._  만약 두번째 원소가 발행 된다면. IllegalArgumentException 이 발생 합니다. 
- subscribe :  Observable  을 구독합니다.  Disposable 을 반환합니다.  
  - subscribe()
  - subscribe(Consumer<? super T> onNext)
  - subscribe(Consumer<? super T> onNext,Consumer<? super Throwable>onError)
  - subscribe(Consumer<? super T> onNext,Consumer<? super Throwable>onError, Action onComplete)
  - subscribe(Consumer<? super T> onNext,Consumer<? super Throwable>onError, Action onComplete, Consumer<? super Disposable> onSubscribe)  
### T
### U
### V
### W
### X
### Y
### Z

 
