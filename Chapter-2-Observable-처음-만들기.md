AsyncSubject을 어떤 경우에 사용할 수 있을까요?        
         
IntStream.of(intArray).boxed().toArray(Integer[]::new);    
원래 이런 코드를 자주 쓰나요? Int[] -> Integer[] 다른 방법은?

PublishSubject 는 이벤트 버스로 활용 가능합니다.   

ReplaySubject 는 내부적으로 흘러들어오는 데이터들을 모두 갖고있을거 같은데     
데이터를 많이 가지고있다가 버퍼가 감당하지 못하면 터져버리는 것 인가요?    
아니면 사용하면서 버퍼를 비워가면서 사용해야하나요? (버퍼를 비워주는게 기능이 있는것인지?)     

Rx의 Stream와 자바 1.8의 Stream과 차이점은 무엇일까요?    

자바9의 Publisher가 Observable.create처럼    
onNext, onComplete를 사용하는 비슷한 개념같은데 차이점이 무엇인가요?    

Single 클래스의 5가지 예시 전부 다 알아야 하는 것인가?    



