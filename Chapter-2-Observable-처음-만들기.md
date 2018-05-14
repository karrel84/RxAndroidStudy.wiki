AsyncSubject을 어떤 경우에 사용할 수 있을까요? 
-------------  
- 정의는 마지막으로 발행된 값만 받는다
- 왜 Async로 Naming을 했을까?
        
IntStream.of(intArray).boxed().toArray(Integer[]::new);    
원래 이런 코드를 자주 쓰나요? Int[] -> Integer[] 다른 방법은?
-------------
- java 8에서 함수형 프로그래밍을 따라가기 위해 이런 API를 만들기 시작함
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

ReplaySubject 는 내부적으로 흘러들어오는 데이터를 버퍼가 감당하지 못하면 터져버리는 것인가요?
아니면 사용하면서 버퍼를 비워가면서 사용해야 하나요? (버퍼를 비워주는 기능이 있는 것인지?)   
-------------  
- 상황에 맞게 스트림을 비워주던가 구독을 해제시키는 예외처리가 필요하다. 상황에 맞게 사용하자
  - 데이터를 계속 흘러와서 점점 커질 거라 예상되는 케이스는 피해야 될 것 같다
  - 만약 입력을 고정값으로 정하면(10개 정도) 기준을 정하기가 모호함. 모호하면 불안정하여 사용 빈도가 낮을 것 같음
  - 예를들어 Slack에서 접속하면 대화방의 4~10개정도의 대화가 보이는데 이런 케이스에서 사용 가능할 듯 하다

Rx의 Stream과 Java 1.8의 Stream과 차이점은 무엇일까요?    
-------------
- Rx의 Stream과 Java 1.8의 Stream은 서로 개념은 비슷한데 Rx는 각각의 언어의 맞게 구현체를 만들어준 것으로 보임
- [stackoverflow / Difference between Java 8 streams and RxJava observables](https://stackoverflow.com/questions/30216979/difference-between-java-8-streams-and-rxjava-observables)
- 정확하게 차이를 정의하기 어려워 추후 과제로..

자바9의 Publisher가 Observable.create처럼    
onNext, onComplete를 사용하는 비슷한 개념 같은데 차이점이 무엇인가요? 
-------------   
- Rx로 변환할 때 브릿지 역할을 한다
- `retro lambda`와 `java 8 lambda`가 lambda 함수라는 컨셉에 대한 각기 다른 구현체인 것 처럼   
  `java 9 Publisher`와 `rxjava Observable`는 결국 공통 부분을 가진 다른 구현체이다

Single 클래스의 5가지 예시 전부 다 알아야 하는가?    
-------------
- 외운 다보다는 사용법을 익히자
- 잘못 넣으면 터지기 때문에 잘 사용해야한다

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

[공식문서 take 참고](http://reactivex.io/RxJava/2.x/javadoc/io/reactivex/Flowable.html#take-long-)
> Returns a new Publisher by applying a function that you supply to each item emitted by the source Publisher that > returns a Publisher, and then emitting the items emitted by the most recently emitted of these Publishers and > delays any error until all Publishers terminate.
    
다른 Operator와 마찬가지로 take도 해당 스트림에 적용되는 것이 아니고
해당 스트림에 추가로 Operator가 적용된 Publisher를 반환하는 형태이다. 
~~~java
interval.take(dt.length);
~~~
위 처럼 사용한다면 take가 적용된 Publisher는 **반환**되고 사라지고 take가 적용되지 않은 상태이다
~~~java
interval = interval.take(dt.length);
~~~
와 같이 사용해야 한다

왜냐하면 함수형 프로그래밍 이기때문이다  
우리가 일반적으로 자바 기반으로 생각할 때는 해당 객체에 값을 변경한 후 그 객체를 전달받는 것이라고 생각하지만  
Rx는 함수형 프로그래밍 이기때문에 .take()를 할 때 해당 **함수가 리턴**되는 것이다  
o = interval 이면 interval 함수가 리턴되고  
o = interval.take() 를 하면 interval 함수를 통해 take() 함수가 덧붙은 함수가 리턴되는 것이다  
      
레고의 블록을 예로 들어보자  
각 블록을 함수의 1가지 기능이라고 생각했을 때  
빨강 블록을 받고, 빨강 블럭 밑에 파랑 블록을 붙여보자  
빨강 블럭 + 파랑 블럭인 블록을 사용해야 되는데 빨강 블록만 사용하면 당연히 빨강 블록만 받게 된다
즉,  
o = interval 은 빨강 블록
o = interval.take 는 빨강 블록 + 파랑 블록
