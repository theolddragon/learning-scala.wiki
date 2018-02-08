* 보편적인(common) 컬렉션
    + 루트 타입인 Interable, 그 서브타입으로 불변의 타입인 순서가 있는 컬렉션 List, 순서가 없는 컬렉션 Set과 Map가 있음
    + 현대 프로그래밍 언어 어디에나 존재하기 때문

## 가변적인 컬렉션

* 새로운 컬렉션으로 변형될 수 있음

* 가변의 컬렉션 타입
    + collection.immutable.List -> collection.mutable.Buffer
    + collection.immutable.Set -> collection.mutable.Set
    + collection.immutable.Map -> collection.mutable.Map

* 불변의 컬렉션인 List, Map, Set은 모두 toBuffer 메소드를 이용하여 가변적인 타입인 collection.mutable.Buffer 타입으로 전환 가능

* 컬렉션 빌더
    + Buffer를 단순화한 형태
    + 할당된 컬렉션 타입을 생성하고, 추가(append) 연산만 지원하도록 제한되어 있음
    + 특정 컬렉션 타입의 빌더 생성 시
        - 해당 타입의 newBuilder 메소드를 호출, 해당 타입의 컬렉션 구성 요소를 포함
        - 빌더의 result 메소드를 호출하면 이를 최종적으로 해당 컬렉션 타입으로 전환해줌
    + 불변의 컬렉션으로 전환하기 위해 단지 가변적인 컬렉션을 반복적으로 생성 시에 사용하는 것이 좋음


### 배열(Array)

* Array는 고정된 크기를 가지며, 내용을 변경할 수 있으며, 인덱스를 가지고 있는 컬렉션
    + 'scala.collections' 패키지에 들어 있지 않음
    + Iterable 타입으로부터 확장된 타입이 아님
    + 공식적으로 컬렉션은 아님

* 자바의 배열 타입을 묵시적 클래스(implicit class)라 부르는 고급 특징으로 감산 래퍼(wrapper)
    + 묵시적 클래스(implicit class)는 배열을 시퀸스처럼 사용할 수 있도록 해줌

* 스칼라는 JVM 라이브러리 및 자바 코드와의 호환성을 위해, 그리고 색인된 컬렉션에 대한 보조 기억으로 Array 타입을 제공함



## Seq와 시퀀스

* Seq는 모든 시퀀스의 루트 타입
    + List 같은 연결 리스트와 Vector 같은 색인(직접 접근 가능한) 리스트를 포함함

* 시퀀스 타입
    + Seq - 모든 시퀀스의 루트, List()의 간단한 방법
        + IndexedSeq - 색인 시퀀스의 루트, Vector()의 손쉬운 방법
            + Vector - 색인된 접근을 위해 Array 인스턴스에 의해 지원받는 리스트
            + Range - 정수의 범위, 데이터를 즉시 생성함
        + LinerSeq - 선형(연결 리스트) 시퀀스의 루트
            + List - 구성 요소들의 단방향 연결 리스트
            + Queue - 선입선출(FIFO, First-In-First-Out) 리스트
            + Stack - 후입선출(LIFO, Last-In-First-Out) 리스트
            + Stream - 지연(lazy) 리스트, 항목들은 그 항목에 접근할 때 추가됨
            + String - 문자(character)의 컬렉션         


### 스트림(Stream)

* 하나 또는 그 이상의 시작 요소들과 재귀 함수로 생성되는 지연(lazy) 컬렉션
    + 스트림의 구성 요소들은 최초로 접근될 대 컬렉션에 추가됨
    + 스트림이 생성한 구성 요소들은 나중에 추출될 때를 대비하여 캐시에 저장되어 각 요소가 한 번만 생성됨을 보장함

* 스트림은 무한히 커질 수 있음
    + 이론적으로 구성 요소들이 접근 시에만 현실화되는 무한 컬렉션

* List.Nil에 대응하는 항목인 Stream.Empty로 종료될 수 있음

* List와 마찬가지로 헤드(현재 요소)와 테일(컬렉션의 나머지)로 구성된 재귀적인 데이터 구조

* Stream.cons를 사용하여 헤드와 테일로 새로운 스트림을 구성할 수 있음
    + `#::` : 스트림을 위한 생성(cons, construct의 축약형) 연산자, 오른쪽-결합형 표기법



## 모나딕 컬렉션(monadic collection)

* 모나딕(monadic) - 하나의 단위를 의미, 범주론 관점에서느느 연산의 체인에서 단일 링크를 뜻함

* Iterable 연산 같은 변형 연산을 지원하지만, 하나 이상의 요소는 포함할 수 없음


### Option 컬렉션

* 크기가 1이 넘지 않는 컬렉션

* Option 타입
    + 단일 값의 존재 또는 부재를 나타냄
    + 잠재적으로 누락된 값(예: 이 값을 초기화되지 않았거나 계산될 수 없는 경우)은 Option 컬렉션으로 감싸고 그 잠재적인 부재를 분명하게 공시함
        - Option을 널(null) 값의 안전한 대체재로 봄 - 사용자에게 그 값이 누락될 수 있음을 알리고 NullPointerException을 일으킬 가능성을 줄여줌
        - 연산 체인을 만드는 더 안전한 방법으로 봄 - 연산 체인 내내 오직 유효한 값만 지속되기 때문
    + Option 타입 그 자체는 구현되어 있지 않지만, 하나의 요소로 구성된 타입-매개변수화된 컬렉션인 Some과 빈 컬렉션인 None, 이 두 서브타입에 기반하여 구현할 수 있음
        - None 타입은 타입 매개변수가 없는데, 그 안에 어떤 것도 포함되어 있지 않기 때문임