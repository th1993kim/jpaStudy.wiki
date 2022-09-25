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
예시로 데이터를 검색하기 위한 제약 조건 하나하나를 술어라 할 수 있는데, 이것을 AND , OR 연산자로 조합시켜 만드는 것이 명세이다.  
스프링 데이터 JPA는 술어를 Specification클래스로 정의 했다.  
Specification은 컴포지트 패턴으로 구성되어있어,  여러 Specification을 조합할 수 있다. 
명세기능을 사용하려면 레포지토리에서 JpaSpecificationExecutor 인터페이스를 상속받으면 된다.  
```java
public interface OrderRepository extends JpaRepository<Order, Long>, JpaSpecificationExecutor<Order> {
}
```  

명세 정의하기  
```java
public class OrderSpec {
  
  public static Specification<Order> memberName(final String memberName) {
     return new Specification<Order>() {
        public Predicate toPredicate(Root<Order> root, CriteriaQuery<?> query, CriteriaBuilder builder) {
          if (StringUtils.isEmpty(memberName)) return null;
          
          Join<Order, Member> m = root.join("member", JoinType.INNER);
          return builder.equal(m.get("name"), memberName);
        }
     }
  }

  public static Specification<Order> isOrderStatus() {
     return new Specification<Order>() {
        public Predicate toPredicate(Root<Order> root, CriteriaQuery<?> query, CriteriaBuilder builder) {
          return builder.equal(root.get("status"), OrderStatus.ORDER);
        }
     }
  }
}
```  

사용법은 다음과 같다.  
사용시 import static을 사용하면 다음과 같이 읽기 쉬운코드로 사용할 수 있다.
```java
import static **.Specifications.*;
import static **.OrderSpec.*;

public List<Order> findOrders(String name) {
  List<Order> orderList = orderRepository.findAll(
    where(memberName(name)).and(isOrderStatus))
  );
  return orderList;
}
```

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

## Web 확장  
식별자로 도메인 클래스를 바인딩해주는 도메인 클래스 컨버터 기능, 페이징 정렬기능 알아보기  

* 설정  
Config파일에  
```java
@Configuration
@EnableWebMvc
@EnableSpringDataWebSupoort
public class WebAppConfig {
 ...
}
```  

설정을 완료하면 도메인 클래스 컨버터와 페이징과 정렬을 위한 HandlerMethodArgumentResolver가 스프링 빈으로 등록된다.  

* 도메인 클래스 컨버터 기능    
HTTP 파라미터로 넘어온 엔티티 아이디로 엔티티 객체를 찾아서 바인딩해준다.  
EX) 요청 URL: /member/memberUpdateForm?id=1  
```java
@Controller
public class MemberController {
  @RequestMapping("/member/memberUpdateForm")
  public String memberUpdateForm(@RequestParam("id") Member member, Model model) {
     model.addAttribute("member", member);
     return "member/memberSaveForm";
  }
}
```  

@RequestParam("id")를 통해서 id값을 받지만, 도메인 클래스 컨버터가 중간에 동작해서 아이디를 회원 엔티티 객체로 변환해서 넘겨준다.  
**도메인 클래스 컨버터를 통해 넘어온 회원 엔티티를 컨트롤러에서 직접 수정해도 실제 데이터베이스에는 반영되지 않는다.**  
(영속성 컨텍스트와 트랜잭션 관계 때문에)  

* 페이징과 정렬 기능  
- 페이징 기능: PageableHandlerMethodArgumentResolver  
- 정렬 기능: SortHandlerMethodArgumentResolver  
EX)
```java  
@RequestMapping(value = "/members", method = RequestMethod.GET)  
public String list(Pageable pageable, Model model) {
  Page<Member> page = memberService.findMembers(pageable);  
  model.addAttribute("members" page.getContent());
  return "member/memberList";
}
```  
파라미터로 Pageable을 받는데, Pageable은 인터페이스며, 실제는 org.springframework.data.domain.PageRequest 객체가 생성된다.  

