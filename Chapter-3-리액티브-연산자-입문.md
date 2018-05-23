map
-------------
- 입력값을 어떤 함수에 넣어서 원하는 값으로 변환하는 함수
- Function(T, R)

flatMap
-------------
- map 과 비슷하지만 입력에 대한 결과로 Observable 이 나온다.
- map 은 1:1 이지만 flatMap 은 1:n 의 결과가 나옴
- Fuction <T, Observable<T> 

filter
-------------
- Observable에서 원하는 데이터만 걸래는 역할
- 대표적인 Predicate<T>

- predicate 함수의 종류
  - first() - 앞에 1개만
  - last() - 뒤에 1개만
  - take(N) - 앞에 n 개만
  - takeLast(N) - 뒤에 n 개만
  - skip(N) - 앞에 n 개를 빼고
  - skipLast(N) - 뒤에 n 개를 빼고
  

reduce
-----------
- 발행한 데이터를 모두 사용하여 어떤 최종 결과 데이터를 합성한다.
- [1,2,3] --> (1(2(3))) 과 같은 결과를 만들어 낼 수 있다.


-- TBD--
--
순수함수 : observable 에 함수를 담아서
interval = interval()
interval.take

interval().take


annotation processor 의 용법
* compile 정도에서 미리 걸러내서 좋다.
* proguard 에서도 사용하기 좋다.


Predicate - filter
Consumer - 값을 소비한다. 리턴이 없다. accept
Function - 값을 받아서 리턴한다. map


함수형 프로그램밍에서는 함수가 일급 객체이다.
그래서 그냥 누구의 함수인지 상관없이 함수를 받아서 호출 할 수 있다