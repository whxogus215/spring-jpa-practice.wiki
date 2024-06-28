## 초록스터디 JPA 학습 내용 정리

```java
@DataJpaTest
class CustomerRepositoryTest {

    @Autowired
    private CustomerRepository customerRepository;

    @Test
    void saveTest() {
        customerRepository.save(new Customer("test", "test"));
        final Iterable<Customer> customers = customerRepository.findAll();
        assertThat(customers).hasSize(1);
        assertThat(customers.iterator().next().getId()).isEqualTo(1L);
    }
}
```
- `@DataJpaTest`는 JPA 테스트에 필요한 컴포넌트(빈)만 로드하기 때문에 테스트 속도가 빠름.
  - 또한 해당 어노테이션이 붙은 클래스의 테스트 메서드가 종료된 후, 자동으로 롤백처리가 됨. (각 테스트를 독립적으로 실행가능)

### 영속화
```java
@Test
    void persistTest() {
        Customer customer = new Customer("first name", "last name");
        assertThat(entityManager.contains(customer)).isFalse();

        entityManager.persist(customer); // 객체가 영속화됨. 엔티티 매니저에 저장되지만 실제 DB에는 아직 저장되지 않음!
        assertThat(entityManager.contains(customer)).isTrue();

        String sql = "select * from customer";
        final List<Customer> afterCustomers = jdbcTemplate.query(sql,
                (rs, rowNum) -> new Customer(
                        rs.getLong("id"),
                        rs.getString("first_name"),
                        rs.getString("last_name")
                ));
        assertThat(afterCustomers).hasSize(0);
    }
```
- 엔티티 매니저에 의해 영속화되는 것은 DB에 영구저장되는 것과 다르다!
- 해당 테스트 코드를 실행했을 때, INSERT 쿼리문이 나가지 않는 것을 확인할 수 있다.
> 객체가 영속화된다는 것은 엔티티 매니저, 즉 영속성 컨텍스트에 의해 관리되는 객체가 된다는 의미이다.

### 변경사항을 DB에 저장하는 법 - flush
```java
@Test
    void flush() {
        Customer customer = new Customer("first name", "last name");
        entityManager.persist(customer);
        assertThat(entityManager.contains(customer)).isTrue();

        String sql = "select * from customer";
        final List<Customer> customers = jdbcTemplate.query(sql,
                (rs, rowNum) -> new Customer(
                        rs.getLong("id"),
                        rs.getString("first_name"),
                        rs.getString("last_name")
                ));
        assertThat(customers).hasSize(0);

        entityManager.flush();
        assertThat(entityManager.contains(customer)).isTrue(); // 플러시 했음에도 여전히 엔티티 매니저(영속성 컨텍스트)에 남아있음.

        List<Customer> afterCustomers = jdbcTemplate.query(sql,
                (rs, rowNum) -> new Customer(
                        rs.getLong("id"),
                        rs.getString("first_name"),
                        rs.getString("last_name")
                ));
        assertThat(afterCustomers).hasSize(1);
    }
```
- `flush`를 통해 DB에 변경사항을 반영한다.
### flush를 했을 때 동작순서
1. 변경 감지 동작으로 영속성 컨텍스트에 있는 모든 엔티티의 변경사항을 스냅샷과 비교한다.
2. 변경된 엔티티에 대해서는 수정 쿼리를 만들어 쓰기 지연 SQL 저장소에 등록한다.
3. 쓰기 지연 SQL 저장소의 쿼리를 데이터베이스에 전송한다.

### 객체의 준영속화(detached)
```java
@Test
    void detach() {
        Customer customer = new Customer("first name", "last name");
        entityManager.persist(customer);
        assertThat(entityManager.contains(customer)).isTrue();

        entityManager.detach(customer);
        assertThat(entityManager.contains(customer)).isFalse();
    }
```
- `detach()`를 통해 객체를 준영속화 할 수 있다.
- 객체가 준영속 상태가 되면 이는 영속성 컨텍스트에서 분리된 상태가 된다. 따라서 영속성 컨텍스트 내 1차 캐시에 저장된 엔티티 정보 및 스냅샷이 모두 제거된다.
  - 따라서 이후에 준영속 상태의 객체의 변경사항에 대해서는 DB에 반영되지 않는다.
