## 1. JPA 기본
- JPA(Java Persistence API)란?

  JPA는 여러 ORM 전문가가 참여한 EJB 3.0 스펙 작업에서 기존 EJB ORM이던 Entity Bean을 JPA라고 바꾸고 Java SE, Java EE를 위한 
  영속성(Persistence) 관리와 ORM을 위한 표준 기술이다.

  ![JPA 영속성 이미지](https://miro.medium.com/max/618/1*PRSwLwpq6dY3_d93RLEWJg.png)

- ORM(Object Relational Mapping)란?

  ORM(Object Relational Mapping)이란 RDB 테이블을 객체지향적으로 사용하기 위한 기술이다.
  RDB테이블은 객체지향적 특징(상속, 다형성, 레퍼런스, 오브젝트 등)이 없고 자바와 같은 언어로 접근하기
  쉽지 않다. 때문에 ORM을 사용해 오브젝트와 RDB사이에 존재하는 개념과 접근을 객체 지향적으로
  다루기 위한 기술이다.

- JPA를 사용하는 이유는?

  - CRUD의 SQL이 반복된다. - CRUD기능을 사용할 모든 모델과 객체에 대해 반복하고 또 반복해야 한다.
  - SQL에 의존적인 개발을 해야한다. -예를 들어, 객체에 변수 하나를 추가하기라도 하면 그 객체와 매핑된 테이블, 그 테이블을 조인하고 
     있는 모든 테이블에 관한 SQL문을 수정해야 한다.

- JPA 함수
  
  - Save(), findOne(), findAll(), Count(), Delete()  

- JPA 키워드

  조건키워드 - Is, Equals, Between, Like, NotLike, StartingWith, EndingWith, Containing, Not, In, NotIn, True, False, 
              IgnoreCase, LessThan, LessThanEqual, GreaterThan, GreaterThanEqual, After, Before, IsNull, IsNotNull, 
              NotNull

  연결키워드 - AND, OR

  정렬키워드 - OrderBy

## 2. QueryDSL 
 - QueryDsl은 Type-Safe한 쿼리를 위한 스프링에서 제공하는 도메인 특화 언어(Domain Specific Language)입니다.
 - SQL같이 문자로 Type Check가 불가능하고 실행하기 전까지 작동 여부를 확인 하기 어려운 부분을 보완하여 SQL을 Java로 Type-Safe하게 개발 할 수 있게 해주는 프레임워크입니다.
 - Repository 인터페이스에서 메서드명이 너무 길어지거나 메서드명으로 쿼리문을 만들기 까다로운 조건일 때 유용하게 쓰일 수 있습니다.

## 3. JOIN 관련

 - 용어 
   - 단방향 관계 : 두 엔티티가 관계를 맺을 때, 한 쪽의 엔티티만 참조하고 있는 것을 의미합니다.
   - 양방향 관계 : 두 엔티티가 관계를 맺을 때, 양 쪽이 서로 참조하고 있는 것을 의미합니다.

 - 다중성 
   - Many To One   - 다대일( N : 1 )
   - One To Many   - 일대다( 1 : N )
   - One To One    - 일대일( 1 : 1 )
   - Many To Many - 다대다( N : N ) 

## 4. 참고

- https://engkimbs.tistory.com/828
- https://jobc.tistory.com/110?category=685104
- https://victorydntmd.tistory.com/208