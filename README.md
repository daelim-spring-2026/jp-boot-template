# JavaProject2 CH10 실전예제 — Spring Boot + Spring Data JPA

CH04~CH07 에서 만든 쇼핑몰 실전예제를 **스프링 부트 + Spring Data JPA** 로 옮긴다.
기존 실전예제 저장소(`jp-학번`)는 그대로 두고, 이 저장소를 새로 만들어 쓴다.

- 저장소 이름 : **`jp-boot-학번`** (예: `jp-boot-202230101`), **Private**
- 마감 : **2026-12-06(일) 23:59** — 마감 시각까지의 마지막 채점 결과로 점수를 매긴다
- **성적 10점** : 자동 채점 100점 만점을 10점으로 환산한다
  (실전예제 성적 = 기존 실전예제 CH04~07 `jp-학번` 10점 + 이 부트 변환 10점)

## 해야 할 것

1. 기존 저장소의 엔티티를 `src/main/java/org/example/ch04/` 로 복사한다
   (Member · Order · OrderItem · Item · Album · Book · Movie · Delivery · Category · BaseEntity · enum)
2. import 를 **`javax.persistence` → `jakarta.persistence`** 로 바꾼다
3. **모든 `@ManyToOne` · `@OneToOne` 을 지연 로딩**으로 바꾼다 : `fetch = FetchType.LAZY`
4. **주문을 저장하면 주문상품 · 배송도 함께 저장**되게 한다 : `Order` 의 `orderItems` · `delivery` 에 `cascade = CascadeType.ALL`
5. Repository 를 만든다 (`org.example.repository` 패키지 권장)
   - `MemberRepository` · `OrderRepository` · `ItemRepository` — 모두 `JpaRepository<엔티티, Long>` 상속
   - `MemberRepository` 에 쿼리 메서드 `List<Member> findByName(String name);`

## 폴더

```
src/main/java/org/example
 ├─ ShopApplication.java      ← 건드리지 않는다 (@SpringBootApplication)
 ├─ ch04/                     ← 엔티티
 └─ repository/               ← Repository (직접 만든다)
```

엔티티 · Repository 는 반드시 `org.example` **아래**에 있어야 스프링 부트가 찾는다.

## 채점 (5문항, 각 20점)

push 할 때마다 자동 채점된다. `Actions` 탭 → 최근 실행 → 요약에서 항목별 결과를 본다.

| 문항 | 확인하는 것 |
|---|---|
| 1 | 부트가 뜨고 엔티티 9개가 모두 등록된다 |
| 2 | 회원 · 주문 · 상품 Repository 가 있다 |
| 3 | 모든 `@ManyToOne` · `@OneToOne` 이 LAZY |
| 4 | 주문만 저장해도 주문상품 · 배송이 함께 저장된다 |
| 5 | `MemberRepository.findByName(String)` 이 이름으로 찾는다 |

- 채점 테스트는 이 저장소에 없다. push 할 때마다 최신 것을 받아 와서 돌린다
- 내가 만든 테스트는 점수에 들어가지 않는다. 자유롭게 써도 된다

## 실행 환경

- JDK **21**, 스프링 부트 4.2.0, 메모리 H2 (`application.yml`) — H2 서버를 따로 켜지 않아도 된다
- 직접 확인할 때는 `src/test/java` 에 `@SpringBootTest` 테스트를 만들어 실행한다