<img width="867" alt="image" src="https://github.com/whxogus215/spring-jpa-practice/assets/70999462/a771292b-6729-49d3-a0aa-c2c0241fba18">
> 출처 : https://product.kyobobook.co.kr/detail/S000000935744?LINK=NVB&NaPm=ct%3Dlxymn7xc%7Cci%3D666316a54c32e3e82416385a05a5e6fbaa09bfa6%7Ctr%3Dboksl1%7Csn%3D5342564%7Chk%3D71df77d3cdd4220a99e3dba2c8171a366ea135dc

### 영속화에서 준영속화로 바뀌었을 때, 쿼리 실행 테스트
```java
@Test
    void detachAgainstPersist() {
        Customer customer = new Customer("first name", "last name");
        entityManager.persist(customer);
        entityManager.flush();

        System.out.println("영속화");

        entityManager.detach(customer); // <-- 준영속 상태로 변경
        customer.updateName("new first name", "new last name");
        entityManager.flush(); // 쿼리 발생X

        System.out.println("준 영속화");

        String sql = "select * from customer";
        List<Customer> customers = jdbcTemplate.query(sql,
                (rs, rowNum) -> new Customer(
                        rs.getLong("id"),
                        rs.getString("first_name"),
                        rs.getString("last_name")
                ));

        assertThat(customers.get(0).getFirstName()).isEqualTo("first name");
    }

    @Test
    void persistAgainstDetach() {
        Customer customer = new Customer("first name", "last name");
        entityManager.persist(customer);
        entityManager.flush();

        customer.updateName("new first name", "new last name");
        entityManager.flush(); // update 쿼리 실행됨(영속상태인 객체의 변경이 일어났으므로)

        String sql = "select * from customer";
        List<Customer> customers = jdbcTemplate.query(sql,
                (rs, rowNum) -> new Customer(
                        rs.getLong("id"),
                        rs.getString("first_name"),
                        rs.getString("last_name")
                ));

        assertThat(customers.get(0).getFirstName()).isEqualTo("new first name");
    }
```
- 영속 상태에서 준영속 상태로 변경되었을 때, 그 이후로 객체의 변화에 대해서는 DB에 반영되지 않는다.
- 영속 상태에서 객체의 변화에 대해서는 DB에 반영된다.

### 준영속화 엔티티를 다시 영속화 하기 - `merge()`
```java
@Test
    void merge() {
        Customer customer = new Customer("first name", "last name");
        entityManager.persist(customer);
        entityManager.flush();

        entityManager.detach(customer); // <-- 준영속 상태로 변경
        customer.updateName("new first name", "new last name");

        System.out.println("before Merge");
        entityManager.merge(customer); // <-- 다시 영속 상태로 변경
        System.out.println("after Merge");
        entityManager.flush();
        System.out.println("after flush");

        String sql = "select * from customer";
        List<Customer> customers = jdbcTemplate.query(sql,
                (rs, rowNum) -> new Customer(
                        rs.getLong("id"),
                        rs.getString("first_name"),
                        rs.getString("last_name")
                ));

        System.out.println("after JDBC Query");

        assertThat(customers.get(0).getFirstName()).isEqualTo("new first name");
    }
```
```
Hibernate: 
    insert 
    into
        customer
        (first_name, last_name, id) 
    values
        (?, ?, ?)
after Merge
Hibernate: 
    select
        customer0_.id as id1_0_0_,
        customer0_.first_name as first_na2_0_0_,
        customer0_.last_name as last_nam3_0_0_ 
    from
        customer customer0_ 
    where
        customer0_.id=?
after Merge Middle
Hibernate: 
    update
        customer 
    set
        first_name=?,
        last_name=? 
    where
        id=?
after Merge2
after JDBC Query
```

