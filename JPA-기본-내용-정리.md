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


