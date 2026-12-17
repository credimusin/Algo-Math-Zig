# What I Learned Today (WILT) — Stage 2 (Algorithms, Math & Zig)

Learning log: one row per session. Wrap-up protocol and note schema: `AGENTS.md` §6.
"Weak Spots" = wrong or "не знаю" answers from the end-of-session blitz (`AGENTS.md` §5.2). The agent uses them for "Кстати" blocks and future blitzes.

## Stage 1 Carry-Over Weak Spots (Hardware & Zig Baseline)
Key low-level facts from Stage 1 (`CS:APP & Zig`) relevant to Stage 2 data structures, cache locality, and the `S2W9` multi-threaded DAG Capstone:
- **CPU Cache Line & Write Policies**: Cache line = `64 bytes`; `Write-Through` = synchronous write to DRAM vs `Write-Back` = deferred eviction of dirty line; conflict misses on power-of-two strides.
- **IEEE 754 Float Non-Associativity**: `(a + b) + c != a + (b + c)` due to mantissa bit truncation on exponent alignment (not overflow).
- **Allocator Fragmentation & Free Lists**: `Internal fragmentation` = slack/padding inside an allocated block vs `External fragmentation` = non-contiguous free gaps; intrusive `FreeNode` pointers live inside free payload bytes.
- **Zig Optionals & Pointers**: `?T` = optional/nullable type, `x.?` = unwrap optional (panics on `null`), `ptr.*` = pointer dereference.
- **Condition Variable & Deadlock Rules**: `Condition.wait(&mutex)` atomically unlocks the mutex on sleep and re-locks it before returning (always wrap in `while (!pred)` against spurious wakeups); prevent `A -> B` vs `B -> A` deadlocks via strict global lock ordering.

---

## Stage 2 Learning Log

| Date | Topic | Note Link | Core Concepts | Weak Spots |
| :--- | :--- | :--- | :--- | :--- |