- 해당 로그에서 알 수 있듯이, `merge()`가 수행되면, `merge()`의 인자로 넘어온 준영속 엔티티의 식별자 값으로 1차 캐시(영속성 컨텍스트)에서 엔티티를 조회한다. (준영속화 된 엔티티의 값은 영속성 컨텍스트에 존재하지 않기 때문)
- 만약, 없으면 DB에서 조회한다. 따라서 `merge()`가 수행되면 `SELECT`문이 실행되는 것이다. (로그 참고) 찾게 된 엔티티는 1차 캐시에 저장한다.
  - 이후, 다시 찾게된 영속화 된 엔티티에 `merge()`의 인자로 넘어온 준영속 엔티티의 값들을 집어 넣은 후, 반환한다. (`merge()`의 실행절차)
- 따라서 `merge()`가 반환한 인스턴스의 상태와 1차 캐시에 저장된 스냅샷의 변경으로 인해 쓰기 지연 SQL에 변경에 관련된 쿼리문이 저장되고, `flush()`를 하면 변경 쿼리가 나가게 된다.
> `merge()` 후 반환하는 인스턴스는 기존의 준영속화 엔티티의 인스턴스와 다르다.

#### 혼동 주의
- `merge()`로 인해 다시 영속화가 되면 1차 캐시에 영속화 엔티티가 없기 때문에 DB를 조회해야 한다. 따라서 이 때 SELECT 쿼리가 발생한다.
- 이후 불러온 엔티티를 1차 캐시에 저장한다. 이는 준영속화 이후로 변경된 사항은 반영되지 않은 상태이다.
- 1차 캐시 및 스냅샷에는 준영속화 되기 전까지의 상태가 저장되어 있으며, `merge()`가 반환하는 엔티티는 변경된 내용까지 반영이 되어 반환된다. (다만, 이 때 1차 캐시에는 반영하지 않는다!)

### 영속성 컨텍스트에서 삭제시키기 - `remove()`
```java
@Test
    void remove() {
        Customer customer = new Customer("first name", "last name");
        entityManager.persist(customer);
        entityManager.flush();

        String sql = "select * from customer";
        List<Customer> customers = jdbcTemplate.query(sql,
                (rs, rowNum) -> new Customer(
                        rs.getLong("id"),
                        rs.getString("first_name"),
                        rs.getString("last_name")
                ));

        assertThat(customers.size()).isEqualTo(1);

        System.out.println("before Remove");
        entityManager.remove(customer);
        System.out.println("after Remove");

        List<Customer> afterRemoveCustomers = jdbcTemplate.query(sql,
                (rs, rowNum) -> new Customer(
                        rs.getLong("id"),
                        rs.getString("first_name"),
                        rs.getString("last_name")
                ));

        assertThat(afterRemoveCustomers.size()).isEqualTo(1);

        System.out.println("before Flush");
        entityManager.flush();
        System.out.println("after Flush");

        List<Customer> afterRemoveAndFlushCustomers = jdbcTemplate.query(sql,
                (rs, rowNum) -> new Customer(
                        rs.getLong("id"),
                        rs.getString("first_name"),
                        rs.getString("last_name")
                ));

        assertThat(afterRemoveAndFlushCustomers.size()).isEqualTo(0);
    }
```
```
Hibernate: 
    insert 
    into
        customer
        (first_name, last_name, id) 
    values
        (?, ?, ?)
before Remove
after Remove
before Flush
Hibernate: 
    delete 
    from
        customer 
    where
        id=?
after Flush
```
- 영속성 컨텍스트에서 삭제되더라도 바로 DB에 반영되지 않는다.
- `flush()`가 호출 되어야, 변경사항이 DB에 반영된다.

