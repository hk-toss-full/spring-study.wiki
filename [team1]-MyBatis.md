MyBatis 개요
1. MyBatis란?
MyBatis는 SQL을 직접 작성하고 Java 객체와 데이터베이스 간의 매핑을 지원하는 SQL Mapper 프레임워크입니다.
개발자는 복잡한 JDBC 코드를 작성할 필요 없이, XML 또는 어노테이션을 사용해 SQL을 처리할 수 있습니다.
ORM처럼 복잡한 객체 관계를 처리하지 않고도 SQL을 자유롭게 제어할 수 있는 것이 장점입니다.
2. MyBatis의 특징
SQL 제어의 자유로움: 직접 SQL을 작성하고 관리할 수 있기 때문에, ORM이 제공하지 않는 세부적인 최적화나 제어가 가능합니다.
간단한 설정: 설정이 직관적이며, XML과 어노테이션 기반으로 SQL을 정의하고 사용할 수 있습니다.
객체 매핑: SQL 쿼리 결과를 Java 객체로 매핑할 수 있어 데이터를 객체지향적으로 다룰 수 있습니다.
MyBatis의 장점
SQL 직접 관리

SQL을 직접 작성할 수 있어 복잡한 쿼리 처리 및 성능 튜닝이 가능합니다.
ORM에서 자동으로 생성되는 쿼리와 달리, 필요한 SQL을 정확히 정의할 수 있습니다.
유연한 매핑

XML 설정 파일을 통해 SQL 쿼리 결과를 Java 객체로 매핑할 수 있으며, 복잡한 매핑도 쉽게 구현 가능합니다.
다중 테이블 조회나 복잡한 결과셋을 처리하는 데 유리합니다.
간편한 설정

설정이 간단하여 빠르게 시작할 수 있으며, 어노테이션과 XML을 모두 지원하여 유연한 개발 스타일을 제공합니다.
성능 최적화

SQL을 직접 작성함으로써 데이터베이스와 상호작용하는 성능을 극대화할 수 있습니다.
MyBatis의 단점
직접 쿼리 작성의 번거로움

모든 SQL 쿼리를 수동으로 작성해야 하기 때문에, 쿼리 관리와 유지보수가 번거로울 수 있습니다.
대규모 프로젝트에서는 수많은 SQL 파일을 관리하는 부담이 생길 수 있습니다.
객체 관계 복잡성 처리 한계

ORM처럼 객체 간의 복잡한 관계를 자동으로 처리하지 않기 때문에, 다중 관계가 포함된 시스템에서는 추가적인 매핑 작업이 필요할 수 있습니다.
데이터베이스 종속성

SQL을 직접 작성하기 때문에 데이터베이스 종속적일 수 있으며, 데이터베이스 변경 시 수작업으로 쿼리를 수정해야 합니다.
MyBatis 사용 이유
명확한 SQL 제어

복잡한 비즈니스 로직이 포함된 쿼리나 특정 데이터베이스 기능에 최적화된 쿼리가 필요한 경우 MyBatis를 통해 더 직접적이고 효율적으로 SQL을 작성할 수 있습니다.
유연성

MyBatis는 SQL의 유연함과 객체 매핑 기능을 동시에 제공하므로, 데이터베이스와의 상호작용이 많이 필요한 프로젝트에 적합합니다.
빠른 시작과 간편한 유지보수

ORM에 비해 설정과 학습이 간단하여, 빠른 개발 속도와 적은 초기 설정 작업이 필요합니다.
MyBatis 적용 사례
사용자 데이터 조회

사용자 정보 조회와 같이 복잡하지 않은 단순한 쿼리 처리에 MyBatis가 사용되었습니다.
XML을 통해 SQL을 작성하고, Java 객체로 결과를 받아 처리하였습니다.
주문 내역 관리

