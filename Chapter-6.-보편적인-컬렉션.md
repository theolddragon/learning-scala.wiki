* Collection Framework
    + 배열, 리스트, 맵, 집합, 트리와 깉이 주어진 타입을 가지는 하나 또는 그 이상의 값을 수집하는 데이터 구조를 제공

* Scala의 Collection
    + 고성능의, 객체지향적인, 타입-매개변수화된 Collection Framework
    + map, filter, reduce와 같이 짧고 표현력 있는 표현식으로 Data를 관리하고 처리하는 고차 연산을 가짐
    + 가변적인 Collection Type 계층구조와 불변의 Collection Type 계층구조를 별개로 가지고 있어서 (안정성을 위한) 불변의 데이터와 (필요하다면) 가변적인 데이터 사이의 전환을 쉽게 만들어줌

* Iterable
    + 모든 반복 가능한 Collection의 Root
    + Collection Data를 반복하고 처리하는 보편적인 Method들을 제공


## 리스트, 집합 그리고 맵

### List

* 불변의 단방향 연결 리스트
* 함수로 호출함으로써 생성 가능
* 리스트에 포함될 내용을 쉼표로 구분된 매개변수 형태로 전달

* size Method는 Collection에 포함된 항목들의 개수를 반환
* 타입-매개변수화되어 초기화될 때 사용했던 타입을 기억하고 고수함

* head()와 tail() Method를 사용하여 List의 첫 번째 요소와 나머지 요소에 접근 가능

* 고차 함수
    + foreach() : 함수(정확하게는 프로시저)를 취하고, 그 함수를 리스트의 모든 항목으로 호출함
    + map() : 단일 리스트 요소를 다른 값이나 타입으로 전환하는 함수를 취함
    + reduce() : 두 리스트 요소를 단일 항목으로 결합하는 항수를 취함

* 불변의 재귀적인 데이터 구조
    + 리스트의 각 요소는 자신만의 head와 점진적으로 더 짧아지는 tail을 가짐
    + head로 시작하여 잇따른 tail들이 지나가는 길을 만들면서 List iterator를 만들 수 있음

* 모든 List는 그 종점으로서 Nil의 Instance로 끝남
    + Nil은 List[Nothing]의 Singleton Instance

* 생성(cons, construct의 축약형) 연산자(::)를 사용해서 생성 가능
    + 오른쪽-결합형 표기법

#### 리스트 산술 연산

* 산술(arithmetic) - 추가 / 제거 / 분리 / 결합 / 리스트의 구조를 리스트의 구성 요소(즉, 내용) 자체를 바꾸지 않고 변경
    + :: - `1 :: 2 :: Nil` - 리스트에 개별 요소를 덧붙임, 오른쪽-결합형 연산자
    + ::: - `List(1, 2) ::: List(2, 3)` - 이 리스트 앞에 다른 리스트를 추가함, 오른쪽-결합형 연산자
    + ++ - `List(1, 2) ++ Set(3, 4 ,3)` - 이 리스트에 다른 컬렉션을 덧붙임
    + == - `List(1, 2) == List(1, 2)` - 두 컬렉션의 타입과 내용이 똑같으면 참을 반환함
    + distinct - `List(3, 5, 4 ,3, 4).distinct` - 중복 요소가 없는 리스트 버전을 반환함
    + drop - `List('a', 'b', 'c', 'd') drop 2` - 리스트의 첫 번째 n개의 요소를 뺌
    + filter - `List(23, 8, 14, 21) filter(_ > 18)` - 참/거짓 함수(조건자 함수, predicate function)를 통과한(만족한) 리스트의 요소들을 반환함, 
    + flatten - `List(List(1, 2), List(3, 4)).flatten` - 리스트의 리스트 구조를 그 요소들을 모두 포함하는 단일 리스트로 전환함
    + partition - `List(1, 2, 3, 4, 5) partition(_ < 3)` - 리스트의 요소들을 참/거짓 함수(조건자 함수, predicate function)의 결과에 따라 분류하여 두 개의 리스트를 포함하는 튜플로 만듦
    + reverse - `List(1, 2, 3).reverse` - 리스트 요소들의 순서를 거꾸로 함
    + slice - `List(2, 3, 5, 7) slice(1, 3)` - 리스트 중 첫 번째 인덱스부터 두 번째 인덱스-1까지에 해당하는 부분을 반환함
    + sortBy - `List("apple", "to") sortBy(_.size)` - 주어진 함수부터 반환된 값으로 리스트 순서를 정렬함
    + sorted - `List("apple", "to").sorted` - 핵심 스칼라 타입의 리스트를 자연값 기준으로 정렬함
    + splitAt - `List(2, 3, 5, 7) splitAt 2` - List 요소들을 주어진 인덱스의 앞에 위치하는지 뒤에 위치하는지에 따라 두 리스트의 튜플로 분류함
    + take - `List(2, 3, 5, 7, 11 ,13) take 3` - 리스트에서 첫 번째 n개의 요소들을 추출함
    + zip - `List(1, 2) zip List("a", "b")` - 두 리스트를 각 인덱스에 해당하는 요소들끼리 구성된 튜플의 시스트로 결합함