요청 파라미터는 다음과 같다.  
- page : 현재 페이지, 0부터 시작  
- size : 한 페이지에 노출할 데이터 건수  
- sort : 정렬 조건을 정의한다.  
예시 : /members/page=0&size=20&sort=name,desc&sort=address.city  
만약 1부터 시작하고 싶으면 PageHandlerMethodArgumentResolver를 빈으로 직접 등록하고 setOneIndexedParameters를 true로 설정한다.   

사용해야할 페이징 정보가 둘 이상이면 접두사를 사용해서 구분할 수 있다.  
```java
public String list(
  @Qualifier("member") Pageable memberPageable,
  @Qualifier("order") Pageable orderPageable, ...
```
예시 : /members?member_page=0&order_page=1  

기본값을 변경하려면 @PageableDefault 어노테이션을 붙여서 설정을 해준다.  (Pageable 파라미터 앞에 )  

## 스프링 데이터 JPA 제공 구현체  
스프링이 제공하는 공통 인터페이스는 SimpleJpaRepository 클래스가 구현한다.  
해당 클래스를 조금 분석해보자면..    
@Repository : JPA 예외를 스프링이 추상화한 예외로 반환한다.  
@Transactional 트랜잭션 적용 : JPA의 모든 변경은 트랜잭션 안에서 이루어져야 하기 때문에 데이터를 CUD하는 메서드에 Transactional 처리가 되어있다.  
@Transactional(readOnly=true) : 데이터를 조회 할 때 플러시를 생략해서 약간의 성능 향상을 이룰 수 있다.  
save()메소드 : 저장할 엔티티가 새로운 엔티티면 저장(persist), 이미 있으면 병합(merge)한다.  판단 기준은 식별자가 객체일때는 null, 기본타입일 때 숫자가 0값이면  
새로운 엔티티로 판단하고, 필요하면 엔티티에 Persistable 인터페이스를 구현해서 판단 로직을 변경할 수 있다.  
```java
public interface Persistable<Id extends Serializable> extends Serializable {
  ID getId();
  boolean isNew();
}
```  

## 스프링 데이터 JPA + QueryDSL 통합  
스프링 데이터 JPA는 2가지 방법으로 QueryDSL을 지원한다.  
* QueryDslPredicateExecutor 사용  
```java
public interface ItemRepository extends JpaRepository<Item, Long>, QueryDslPredicateExecutor<Item> {
}  

QItem item = QItem.item;
itemRepository.findAll(
  item.name.contains("장난감").and(item.price.between(10000, 20000))
);
```    
또한 해당 인터페이스는 QueryDsl을 검색조건으로 사용하면서 스프링 데이터JPA가 제공하는 페이징과 정렬기능도 함께 사용할 수 있다.  
(클래스 메서드내에 Page<T> finAll() 메서드 사용)   

* QueryDslRepositorySupport 사용  
QueryDSL의 모든 기능을 사용하려면 JPAQuery 객체를 직접 생성해서 사용하면 된다.  \
이떄, 스프링 데이터 JPA가 제공하는 QueryDslRepositorySupport를 상속받아 사용한다.    
```java
public interface CustomOrderRepository{
  public List<Order> search(OrderSerach orderSearch);
} 

public class OrderRepositoryImpl extends QueryDslRepositorySupport implements CustomOrderRepository {
  public OrderRepositoryImpl() {
    super(Order.class);
  }
  
  @Override
  public List<Order> search(OrderSerach orderSearch) {
    QOrder order = QOrder.order;
    QMember member = QMember.member;
    
    JPQLQuery query = from(order);
    
    if (StringUtils.hasText(orderSearch.getMemberName())) { 
       query.leftJoin(order.member, member)
            .where(member.name.contains(orderSearch.getMemberName()));
    }

    if (orderSerach.getOrderStatus() != null) {
       query.where(order.status.eq(orderSearch.getOrderStatus()));
    }

    return queryList(order);
  }
}
```  
