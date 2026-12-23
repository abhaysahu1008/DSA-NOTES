# Backend & Database Engineering Roadmap

A first-principles backend and database curriculum—starting from raw HTTP and `node:http` internals through PostgreSQL performance, transactions, and scaling.

---

## Phase 1: APIs, Web Fundamentals & Raw Node

- [ ] **1. What an API Actually Is (Contracts & Boundaries):** Why systems talk over defined interfaces instead of sharing memory, plus the client–server request/response cycle.
- [ ] **2. API Styles & Trade-offs:** REST (resource-oriented), RPC/JSON-RPC, GraphQL (client-shaped queries), and WebSockets/SSE (push/streaming)—when each one makes sense or breaks down.
- [ ] **3. API Design Mechanics:** Versioning (`/v1`, headers), consistent error shapes, filtering/sorting, and backward compatibility.
- [ ] **4. REST vs. RESTful & Statelessness:** Resource state vs. request state, JWTs vs. server-side RAM sessions, and why multi-server scaling breaks stateful RAM sessions.
- [ ] **5. HTTP Methods & Idempotency:** `GET`, `POST`, `PUT` (full replace), `PATCH` (partial update), `DELETE`, and safe retries.
- [ ] **6. HTTP Status Codes That Actually Matter:** `200`, `201`, `204`, `301`/`302`/`304`, `400` vs. `422`, `401` vs. `403`, `404`, `409`, `429`, and `500`.
- [ ] **7. Headers & Content Negotiation:** `Content-Type`, `Authorization`, `Accept`, `Cache-Control`, `ETag`, and why `Buffer.byteLength` beats `.length`.
- [ ] **8. DNS, TCP & Ports:** What actually happens between typing a URL and a server receiving bytes—and why `localhost` is still networking.
- [ ] **9. Streams & Chunked Body Parsing:** Why `req` is a readable stream, backpressure, body-size limits, and returning `400` on malformed JSON.
- [ ] **10. Node Event Loop & `libuv`:** Call stack, microtasks vs. macrotasks, non-blocking I/O, and what blocks a single-threaded server.

---

## Phase 2: API Security, Auth & Production Edge

- [ ] **11. API Security & Abuse Controls:** API keys vs. OAuth/JWT, request validation, and preventing mass assignment (over-posting).
- [ ] **12. Cookies vs. Bearer Tokens:** `HttpOnly`, `Secure`, `SameSite`, XSS/CSRF trade-offs, and refresh token rotation.
- [ ] **13. Password Hashing:** Why SHA-256 is wrong for passwords; salts, work factors, and timing-safe comparisons.
- [ ] **14. CORS & Preflight (`OPTIONS`):** Browser enforcement vs. server security—why `curl` doesn't care about CORS.
- [ ] **15. Rate Limiting & Idempotency Keys:** Preventing duplicate charges/bookings on retries and burst traffic.
- [ ] **16. Graceful Shutdown & Timeouts:** `SIGTERM`, draining active requests, keep-alive timeouts, and avoiding zombie connections.

---

## Phase 3: Relational Modeling & SQL Foundations

- [ ] **17. Tables, Keys & Normalization:** Primary/foreign keys, 1:N vs. M:N join tables, and when denormalization is intentional.
- [ ] **18. `NULL` Semantics & Three-Valued Logic:** Why `NULL = NULL` is unknown, `NOT IN` traps, and `COALESCE`.
- [ ] **19. Joins & Aggregation:** `INNER`, `LEFT`, `EXISTS` vs. `IN`, `GROUP BY`, and filtering before vs. after aggregation (`WHERE` vs. `HAVING`).
- [ ] **20. Constraints at the DB Layer:** `UNIQUE`, `CHECK`, `NOT NULL`, and `ON DELETE` rules—why app-level validation isn't enough.

---

## Phase 4: PostgreSQL Internals & Performance

- [ ] **21. B-Tree Indexes & Selectivity:** How indexes speed up reads, slow down writes, and fail on leading wildcards or unindexed functions.
- [ ] **22. Composite Indexes & Leftmost Prefix:** Why column order matters—equality first, range queries after.
- [ ] **23. Query Plans (`EXPLAIN ANALYZE`):** Seq Scan vs. Index Scan vs. Index Only Scan, row estimates vs. actuals.
- [ ] **24. MVCC, Bloat & `VACUUM`:** How Postgres handles concurrent reads and writes without blocking, and why dead tuples matter.

---

## Phase 5: Transactions, Caching & Scaling

- [ ] **25. ACID & Isolation Levels:** Dirty reads, non-repeatable reads, phantom reads, and `READ COMMITTED` vs. `SERIALIZABLE`.
- [ ] **26. Locking & Deadlocks:** Row-level locks (`FOR UPDATE`), lock ordering, and retryable conflict handling.
- [ ] **27. Pagination Strategies:** `OFFSET`/`LIMIT` drift and slowness vs. keyset (cursor) pagination.
- [ ] **28. Caching & Cache Invalidation:** Cache-aside with Redis, TTLs, cache stampedes, and keeping DB writes consistent.
- [ ] **29. Connection Pooling & Outbox Pattern:** Why opening a DB connection per request dies under load, pool sizing/PgBouncer, and reliable event writes.