고객의 주문 내역을 다중 테이블에서 조회하는 작업에 MyBatis를 사용하였습니다. 다수의 테이블을 조인하고 복잡한 조건에 맞춘 결과를 추출하는데 적합했습니다.
SQL을 직접 최적화하여 대량의 데이터를 처리할 때 성능 향상을 꾀할 수 있었습니다.
java
코드 복사
// Mapper Interface 예시
public interface OrderMapper {
    @Select("SELECT * FROM orders WHERE user_id = #{userId}")
    List<Order> selectOrdersByUserId(int userId);
}

// Mapper XML 예시
<mapper namespace="com.example.OrderMapper">
    <select id="selectOrdersByUserId" parameterType="int" resultType="Order">
        SELECT * FROM orders WHERE user_id = #{userId}
    </select>
</mapper>
결론
MyBatis는 SQL의 자유로운 제어와 성능 최적화가 필요한 프로젝트에서 매우 유용한 도구입니다. 직접 SQL을 작성하고 관리할 수 있어, 데이터베이스와의 상호작용을 세밀하게 다룰 수 있는 장점이 있습니다. 하지만, 대규모 시스템에서는 SQL 관리와 유지보수에 대한 부담이 따를 수 있으므로, 프로젝트의 규모와 성격에 맞춰 적절히 사용해야 합니다.



# Mybatis vs. JPA

- SQL Mapper
    - 개발자가 작성한 SQL 실행 결과를 객체에 매핑시켜주는 프레임워크
    - MyBatis
- ORM(Object Relational Mapping)
    - 객체와 DB의 데이터를 자동으로 매핑시켜주는 프레임워크
    - JPA
데이터를 관계형 데이터베이스에 저장(= 영속화, persistence) 
<br />DB를 사용할 때 번거로운 반복작업 없애줌
- MyBatis: SQL 문 → Java와 분리 ⇒ 별도 파일로 관리 → SQL 개발, 유지 보수 용이
- JPA: SQL 문 만들 필요 X ⇒ 자동화, 반복작업 줄여줌
<img width="644" alt="스크린샷 2024-10-17 오전 3 28 55" src="https://github.com/user-attachments/assets/bf2b5ec7-ccf1-410d-b855-4a83df70b68d">

- 복잡한 쿼리와 SQL 제어 필요 → MyBatis
- 간단한 매핑 및 객체 지향적인 접근 필요 → JPA

<hr />

# MyBatis

- 반복적인 JDBC 프로그래밍 단순화 → 불필요한 Boilerplate 코드 제거
- Java 소스코드에서 SQL문 분리 → 별도의 XML 파일로 저장
- 이 둘을 서로 연결시켜주는 기능 제공

## 특징

- Java 코드와 SQL 매핑
    - 내부에 Boilerplate 코드 구현, MyBatis에서 Java 메소드와 SQL 간에 매핑 
    <br />→ 개발자는 Java 메소드 선언과 SQL 문만 만들면 MyBatis가 자동으로 연결
    - SQL 문장이 Java 코드 내에 들어가 있어 수정, 보기 어려움 → 별도로 분리 ⇒ 관리 편함 + 분리된 SQL 문 찾아서 실행
    - ⇒ 반복적인 JDBC 프로그래밍 단순화 → 불필요한 Boilerplate 코드 제거
    <br />, Java 소스코드에서 SQL 문 분리 → 별도의 XML 파일로 저장, 이 둘 서로 연결
- 동적(Dynamic) SQL 생성 기능 ⇒ 유연성
<br />= 검색 조건 같이 사용자가 입력하는 값에 따라 서로 다른 SQL 문장 생성되어 실행
<br />= 실행 시점에 조건에 따라 SQL 쿼리 동적으로 생성하는 것
    - 프로그램 실행 중에 입력되는 파라미터 → 서로 다른 SQL 문 동적으로 생성해 내는 기능 제공
    - 검색 조건 or 결과값 등이 동적으로 변할 때 유용하게 사용
    - 게시판 테이블 검색
        - 사용자가 작성자만 입력하여 검색
        <br />`SELECT * FROM BOARD WHERE AUTHOR = '파라미터'`
        - 제목을 입력하여 검색
        <br />`SELECT * FROM BOARD WHERE TITLE LIKE '%파라미터%'`
        - if, choose, when, otherwise, foreach 등의 문법 지원
        <br />`SELECT * FROM BLOG WHERE state = 'active' AND title like #{title}`
        - title 파라미터 없이 호출
        <br />`SELECT * FROM BLOG WHERE state = 'active'`

