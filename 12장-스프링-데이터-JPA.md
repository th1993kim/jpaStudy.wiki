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

## 공통 인터페이스 기능  
JpaRepository는 Repository -> CrudRepository -> PagingAndSortRepository -> JpaRepository 순으로 상속받아 만들어지는데  
주요 메소드는 다음과 같다.  
* save(S) : 새로운 엔티티는 저장하고 이미 있는 엔티티는 수정한다.  
* delete(T) : 엔티티 하나를 삭제하낟. 내부에서 EntityManager.remove()를 호출한다.  
* findOne(ID) : 엔티티 하나를 조회한다. 내부에서 EntityManager.find()를 호출한다.  
* getOne(ID) : 엔티티를 프록시로 조회한다. 내부에서 EntityManager.getReference()를 호출한다.    
* findAll(..): 모든 엔티티를 조회한다. 정렬이나 페이징 조건을 파라미터로 제공할 수 있다.  
 
## 쿼리 메소드 기능  
쿼리 메소드 기능은 메소드 이름만으로 쿼리를 생성하는 기능을 말한다.  (메소드 이름으로 적절한 JPQL 생성)  
특징은 다음과 같다.  
* 메소드 이름으로 쿼리 생성  
* 메소드 이름으로 JPA NamedQuery 호출  
* @Query 어노테이션을 사용해서 레포지토리 인터페이스에 쿼리 직접 정의  
EX)  
```java
public interface MemberRepository extends Repository<Member, Long> {
  List<Member> findByEmailAndName(String email, String name);
}
```  

