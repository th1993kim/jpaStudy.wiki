## 소개
스프링 데이터 JPA는 스프링 프레임워크에서 JPA를 편리하게 사용할 수 있도록 지원하는 프로젝트이다.  

사용방법  
```java
public interface MemberRepository extends JpaRepository<Member, Long> {
  Member findByUserName(String username);
}
```  

**org.springframework.data.jpa.repository.JpaRepository 인터페이스를 상속받아서 생성**  

이 인터페이스를 상속받으면 일반적인 CRUD 메서드를 제공한다. 
EX) save(), findOne(), findAll()....   
하지만 위에서 작성한 findByUserName은 스프링 데이터 JPA가 메소드 이름을 분석해서 다음과 같은 JPQL을 실행한다.   

```SQL
 SELECT m FROM Member m WHERE username = :username  
```    

***

## 설정  
spring-data-jpa를 라이브러리를 받도록 하고, Configuration에 다음을 추가하도록 한다.  
```java
@Configuration
@EnableJpaRepositories(basePackages = "jpabook.jpashop.repository")
public class WebConfig {}
``` 
*** 

## 공통 인터페이스 기능  
JpaRepository는 Repository -> CrudRepository -> PagingAndSortRepository -> JpaRepository 순으로 상속받아 만들어지는데  
주요 메소드는 다음과 같다.  
* save(S) : 새로운 엔티티는 저장하고 이미 있는 엔티티는 수정한다.  
* delete(T) : 엔티티 하나를 삭제하낟. 내부에서 EntityManager.remove()를 호출한다.  
* findOne(ID) : 엔티티 하나를 조회한다. 내부에서 EntityManager.find()를 호출한다.  
* getOne(ID) : 엔티티를 프록시로 조회한다. 내부에서 EntityManager.getReference()를 호출한다.    
* findAll(..): 모든 엔티티를 조회한다. 정렬이나 페이징 조건을 파라미터로 제공할 수 있다.  
  
***
 
## 쿼리 메소드 기능  
쿼리 메소드 기능은 메소드 이름만으로 쿼리를 생성하는 기능을 말한다.  (메소드 이름으로 적절한 JPQL 생성)  
특징은 다음과 같다.  
* 메소드 이름으로 쿼리 생성   
EX)  
```java
public interface MemberRepository extends Repository<Member, Long> {
  List<Member> findByEmailAndName(String email, String name);
}
```  
해당 메소드를 작성하면 스프링 데이터 JPA는 메소드 이름을 분석해서 다음과 같은 JPQL을 생성하고 실행한다.  
```SQL
 SELECT m FROM Member m WHERE m.email = ?1 ad m.name =  ?2
```  
해당 메소드를 만드는 방법은 Spring Data JPA 공식 문서를 참고하면 확인 할 수 있다.  

* 메소드 이름으로 JPA NamedQuery 호출  

EX)  
```java
@Entity
@NameQuery(
  name="Member.findByUserName",
  query="select m from Member m where m.username :username")
public class Member { 
  ...
}

public interface MemberRepositry extends JpaRepository<Member, Long> {
  List<Member> findByUsername(@Param("username") String username);
}
```  
**여기서@Param은 파라미터 바인딩할때 사용하는 어노테이션이다.**  

* @Query 어노테이션을 사용해서 레포지토리 인터페이스에 쿼리 직접 정의  
EX)  
```java
public interface MemberRepositry extends JpaRepository<Member, Long> {
  @Query("SELECT m FROM Member m WHERE m.username = ?1")
  Member findByUserName(String username);
}
```  
만약 NativeQuery를 사용하고 싶으면  
```java
public interface MemberRepositry extends JpaRepository<Member, Long> {
  @Query("SELECT * FROM MEMBER WHERE USERNAME = ?0", nativeQuery = true)
  Member findByUserName(String username);
}
```  

* 파라미터 바인딩  
위치기반 : 위 예제와 같은방식  
이름기반 : EX)  
```java
@Query("SELECT m FROM Member m WHERE m.username = :name")
Member findByUsername(@Param("name") String username);  
```  