## 장점

- SQL 직접 제어
    - SQL 직접 작성, 최적화할 수 있음
    - 복잡한 쿼리 or 특정 데이터베이스에 최적화된 쿼리 작성이 필요한 경우에 적합
    - DB에 적합한 성능 좋은 SQL 문 만들어서 사용 O
    - 통계/분석용 데이터 추출 → 복잡한 쿼리 만들어야 하는 경우에 자유롭게 테이블 간 Join ~> 원하는 데이터 추출 가능
- 학습 용이성
    - SQL을 잘 아는 경우에 JPA에 비해 학습이 용이하고 쉽게 사용이 가능
- 캐시 기능 제공
    - 데이터베이스 연산 속도 ↑

## 단점

- CRUD 단순 작업에 반복 수작업 필요
    - SQL 직접 만들어야 함 → CRUD 같은 기본적인 코드에 대해 단순한 코드 계속 만들어야 함
    <br />⇒ 개발 생산성 ↓, 코드에 대한 유지보수 힘들어짐
- 데이터베이스에 종속적
    - 특정 DB를 기준으로 SQL 문 작성 → DB 변경시 SQL 문 전체 다 확인 후 수정

<hr />

## DB Access 아키텍처
<img width="632" alt="스크린샷 2024-10-17 오전 3 31 46" src="https://github.com/user-attachments/assets/00ee5226-23ae-4ab6-8d6a-592e064d4057">

⇒ `Repository`와 `JDBC API` 사이에 위치

## 주요 컴포넌트
<img width="570" alt="스크린샷 2024-10-17 오전 3 31 33" src="https://github.com/user-attachments/assets/68fb6ae9-6221-4509-9ed0-8ddf98438943">

## DB Access 순서
<img width="601" alt="스크린샷 2024-10-17 오전 3 31 10" src="https://github.com/user-attachments/assets/5ae85189-e093-46b0-bd8b-12a0491e4481">

### 어플리케이션 실행
1. 어플리케이션 → SqlSessionFactoryBuilder에게 SqlSessionFactory 빌드하도록 요청   
2. SqlSessionFactoryBuilder) SqlSessionFactory를 생성하기 위해 MyBatis 설정 파일을 읽음   
3. SqlSessionFactoryBuilder) MyBatis 설정 파일의 정의에 따라SqlSessionFactory 생성

### 클라이언트 요청
1. 클라이언트의 어플리케이션에 대한 요청
2. 어플리케이션) SqlSessionFactoryBuilder 사용 → 빌드된 SqlSessionFactory에서 SqlSession 가져옴
3. SqlSessionFactory) SqlSession 생성, 이를 어플리케이션에 반환
4. 어플리케이션) SqlSession에서 Mapper Interface 구현 개체 가져옴
5. 어플리케이션) Mapper Interface의 메서드 호출
6. Mapper Interface의 구현 개체) SqlSession 메소드 호출, SQL 실행 요청
7. SqlSession) Mapping File에서 실행할 SQL 찾아서 실행

<hr />

# JPA(Java Persistence API)

- Java 객체와 관계형 데이터베이스 간의 매핑을 위한 API
- ORM을 구현하는 자바 표준 스펙
- 개발자가 객체지향 프로그래밍 언어에서 사용하는 객체 모델과 관계형 데이터베이스 테이블 간의 매핑을 자동으로 처리해줌

## 탄생 배경

