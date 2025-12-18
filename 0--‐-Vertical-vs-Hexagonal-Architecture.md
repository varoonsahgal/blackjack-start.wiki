---

## Part 1: A typical vertically-layered example

### Structure

```
controller/
service/
repository/
entity/
```

---

### Entity (Data layer leaks upward)

```java
@Entity
public class Order {

    @Id
    @GeneratedValue
    private Long id;

    private BigDecimal total;

    private String status;

    // getters/setters
}
```

This is already a smell:

* Business concepts (`Order`, `status`)
* Are tied to JPA annotations
* Domain ≠ persistence anymore

---

### Repository (Data layer)

```java
public interface OrderRepository extends JpaRepository<Order, Long> {
}
```

---

### Service (Business logic mixed with infrastructure)

```java
@Service
public class OrderService {

    @Autowired
    private OrderRepository orderRepository;

    @Transactional
    public Order placeOrder(Order order) {

        if (order.getTotal().compareTo(BigDecimal.ZERO) <= 0) {
            throw new IllegalArgumentException("Invalid total");
        }

        order.setStatus("PLACED");

        return orderRepository.save(order);
    }
}
```

**What’s happening here**

* Business rule: `total > 0`
* Business state transition: `PLACED`
* Persistence: `save`
* Transaction management

All glued together.

---

### Controller (Presentation layer contains rules)

```java
@RestController
@RequestMapping("/orders")
public class OrderController {

    @Autowired
    private OrderService orderService;

    @PostMapping
    public ResponseEntity<Order> create(@RequestBody Order order) {
        return ResponseEntity.ok(orderService.placeOrder(order));
    }
}
```

---

## Why this is **vertically layered**

### Dependency direction

```
Controller → Service → Repository → JPA → Database
```

Your **business rules depend on Spring, JPA, and HTTP**.

This violates:

> “Business rules should be independent of frameworks.”

---

## Part 2: The system grows — here’s where it breaks

### New requirement

> Orders can be placed via:
>
> * REST API
> * Scheduled batch job
> * Kafka event
> * Admin UI
>
> And **placing an order must publish an event**

---

### Problem #1: Service assumes HTTP-style usage

Your `OrderService`:

* Accepts JPA entities
* Returns JPA entities
* Throws generic exceptions
* Is transactional

Batch job?
Kafka consumer?
Different transaction boundary?
Different error handling?

You now either:

* Reuse the service awkwardly
* Or duplicate logic

---

### Problem #2: Business rules are not reusable

Suppose Kafka consumer wants to place orders:

```java
@KafkaListener(...)
public void handle(OrderEvent event) {
    Order order = map(event);
    orderService.placeOrder(order);
}
```

Now Kafka depends on:

* JPA entities
* Spring transactions
* Service semantics meant for HTTP

Your “core logic” is **not core at all**.

---

### Problem #3: Testing is painful

To test a simple rule:

> “Total must be greater than zero”

You need:

* Spring context
* Repository mock
* Possibly transaction config

Instead of:

```java
new Order(...).place();
```

This slows teams down and discourages tests.

---

### Problem #4: Changing persistence hurts everything

New requirement:

> Move from JPA to DynamoDB / external service

Now:

* `Order` entity annotations must change
* Repositories change
* Services may change
* Tests break
* Controllers indirectly break

Why?
Because **domain objects were never isolated**.

---

## The core failure mode of vertical architecture

### The illusion

> “We separated concerns by layers.”

### The reality

You separated **files**, not **responsibilities**.

Business logic:

* Is scattered
* Depends on infrastructure
* Cannot stand alone

---

## The exact moment vertical architecture becomes a liability

Vertical layering becomes a problem when:

* Business rules get non-trivial
* Multiple entry points exist
* Persistence isn’t trivial CRUD
* Test speed matters
* The system must evolve

That’s when teams say:

> “This code is fragile”
> “Everything is coupled”
> “Changes feel risky”

---

## One-sentence summary

**Vertical architecture organizes code by technical role.
Hexagonal architecture organizes code by business importance.**

That’s why vertical feels fine early—and painful later.