* corollary operation : 리스트 전체 순회가 필요한 동반 연산, 리스트의 끝에서 동작함
    + +: - 왼쪽-결합형 연산자
    + dropRight
    + takeRight

#### 리스트 매핑

* Map Method
    + 함수를 취하여 그 함수를 리스트의 모든 요소들에게 적용하고, 그 결과를 새로운 리스트에 수집함
    + 한 리스트의 각 항목을 다른 리스트에 매핑하며, 따라서 그 다른 리스트는 첫 번째 리스트와 같은 크기에 다른 데이터 또는 요소 타입을 가짐

* 리스트 매핑 연산
    + 함수를 취하여 그 함수를 리스트의 모든 요소들에 적용하고, 그 결과를 새로운 리스트에 수집함
    + collect - `List(0, 1, 0) collect { case 1 => "ok" }` - 각 요소를 부분 함수를 사용하여 변환하고, 해당 함수를 적용할 수 있는 요소를 유지함
    + flatMap - `List("milk, tea") flatMap(_split(','))` - 주어진 함수를 이용하여 각 요소를 반환하고, 그 결과 리스트를 이 리스트에 flatten함
    + map - `List("milk", "tea") map(_.toUppercase)` - 주어진 함수를 이용하여 각 요소를 변환함

* 리스트 축소하기(reducing)
    + 단일 값으로 축소하는 방법
    + fold로 알려진 일반적인 고차 연산을 지원함
    + 수학적 축소 연산
        = max - `List(41, 59, 26).max` - 리스트의 최대값 구하기
        = min - `List(10.9, 32.5, 4.23, 5.67).min` - 리스트의 최소값 구하기
        = product - `List(5, 6, 7).product` - 리스트의 숫자들을 곱하기
        = sum - `List(11.3, 23.5, 7.2).sum` - 리스트의 숫자들을 합산하기
    + 부울 축소 연산
        = contains - `List(34, 29, 18) contains 29` - 리스트가 이 요소를 포함하고 있는지를 검사함
        = startsWith - `List(0, 4, 3) startsWith List(0)` - 리스트가 주어진 리스트로 시작하는지를 검사함
        = endsWith - `List(0, 4, 3) endsWith List(4, 3)` - 리스트가 주어진 리스트로 끝나는지를 검사함
        = exists - `List(24, 17, 32) exists(_ < 18)` - 리스트에서 최소 하나의 요소에 대해 조건자가 성립하는지를 검사함
        = forall - `List(24, 17, 32) forall(_ < 18)` - 리스트의 모든 요소에 대해 조건자가 성립하는지를 검사함
        = 중위 연산자(infix operator) 표기법으로 작동함
            - 단일 인수를 취할 뿐 아니라, 그 연산자 이름이 동사이기 때문
            - 실제로는 정적으로 타입이 지정된 유효한 함수 호출식이지만, 자연어로 설명하는 글에 가깝게 여겨져서 읽기 쉬움
            - 서로 상당히 유사함. 작업을 위해 올바른 연산을 선택하는 것은 적합성보다는 가독성에 대한 문제임
    + 일반적인 리스트 축소 연산
        - fold - `List(4, 5, 6).fold(0)(_ + _)` - 주어진 시작값과 축소 함수로 리스트를 축소
        - foldLeft - `List(4, 5, 6).foldLeft(0)(_ + _)` - 주어진 시작값과 축소 함수로 리스트를 왼쪽에서 오른쪽으로 축소
        - foldRight - `List(4, 5, 6).foldRight(0)(_ + _)` - 주어진 시작값과 축소 함수로 리스트를 오른쪽에서 왼쪽으로 축소
        - reduce - `List(4, 5, 6).reduce(_ + _)` - 리스트의 첫 번째 요소를 시작으로, 주어진 축소 함수로 리스트를 축소함
        - reduceLeft - `List(4, 5, 6).reduceLeft(_ + _)` - 리스트의 첫 번째 요소를 시작으로, 주어진 축소 함수로 리스트를 왼쪽에서 오른쪽으로 축소함
        - reduceRight  - `List(4, 5, 6).reduceRight(_ + _)` - 리스트의 첫 번째 요소를 시작으로, 주어진 축소 함수로 리스트를 오른쪽에서 왼쪽으로 축소함
        - scan- `List(4, 5, 6).scan(0)(_ + _)` - 시작값과 축소 함수를 취하여 각각의 누계값의 리스트를 반환함
        - scanLeft - `List(4, 5, 6).scanLeft(0)(_ + _)` - 시작값과 축소 함수를 취하고, 왼쪽에서 오른쪽으로 각각의 누계값의 리스트를 반환함
        - scanRight - `List(4, 5, 6).scanRight(0)(_ + _)` - 시작값과 축소 함수를 취하고, 오른쪽에서 왼쪽으로 각각의 누계값의 리스트를 반환함