SQL 문과 Java 코드 연계하는 방식(MyBatis) X 
<br />Java 객체와 DB 엔티티(테이블) 자체를 그대로 매핑해서 처리할 수 있는 접근 방식을 채택한 새로운 기술표준 등장 → ORM 
<br />⇒ 객체지향 관점에서 개발 + 개발을 용이하게 해줘서 DB와 Java 간의 불일치 해소
<br />→ ORM 기술을 실제 구현해서 만들어진 프레임워크: Hibernate
<br />+EcliseLink, DataNucleus,…

<img width="443" alt="스크린샷 2024-10-17 오전 3 33 52" src="https://github.com/user-attachments/assets/ad239806-bf48-44b1-b3e2-1472d2d0d4e5">


## 특징

<img width="442" alt="스크린샷 2024-10-17 오전 3 33 40" src="https://github.com/user-attachments/assets/60134f22-c7c5-4f5b-b0c3-9d8a1debc4d0">

- SQL 문 작성 불필요(↔ MyBatis), ORM 내부적으로 java 메소드에 적합한 SQL 문 자동 생성되어 실행
<br />Java 개발자) 클래스만 만들어서 사용/ ORM 프레임워크) 자동으로 관련된 SQL 만듦
    - `jpa.persist(member)` → `Insert SQL` 문 자동 생성 ⇒ DB에 저장
    - `jpa.find(memberId)` → `Select SQL` 문 자동 생성 ⇒ DB에 조회

## 장점

- Java에서 ORM을 위한 표준화된 인터페이스 제공
    - Hibernate, EclipseLink, Apache OpenJPA 등 구현체 → JPA 표준 따름
        - JPA 표준을 따르기 때문에 좋은 것 X, JPA가 자바 표준 기술이기 때문에 다른 프레임워크들이 표준을 따라 만들어진 것
    - 표준 이용 → 특정 제품에 종속 X, 개발자 간에 협업 용이, 일관된 방식으로 개발 O
- 자동 매핑 → 개발 및 유지보수성 향상
    - 별도의 SQL 작성 X 데이터베이스와 객체 간의 매핑 이뤄짐
- 객체 지향적인 접근 지원
    - 테이블 간의 연관 관계와 객체 간의 연관 관계 쉽게 다룰 수 있음
- DBMS에 독립적
    - DB 종류 관계 X JPA에서 자동으로 적합한 SQL Dialect(방언) 만들어줌 
    <br />→ DB가 변경돼도 SQL 문 다시 작성할 필요 X

## 단점

- 높은 학습곡선
    - JPA 관련 다양한 스펙과 작성법 학습
        - `@Entitity`, `@Table`, `@Column`, `@Id`, `@OneToMany`, `@ManyToOn`
    - JPA 적용으로 생기는 다양한 이슈 등에 대한 해결 방법 학습
        - 즉시 로딩(EAGER LOADING), 지연 로딩(LASY LOADING), 영속성 전이(CascadeType), 복합키 매핑(`@EmbededId`, `@IdClass`) 등
- 복잡한 SQL 생성의 어려움
    - 시스템 개발시 단순한 CRUD가 아닌 통계 or 분석과 같은 화면 기능 개발 필요 → 여러 테이블 Join 해서 데이터 결과 가져와야 함
    - 직접적인 SQL 작성 ~> 복잡한 쿼리 만들어야 하는 경우 ⇒ 원하는 결과 정확히 얻기 힘든 경우 ↑
- 성능에 대한 고려 필요
    - JPA에 의해 자동으로 SQL 만들어짐 → DB의 특성(index, join 등) 이해하고 DB에 맞는 SQL을 직접 튜닝해서 만들면 성능 뛰어날 수 있음 
    <br />But, 자동화된 SQL 문으로 데이터 조회 성능 떨어질 가능성 O
    - 일반적인 간단한 CRUD에는 큰 문제 X 데이터 ↑, 테이블 간 Join ↑ → 어떻게 튜닝하는 가로 인한 성능 차이 O

<hr />

## 사용하는 기업

<img width="1135" alt="스크린샷 2024-10-17 오전 3 41 31" src="https://github.com/user-attachments/assets/eb9196d8-d250-4622-9f07-2d0d1def753a">