* 벌크성 수정 쿼리  
```java
@Modifying
@Query("UPDATE Product p SET p.price = p.price * 1.1 WHERE p.stockAmount < : stockAmount")
int bulkPriceUp(@Param("stockAmount") String stockAmount);
```  
스프링 데이터 JPA에서 벌크성 수정/삭제 쿼리는 @Modifying 어노테이션을 사용하면 된다.  
벌크성 쿼리를 실행하고나서 영속성 컨텍스트를 초기화하고 싶으면 @Modyfying(clearAutomatically = true)를 사용하면 된다 (기본값 false)  

* 반환타입 
단건일 경우 -> 반환타입 지정
여러건일 경우 -> 컬렉션 인터페이스 사용  
만약 조회 결과가 없을시에는 컬렉션을 빈 컬렉션을 반환하고, 단건은 NULL을 반환한다.  
JPQL이 Query.getSingleResult()를 호출 했을 경우 Exception이 나타나는데, 스프링 데이터 JPA는 예외를 무시하고 NULL을 반환해준다.  

* 페이징, 정렬  
파라미터에 org.springframework.data.domain.Pageable을 사용하면 반환타입으로 List나 org.springframework.data.domain.Page를 사용할 수 있다.  
반환타입으로 Page를 쓰면 데이터 건수를 조회하는 count쿼리를 추가로 호출한다.
EX)  
```java
Page<Member> findByName(String name, Pageable pageable); //count쿼리 사용

List<Member> findByName(String name, Pageable pageable); //count쿼리 미사용
```  

페이징과 정렬 코드 사용 예시  
```java
public interface MemberRepositry extends JpaRepository<Member, Long> {
  Page<Member> findByNameStartingWith(String name, Pageable pageable);
}

Page<Member> result = member.Repository.findByNameStartingWith("김", new PageRequest(0, 10, new Sort(Direction.DESC, "name"));
```  

* 쿼리 힌트  
@QueryHint 어노테이션을 사용한다.  
EX) 
```java
@QueryHints(value = { @QueryHint(name = "org.hibeernate.readOnly", value = "true") }, forCounting = true)
Page<Member> findByName(String name, Pagable pageable);
```  

forCounting 속성은 반환타입으로 Page인터페이스를 적용하면 추가로 호출하는 페이징을 위한 count쿼리에도 쿼리힌트를 적용할지를 정하는 옵션 (기본값 true)

***


## 명세  
?????????????

## 사용자 정의 레포지토리 구현  
다양한 이유로 메소드를 직접 구현해야할 때가 잇는데, 그렇다고 레포지토리를 직접 구현하면 공통인터페이스가 제공하는 기능 까지 모두 구현해야하므로  
우회하는 방법을 사용해야한다.  

먼저 다음과 같은 사용자 정의 인터페이스를 먼저 정의 하여야한다.  
```java
public interface MemberRepositoryCustom {
  public List<Member> findMemberCustom();
}
```  

다음은 사용자 정의 인터페이스를 구현한 클래스를 작성해야한다.  이때 규칙이 있는데,
인터페이스 이름 + Impl로 이름을 지어야한다. 이렇게 해야 스프링 데이터 JPA가 사용자 정의 구현 클래스로 인식한다.  
```java
public class MemberRepositoryImpl implements MemberRepositoryCustom {
  @Override
  public List<Member> findMemberCustom() { //구현 }
}
``` 
마지막으로 레포지토리 인터페이스에서 사용자 정의 인터페이스도 상속받는다.  

```java
public interface MemberRepository extends JpaRepository<Member, Long>, MemberRepositoryCustom { 
}
```
**만약 Impl대신 다른 이름을 사용하고 싶으면 repository-impl-postfix 속성을 변경한다.**
```java
@EnableJpaRepositories(basePackages = "jpabook.jpashop.repository", repositoryImplementationPostfix = "Impl")
``` 