### Set

* 유일한 요소들로 이루어진 순서가 없는 불변의 Collection, List와 유사하게 동작
* Iterable의 서브 타입으로 Set Instance는 List Instance와 동일한 연산을 지원함

### Map

* 불변의 키-값 저장소, 다른 언어에서는 Hashmap, Dictionary 또는 Associative Array로 알려져 있음 
* 주어진 유일한 키로 저장된 값은 그 키를 이용하여 추출할 수 있음

* 생성할 때 키-값 쌍을 튜플로 기술. 관계 연산자(->)를 사용할 수도 있음
* Iterable의 서브 타입으로 Map Instance는 List Instance와 동일한 연산을 지원함

### 컬렉션 전환

* 컬렉션 전환 연산
    + mkString - `List(24, 99, 104).mkString(", ")` - 주어진 구분자를 사용하여 컬렉션을 String으로 만듦
    + toBuffer - `List('f', 't').toBuffer` - 불변의 컬렉션을 가변적인 컬렉션으로 전환
    + toList - `Map("a" -> 1, "b" -> 2).toList` - 컬렉션을 List로 전환
    + toMap - `Set(1 -> true, 3 -> true).toMap` - 두 요소(길이)로 구성된 튜플의 컬렉션을 Map으로 전환
    + toSet - `List(2, 5, 5, 3, 2).toSet` - 컬렉션을 Set으로 전환
    + toString - `List(2, 5, 5, 3, 2).toString)` - 컬렉션을 String으로 컬렉션 타입을 포함하여 만듦
* 자바와 스칼라 컬렉션 호환성
    + 두 컬렉션 타입은 기본적으로 호환되지 않음
    + `collection.JavaConverters._` 를 import를 해야 전환 가능
        = asJava - `List(12, 29).asJava` - 스칼라 컬렉션을 그에 대응하는 자바 컬렉션으로 전환함
        = asScala - `new java.util.ArrayList(5).asScala` - 이 자바 컬렉션을 그에 대응하는 스칼라 컬렉션으로 전환함

### 컬렉션으로 패턴 매칭하기

* 값