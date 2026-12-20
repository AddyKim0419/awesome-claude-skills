---
name: jpa-n1-detector
description: Detect JPA N+1 query problems in Kotlin/Spring Boot code and propose the smallest correct fix. Use when reviewing JPA entities, repositories, or service code that loads collections, when a list endpoint is slow, or before merging any change that adds a @OneToMany / @ManyToMany association or a loop over lazy-loaded relations.
---

# JPA N+1 Detector

## Purpose

Find N+1 query problems before they reach production, and name the smallest fix that keeps the domain model correct. This skill does not rewrite your domain model. It finds the one query pattern that is wrong and proposes the minimal change.

N+1 means: 1 query to load N parent rows, then N additional queries to load a lazy association for each parent. On a list page with 50 rows, that is 51 queries instead of 1–2.

## When to use

- Reviewing a new `@OneToMany`, `@ManyToMany`, or lazy `@ManyToOne` association.
- Reviewing a service method that loops over entities and touches a lazy collection or association.
- A list / search endpoint is slow and the query log shows repeated identical SELECTs with different IDs.
- Adding a new field to a DTO that is mapped from a lazy association.
- Before merging any PR that changes fetch behaviour, `EntityGraph`, or `JOIN FETCH`.

## When NOT to use

- Single-entity loads by ID (`findById`) where one lazy load is expected and cheap.
- Batch jobs where a deliberate per-row load is acceptable and measured. Say so explicitly instead of "fixing" it.
- Native queries or QueryDSL that already control fetching explicitly — check the SQL, not the entity annotations.

## Checks (in order)

### 1. Find the loop over lazy data

Search for these patterns:

```kotlin
// BAD: N+1 — one extra query per order
val orders = orderRepository.findAll()
orders.map { it.items.size }          // touches lazy items in a loop
orders.map { it.customer.name }       // touches lazy customer in a loop
```

```kotlin
// BAD: DTO mapping that triggers lazy loading
orders.map { OrderDto(it.id, it.items.map { item -> item.name }) }
```

Flag any code that calls a lazy association inside `map`, `forEach`, `filter`, or a DTO constructor, after the transaction / session may have closed. If it throws `LazyInitializationException`, that is the same root cause, not a different bug.

### 2. Check the association defaults

| Association | JPA default | Safe default in this starter |
|---|---|---|
| `@OneToMany` / `@ManyToMany` | LAZY | Keep LAZY. Never switch to EAGER to "fix" N+1. |
| `@ManyToOne` / `@OneToOne` | EAGER | Set `fetch = FetchType.LAZY` unless the association is always needed in the same query. |

`EAGER` does not fix N+1. It moves the extra queries earlier and makes every load pay for them.

### 3. Check the repository query

Look for a query that loads the parent without the association it needs:

```kotlin
// BAD: loads orders only; items are loaded one by one later
interface OrderRepository : JpaRepository<Order, Long>
```

Prefer, in this order:

**a) Fetch join for one collection (the common case):**

```kotlin
@Query("SELECT DISTINCT o FROM Order o LEFT JOIN FETCH o.items WHERE o.id IN :ids")
fun findAllWithItems(@Param("ids") ids: List<Long>): List<Order>
```

Rules: `DISTINCT` when fetching a collection; one collection per query — never `JOIN FETCH` two collections in one query (Cartesian product). Paginate the parent IDs first, then fetch-join by ID.

**b) `@EntityGraph` when the same fetch plan is reused:**

```kotlin
@EntityGraph(attributePaths = ["items", "customer"])
@Query("SELECT o FROM Order o WHERE o.id IN :ids")
fun findAllWithGraph(@Param("ids") ids: List<Long>): List<Order>
```

**c) Batch fetching when a join is awkward:**

```properties
# application.yml — safe default, not a fix for a bad query
spring.jpa.properties.hibernate.default_batch_fetch_size=100
```

```kotlin
@BatchSize(size = 100)
@OneToMany(mappedBy = "order")
val items: List<OrderItem> = listOf()
```

Batch fetching turns N queries into N/100 queries. Use it as a safety net, not as the primary fix.

**d) Projection / DTO query when only a few columns are needed:**

```kotlin
@Query("""
  SELECT new com.example.order.OrderSummary(o.id, o.status, COUNT(i.id))
  FROM Order o LEFT JOIN o.items i GROUP BY o.id, o.status
""")
fun findSummaries(): List<OrderSummary>
```

If the endpoint only needs a count or a few fields, do not load full entities at all.

### 4. Verify with a test, not by reading

Write or require a failing-then-passing test with Testcontainers + a query counter (e.g. datasource-proxy or Hibernate `Statistics`). The test must assert:

1. Loading a page of N parents issues at most 2 queries for the parent + association.
2. The response still contains the association data the endpoint promises.

Example assertion shape (pseudo-code, adapt to the project's test utilities):

```kotlin
@Test
fun `list orders loads items in one fetch join, not N+1`() {
    // given: 5 orders, each with 2 items
    queryCounter.clear()
    val result = orderService.listOrders(page = 0, size = 5)
    assertThat(result).hasSize(5)
    assertThat(queryCounter.selectCount).isLessThanOrEqualTo(2)
}
```

If the count is still N+1 after the fix, the fix did not apply — usually the service loads via a different repository method than the one you changed, or the DTO mapping touches a second lazy association you missed.

## Output format

When you run this skill, report:

1. **Where:** file + method + line, and the association that is lazy-loaded in a loop.
2. **Query count:** expected queries before (1 + N) and after (1–2).
3. **Smallest fix:** fetch join, EntityGraph, batch size, or projection — with the exact code to change.
4. **What NOT to do:** do not suggest `EAGER`, do not suggest `JOIN FETCH` on two collections, do not suggest disabling lazy loading globally.
5. **Test:** the Testcontainers test that proves the fix, or the exact test to add.

## Common mistakes to refuse

- `fetch = FetchType.EAGER` on a collection to "make it work".
- `JOIN FETCH` on two `@OneToMany` collections in one query.
- `hibernate.enable_lazy_load_no_trans=true` — hides the problem and leaks sessions.
- Fetching the whole entity graph for a list endpoint that only needs 3 fields.
- Fixing the repository query but leaving a second lazy access in the DTO mapper.

## Clean-room note

This skill encodes general JPA/Hibernate patterns from public documentation and common production practice. It contains no employer code, internal data, or non-public designs.

**Source:** https://github.com/AddyKim0419/kotlin-spring-production-skills
