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