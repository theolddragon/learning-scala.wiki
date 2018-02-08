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
        + LinerSeq - 선형(연결