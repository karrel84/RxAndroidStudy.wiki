AsyncSubject을 어떤 경우에 사용할 수 있을까요? 
-------------  
- 정의는 마지막으로 발행된 값만 받는다
- 왜 Async로 Naming을 했을까?
        
IntStream.of(intArray).boxed().toArray(Integer[]::new);    
원래 이런 코드를 자주 쓰나요? Int[] -> Integer[] 다른 방법은?
-------------
- java 8에서 함수형 프로그래밍을 따라가기 위해 이런 API 를 만들기 시작함.
- 코틀린에서 `IntArray`는 어떻게 사용하는가?
  - `rxkotlin` 사용할 때  
     asObservable 사용

  - `rxjava` 사용할 때
    ~~~java
    val x  = intArrayOf(10,20,30)
    Observable.fromIterable(x.toList()).subscribe({i->println(i)})
    ~~~

  - int[] -> String[]
    ~~~java
    @Test
    public void intToString() throws Exception {
       int[] intArray = {400, 500, 600};
       String[] strArray = Arrays.stream(intArray).mapToObj(String::valueOf).toArray(String[]::new);
       for (String str : strArray) {
           System.out.println("str : " + str);
       }
    }
    ~~~

PublishSubject 는 이벤트 버스로 활용 가능
-------------
[PublishSubject를 이용한 RxEventBus 샘플](https://github.com/karrel84/RxAndroidStudy/tree/master/Chapter02/PublishSubjectSample)  
코틀린, 코틀린 익스텐션 펑션, 안드로이드 익스텐션, 앙코, 안드로이드 라이프사이클을 이용

ReplaySubject 는 내부적으로 흘러들어오는 데이터들을 모두 갖고있을거 같은데     
데이터를 많이 가지고있다가 버퍼가 감당하지 못하면 터져버리는 것 인가요?    
아니면 사용하면서 버퍼를 비워가면서 사용해야하나요? (버퍼를 비워주는게 기능이 있는것인지?)   
-------------  

Rx의 Stream와 자바 1.8의 Stream과 차이점은 무엇일까요?    
-------------

자바9의 Publisher가 Observable.create처럼    
onNext, onComplete를 사용하는 비슷한 개념같은데 차이점이 무엇인가요? 
-------------   

Single 클래스의 5가지 예시 전부 다 알아야 하는 것인가?    
-------------

아래의 코드는 서로 다른가?
-------------

~~~java        
String[] dt = {"1", "2", "3", "4"};
    
// 1
Observable<Long> interval = Observable.interval(1000L, TimeUnit.MILLISECONDS);
interval.take(dt.length);
    
// 2
Observable<Long> interval = Observable.interval(1000L, TimeUnit.MILLISECONDS)
							.take(dt.length);
    
// print
interval.map(i -> i.intValue())
                .map(i -> dt[i])
                .subscribe(i -> System.out.println(i));
~~~