### DB 생성전략에 따라 persist() 호출 시, 바로 INSERT 쿼리문이 나갈 수 있다.
```java
 @Test
    void flush() {
        String sqlForSelectCustomer = "select * from customer where id = 1";

        Customer customer = new Customer("Jack", "Bauer");
        System.out.println("before persist");
        /**
         * PK를 통해 영속성 컨텍스트에서 관리해야 하는데, DB에서 생성한 PK가 필요하므로, persist 시점에 바로 INSERT 쿼리 호출됨.
         */
        entityManager.persist(customer);
        System.out.println("after persist");
        customer.updateFirstName("Danial"); // 영속성 컨텍스트의 스냅샷과 다름 (Dirty Checking)

        System.out.println("before JDBC QUERY");
        Customer savedCustomer = jdbcTemplate.query(sqlForSelectCustomer, rs -> {
            rs.next();
            return new Customer(
                    rs.getLong("id"),
                    rs.getString("first_name"),
                    rs.getString("last_name"));
        });
        assertThat(savedCustomer.getFirstName()).isEqualTo("Jack");

        System.out.println("before flush");
        entityManager.flush();

        Customer updatedCustomer = jdbcTemplate.query(sqlForSelectCustomer, rs -> {
            rs.next();
            return new Customer(
                    rs.getLong("id"),
                    rs.getString("first_name"),
                    rs.getString("last_name"));
        });

        assertThat(updatedCustomer.getFirstName()).isEqualTo("Danial");
    }
```
```
before persist
Hibernate: 
    insert 
    into
        customer
        (first_name,last_name,id) 
    values
        (?,?,default)
after persist
before JDBC QUERY
before flush
Hibernate: 
    update
        customer 
    set
        first_name=?,
        last_name=? 
    where
        id=?
```

- DB에서 자동으로 생성한 PK로 엔티티가 관리되어야 할 경우, `persist()`로 영속화하는 시점에 바로 ISNERT 쿼리가 DB로 나갈 수 있다.
  - 왜냐하면 영속성 컨텍스트로 관리하기 위해 PK 값이 필요한데, 이는 DB에 저장되어 얻은 값이기 때문이다. 따라서 이러한 경우에는 바로 쿼리가 나간다.
- DB에서 자동으로 생성한 PK로 사용하는 경우는 `find`가 호출되는 것과 상관없이 `persist()` 시점에 바로 INSERT 쿼리가 나가는 것이다.
- DB에서 생성된 PK를 얻는 것은 별도로 쿼리문을 호출하지 않고 JDBC 기술 중 `getGeneratedKeys`를 활용한다.
- 김영한 Q&A 답변 : https://www.inflearn.com/questions/528371/jpa-repository%EC%97%90%EC%84%9C-save%EB%A9%94%EC%84%9C%EB%93%9C-%ED%98%B8%EC%B6%9C-%EC%9D%B4%ED%9B%84-%EB%B0%94%EB%A1%9C-user-id%EB%A5%BC-%EA%B0%80%EC%A7%80%EA%B3%A0-%EC%98%AC-%EC%88%98-%EC%9E%88%EB%8A%94-%EC%9D%B4%EC%9C%A0

```java
@Test
    void persistInsertQueryTest() {
        Customer customer = new Customer("Jack", "Bauer");
        Customer customer2 = new Customer("Jack2", "Bauer2");

        System.out.println("before persist : customer");
        entityManager.persist(customer);
        System.out.println("after persist : customer");

        System.out.println("before persist : customer2");
        entityManager.persist(customer2);
        System.out.println("after persist : customer2");
    }

before persist : customer
Hibernate: 
    insert 
    into
        customer
        (first_name,last_name,id) 
    values
        (?,?,default)
after persist : customer
before persist : customer2
Hibernate: 
    insert 
    into
        customer
        (first_name,last_name,id) 
    values
        (?,?,default)
after persist : customer2

persist()를 호출할 때마다, INSERT 쿼리가 나가는 걸 알 수 있음(DB에서 PK를 생성하는 경우)
```