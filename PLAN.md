# Stage 2 Engineering Curriculum: Algorithms, Applied Discrete Mathematics & Zig

## Strategic Focus
100% algorithmic, mathematical, and data-structure engineering immersion (`S2W1`–`S2W9`):
- **Algorithm Design & Analysis**: Steven S. Skiena — *The Algorithm Design Manual*, 3rd ed. (`books/Skiena_The-Algorithm-Design-Manual.pdf`), including end-of-chapter `Exercises`.
- **Applied Discrete Mathematics & Probability**: Eric Lehman, F. Thomson Leighton, Albert R. Meyer — *Mathematics for Computer Science* (**MIT 6.042J**, free MIT OCW textbook) paired directly with Skiena's mathematical sections (`1.4`, `1.6`, `2.6–2.8`, `5.3–5.4`, `6.1–6.5`).
- **Systems Implementation in Zig (`0.17.0`)**: Every data structure, algorithm, and mathematical simulation built from scratch with explicit `std.mem.Allocator` injection, zero hidden allocations, strict error sets, and empirical hardware benchmarking.
- **Authorial Course Packaging**: Every completed sprint is packaged into Obsidian (`/var/home/bmo/Documents/NEN/10-19 Projects/17 Systems Journey/Algorithms & Math/`) as a self-contained course module (`AGENTS.md` §6.1).

### Stage 1 Hardware & Zig Baseline (Available for Reuse & Recall)
Completed in `/var/home/bmo/Devs/Learning` (`S1W1`–`S1W17`):
- Bitwise masks/shifts & integer overflow (`S1W2`); System V ABI, struct alignment & pointer overhead (`S1W5`).
- 64-byte CPU cache lines, spatial/temporal locality, row-major layout & Linux vDSO monotonic clock (`S1W6`).
- Custom `std.mem.Allocator` (`VTable`), `Arena` bump allocator & intrusive `Explicit Free List` (`S1W14`).
- 4 KB buffered RIO `BufReader`/`BufWriter` over raw Linux descriptors (`S1W15`, `S1W17`).
- Multi-threading (`std.Thread`, `std.Io.Mutex`, `std.Io.Condition`, `std.atomic.Value`, bounded `RingBuffer`, deadlock lock ordering `S1W16`).

---

## 1. Weekly Rhythm & Time Allocation (5.5 h / week — Morning-Only Weekdays + Saturday Lab)

Calendar file: `stage2_schedule_2027.ics` (**Jan 11 – Mar 13, 2027**, `Europe/Moscow`). No evening sessions.

| Day | Time Window | Modality | Focus |
| :--- | :--- | :--- | :--- |
| **Monday** | 07:45 – 08:45 (1h) | Algorithms Theory | Target Skiena chapter/sections + NEN `42.02` notes + 1–2 written counterexample/invariant problems |
| **Tuesday** | — | Rest / Recovery | Offline |
| **Wednesday** | 07:45 – 08:45 (1h) | Discrete Math & Proofs | Mathematical derivations, proofs on paper, and written analysis exercises (Skiena + MIT 6.042J) |
| **Thursday** | — | Rest / Recovery | Offline |
| **Friday** | 07:45 – 08:45 (1h) | Core Zig Scaffold | Implementing the week's foundational data structure / engine in Zig with `zig test` |
| **Saturday** | 09:30 – 12:00 (2.5h) | Algo-Math Lab (`M1`–`M9`) | Solving end-of-chapter Skiena `Exercises` in Zig + empirical math verification & cross-week synthesis |
| **Sunday** | — | Offline | Deep recovery |

> Pace note: the schedule is a guide, not a deadline. The **Coverage Maps** (§5) guard content, not dates (`AGENTS.md` §4).

---

## 2. Stage 2 Sprints (`S2W1`–`S2W9`)

### Current
- **Next up**: **S2W1** (Start: Monday, Jan 11, 2027) — Skiena Ch. 1–2 + Discrete Foundations + Lab `M1` (`w01-analysis/`).

---

- **S2W1 (Jan 11 – Jan 16, 2027): Analysis & Discrete Foundations — Skiena Ch. 1–2** (`w01-analysis/`)
  - *Mon — Algorithms*: Correctness, counterexamples to greedy heuristics, combinatorial modeling (Ch. 1.1–1.6, pp. 3–21); RAM model, best/worst/average case, Big-O/Ω/Θ, dominance relations (Ch. 2.1–2.5, pp. 31–45). Written: Ex. `1-5`, `1-6`, `2-8`, `2-9`. NEN: `[[Алгоритм vs Эвристика]]`, `[[Моделирование задачи (Combinatorial Objects)]]`, `[[Модель вычислений RAM]]`, `[[O-нотация (Big Oh Notation)]]`.
  - *Wed — Math*: Propositional logic, predicates, sets, relations, functions (injective/surjective/bijective), mathematical induction & closed-form summations ($\sum i, \sum i^2, \sum a^i$, harmonic $H_n$) (Skiena `1.4`, `1.6`, `2.6–2.8`, pp. 15–21, 46–53; MIT 6.042J Part I & III). Proofs: Ex. `1-9` (Horner), `1-11` (Euclid `gcd`), `1-12`, `1-13`, `1-16`, `2-2` (`Pesky`), `2-5` (doubling loop $\Theta(n)$). NEN: `[[Доказательство корректности (Индукция и Противоречие)]]`, `[[Математические суммы и логарифмы]]`.
  - *Fri — Zig Core*: `CountingAllocator` wrapper (`std.mem.Allocator` `VTable` tracking allocations/bytes) + statistical monotonic benchmarking runner (`bench.zig`: warmup, min/median/mean, $T(2N)/T(N)$ ratio).
  - *Sat — Lab `M1`*:
    - *Math in Zig*: Empirical doubling ratios $T(2N)/T(N)$ across $O(\log n), O(n), O(n \log n), O(n^2)$ exposing L1/L2/DRAM cache step functions; Horner's rule (`1-9`) vs naive polynomial (`2-6`) & $O(\log n)$ binary exponentiation (`2.7.5`).
    - *Skiena Exercises in Zig*: Ex. `1-30` (2D Robot Tour TSP heuristics: Nearest Neighbor vs Closest Pair), Ex. `1-32` (integer division via bitwise shifts without `/` or `*`), Programming Challenge `1-1` ($3n+1$ Collatz cycle length).
  - *Status*: Planned

- **S2W2 (Jan 18 – Jan 23, 2027): Fundamental Data Structures & Amortized Analysis — Skiena Ch. 3.1–3.3** (`w02-data-structures/`)
  - *Mon — Algorithms*: Contiguous vs linked memory layouts, spatial locality & pointer overhead, stacks, queues, dictionary ADT (Ch. 3.1–3.3, pp. 69–80; Catalog `15.1`, pp. 440–444). Written: 6-operation dictionary complexity matrix & Ex. `3-7` ($O(1)$ singly-linked deletion caveat). NEN: `[[Массивы vs Связные списки]]`, `[[Стеки и Очереди]]`.
  - *Wed — Math*: Amortized analysis via Aggregate, Accounting, and Tarjan's Potential ($\Phi$) methods: prove $\hat{c}_i = c_i + \Phi(D_i) - \Phi(D_{i-1}) \le 3$ for $\times 2$ dynamic array ($\Phi = 2n - m$), prove $O(1)$ two-stack queue ($\Phi = 2|S_{\text{in}}|$), and solve Ex. `3-5` ($1/2$ shrink thrashing counterexample vs $1/4$ shrink $\Phi$ proof).
  - *Fri — Zig Core*: Generic `Stack(T)` (with $\times 2$ growth & $1/4$ shrink policy) and `DoublyLinkedList(T)` (`push/pop` front/back, $O(1)$ `remove(*Node)`) with injected `Allocator` and zero-leak `deinit`.
  - *Sat — Lab `M2`*:
    - *Math in Zig*: Step-by-step runtime check of $c_i + \Phi_i - \Phi_{i-1} \le 3$ across $10^5$ mixed `push`/`pop` ops (Ex. `3-5`) + benchmark contiguous slice vs `DoublyLinkedList` vs intrusive list / power-of-two `RingBuffer` (`idx & (cap - 1)`).
    - *Skiena Exercises in Zig*: Ex. `3-1` (balanced parentheses validator returning exact index of first offending paren), Ex. `3-3` (in-place $O(n)$ reversal of singly linked list), Ex. `3-4` (`MinStack` with worst-case $O(1)$ `push`, `pop`, `findMin`).
  - *Status*: Planned

- **S2W3 (Jan 25 – Jan 30, 2027): Trees, Priority Queues & Heapsort — Skiena Ch. 3.4–3.5, 4.3** (`w03-trees-heaps/`)
  - *Mon — Algorithms*: Binary search trees (search, insert, delete 0/1/2 children), worst-case $O(n)$ degeneration & balancing invariants, Priority Queue ADT, implicit array heaps, in-place Heapsort (Ch. 3.4–3.5, pp. 81–88; Ch. 4.3, pp. 115–124). Written: Ex. `3-16` (tree pointer storage efficiency), `4-19` (max-heap vs sorted array). NEN: `[[Деревья двоичного поиска (BST)]]`, `[[Очереди с приоритетом (Priority Queues)]]`, `[[Сортировка кучей (Heapsort)]]`.
  - *Wed — Math*: Tree height bounds ($\lceil \log_2(n+1) \rceil$ vs $n$), rigorous series convergence proof of Floyd's bottom-up `build_heap` ($\sum_{h=0}^{\lfloor \log_2 n \rfloor} \lceil n / 2^{h+1} \rceil h \le n \sum_{h \ge 1} h/2^h = 2n$, Ch. 4.3.4 & MIT 6.042J Sums), and generalized $d$-ary heap index arithmetic (`parent = (i - 1) / d`, `child_k = d * i + k + 1`).
  - *Fri — Zig Core*: Generic flat-array `BinaryHeap(T, lessThan)` (`push`, `pop`, `peek`, `replaceTop`, $O(n)$ `initFromSlice`) + zero-allocation in-place `heapsort`.
  - *Sat — Lab `M3`*:
    - *Math in Zig*: Verify empirical `build_heap` `siftDown` count $\le 2N$ on $10^6$ keys; implement cache-line-aligned 4-ary heap ($d = 4$, four `u64` children = 32B inside one 64B cache line) and benchmark against binary heap (`S2W1` `bench`).
    - *Skiena Exercises in Zig*: Ex. `4-17` (Top-$K$ smallest in $O(n + k \log n)$ and streaming $O(n \log k)$), Ex. `4-18` ($K$-way sorted stream merge in $O(n \log k)$), Ex. `3-22` (streaming median in $O(\log n)$ via paired Max-Heap + Min-Heap).
  - *Status*: Planned

- **S2W4 (Feb 1 – Feb 6, 2027): Hashing & Probabilistic Structures — Skiena Ch. 3.7, Ch. 6** (`w04-hashing-probabilistic/`)
  - *Mon — Algorithms*: Hash functions, collision resolution (chaining vs open addressing / linear probing), deletion subtleties (tombstones vs backward-shift), canonicalization, Bloom filters, Rabin-Karp rolling hash (Ch. 3.7, pp. 93–97; Ch. 6.3–6.5, 6.7, pp. 181–189). Written: Ex. `6-8` (rotodrome word pairs). NEN: `[[Хеширование и Хеш-таблицы]]`.
  - *Wed — Math*: Discrete probability & combinatorics (Ch. 6.1–6.5, pp. 172–185; MIT 6.042J Parts III–IV): sample spaces, independence, indicator random variables, Linearity of Expectation, Birthday Paradox ($1 - e^{-n^2/(2M)}$, Ex. `6-5`), Balls-and-Bins & Coupon Collector ($M H_M \approx M \ln M$), calculus derivation of optimal Bloom filter hash count $k = \frac{m}{n} \ln 2$ and false-positive rate $p \approx (1 - e^{-kn/m})^k$ (Ex. `6-12`).
  - *Fri — Zig Core*: Open-addressing `HashMap(K, V)` (linear probing, deletion, load-factor $> 0.7$ geometric rehash) + bit-packed `BloomFilter` over `[]u64` using Kirsch-Mitzenmacher double hashing ($h_1(x) + i \cdot h_2(x)$).
  - *Sat — Lab `M4`*:
    - *Math in Zig*: Monte-Carlo Balls-and-Bins max bucket load + empirical Bloom filter false-positive curve across $k = 1..12$ vs $(1 - e^{-kn/m})^k$ verifying minimum at $k = \frac{m}{n} \ln 2$.
    - *Skiena Exercises in Zig*: Ex. `6-7` ($O(1)$ `LRUCache` synthesizing `HashMap` + `S2W2` intrusive `DoublyLinkedList`), Rabin-Karp $O(n+m)$ modular rolling-hash substring search (`6.7` / LeetCode `6-2`), Ex. `6-10` (uniform `rand10` from `rand7` via rejection sampling); optional bonus: Count-Min Sketch.
  - *Status*: Planned

- **S2W5 (Feb 8 – Feb 13, 2027): Sorting, Binary Search & Divide-and-Conquer — Skiena Ch. 4, Ch. 5.1–5.4** (`w05-sorting-search/`)
  - *Mon — Algorithms*: Applications of sorting, stability, Mergesort, randomized Quicksort (Las Vegas vs Monte Carlo), distribution/bucketing sort, half-open binary search boundary invariants `[low, high)`, counting occurrences, exponential & monotonic-predicate search (Ch. 4.1–4.2, 4.5–4.7, pp. 109–115, 127–138; Ch. 5.1–5.2, pp. 147–151). NEN: `[[Сортировка слиянием (Mergesort)]]`, `[[Быстрая сортировка (Quicksort)]]`, `[[Распределяющая сортировка (Bucketing)]]`, `[[Бинарный поиск и его вариации]]`.
  - *Wed — Math*: Divide-and-conquer recurrences $T(n) = aT(n/b) + f(n)$, recursion trees & Master Theorem (3 cases), comparison-tree sorting lower bound $\log_2(n!) = \Theta(n \log n)$ via Stirling's formula, and indicator-variable derivation of $2n \ln n$ expected comparisons in Randomized Quicksort (Ch. 5.3–5.4, pp. 152–155; MIT 6.042J Parts III–IV). Written: Ex. `4-22`, `4-25`, `6-11`. NEN: `[[Рекуррентные соотношения и Master Theorem]]`.
  - *Fri — Zig Core*: In-place `quicksort` (Hoare partition, median-of-three pivot, insertion-sort cutoff $N \le 16$, smaller-side recursion bounding stack to $O(\log n)$ per Ex. `4-26`) + generic `lowerBound`, `upperBound`, `partitionPoint`.
  - *Sat — Lab `M5`*:
    - *Math in Zig*: Measure Randomized Quicksort average comparisons divided by $N \ln N$ across $N = 10^3..10^6$ (convergence to $2.0$) and benchmark against `S2W3` `heapsort`.
    - *Skiena Exercises in Zig*: Ex. `4-21` (`quickselect` expected $O(n)$ order statistics for $p50/p95/p99$), Ex. `4-14` (merge overlapping intervals in $O(n \log n)$), Ex. `4-23` (3-way Dutch National Flag partition in $O(n)$), Ex. `5-1` (circularly shifted sorted array max/search in $O(\log n)$), Ex. `5-4` (unimodal array peak in $O(\log n)$).
  - *Status*: Planned

- **S2W6 (Feb 15 – Feb 20, 2027): Graph Traversal, Cycles & Topology — Skiena Ch. 7** (`w06-graphs/`)
  - *Mon — Algorithms*: Graph flavors, adjacency matrix vs lists, BFS (connected components, unweighted shortest paths, 2-coloring), DFS (cycle detection, articulation vertices), directed graphs (topological sorting, strongly connected components) (Ch. 7.1–7.10, pp. 197–234; Catalog `15.4`, pp. 452–455). Written: Ex. `7-7` (BFS queue vs DFS stack peak memory), `7-42`. NEN: `[[Обход в ширину (BFS)]]`, `[[Обход в глубину (DFS)]]`.
  - *Wed — Math*: Graph invariants (Handshaking Lemma $\sum \deg(v) = 2|E|$, trees $|E| = |V| - 1$, bipartiteness $\iff$ no odd cycles), DAG partial orders (posets), DFS `[entry, exit]` parenthesis theorem & 4-edge classification (tree, back, forward, cross; cycle $\iff$ back edge) (MIT 6.042J Part II; Written: Ex. `7-9`).
  - *Fri — Zig Core*: Cache-friendly flat-array Compressed Sparse Row (`CsrGraph`: `offsets: []u32`, `edges: []u32` built via prefix sums) + BFS shortest-path reconstruction & Kahn's topological sort (`error.CycleDetected`).
  - *Sat — Lab `M6`*:
    - *Math in Zig*: Assert Handshaking Lemma & forest Euler relation $|E| = |V| - C$ on generated graphs; benchmark `CsrGraph` BFS vs pointer-allocated adjacency lists (`S2W1` `bench`).
    - *Skiena Exercises in Zig*: Ex. `7-15` / Challenge `7-1` (2-coloring bipartiteness check with odd-cycle conflict witness), Ex. `7-11` (evaluating arithmetic expression DAG with shared subexpressions in $O(V + E)$), 3-color DFS cycle detector (`white/gray/black`) printing exact cycle chain, and Tarjan's single-pass SCC (reusing `S2W2` `Stack`).
  - *Status*: Planned

- **S2W7 (Feb 22 – Feb 27, 2027): Weighted Graphs, MST, Union-Find & Shortest Paths — Skiena Ch. 8.1–8.3** (`w07-weighted-graphs/`)
  - *Mon — Algorithms*: Minimum Spanning Trees (Prim, Kruskal), Disjoint-Set Union-Find, shortest paths (Dijkstra, Bellman-Ford negative edges, Floyd-Warshall all-pairs & transitive closure) (Ch. 8.1–8.3, pp. 243–263; Catalog `15.5`, `18.3–18.4`). Written: Ex. `8-16` ($+k$ edge shift trap), `8-17` & `8-18` (MST vs shortest-path tree), `8-24` (longest path trap). NEN: `[[Минимальное остовное дерево (Prim, Kruskal)]]`, `[[Кратчайшие пути (Dijkstra, Floyd-Warshall)]]`.
  - *Wed — Math*: Cut Property exchange proof of MST greedy optimality, edge relaxation triangle inequality $d[v] \le d[u] + w(u, v)$ & 3-node negative-edge Dijkstra counterexample, Union-Find rank bound $\le \log_2 n$ + path compression $O(\alpha(n))$, and tropical $(\min, +)$ matrix multiplication $A^k$ for exact $k$-edge shortest paths (MIT 6.042J Part II; Ex. `8-26`).
  - *Fri — Zig Core*: Weighted `CsrGraph` + lazy-deletion `Dijkstra` engine directly reusing `S2W3` `BinaryHeap` and `S2W6` `CsrGraph`, plus flat-array `UnionFind` (union-by-rank + path compression).
  - *Sat — Lab `M7`*:
    - *Math in Zig*: Ex. `8-26` — exact $k$-edge shortest paths via tropical $(\min, +)$ matrix binary exponentiation in $O(|V|^3 \log k)$ (reusing `S2W1` fast exponentiation).
    - *Skiena Exercises in Zig*: `Kruskal` MST (reusing `S2W5` `quicksort` + `UnionFind`), Ex. `8-22` (max-height vehicle bottleneck path), Ex. `8-25` ($O(V + E)$ shortest/longest path on weighted DAG via `S2W6` TopoSort — direct precursor to Capstone CPM), Ex. `8-27` (currency arbitrage detection via $-\ln(\text{rate})$ and Bellman-Ford negative cycle trace).
  - *Status*: Planned

- **S2W8 (Mar 1 – Mar 6, 2027): Dynamic Programming & State-Space Optimization — Skiena Ch. 10.1–10.3, 10.5** (`w08-dp/`)
  - *Mon — Algorithms*: Caching vs computation, memoization vs bottom-up tabulation, Approximate String Matching (Edit Distance & path reconstruction), Longest Increasing Subsequence (LIS), Subset Sum / Knapsack + 15-min conceptual overview of reductions & `P` vs `NP` (Ch. 10.1–10.3, 10.5, pp. 307–330; Ch. 11.1, 11.9, pp. 355–357, 379–382). Written: Ex. `10-12a` (`{1, 6, 10}` greedy coin counterexample) & manual 6x6 Levenshtein table (`Ex. 10-6`). NEN: `[[Принципы динамического программирования]]`, `[[Задача о рюкзаке (Knapsack Problem)]]`, `[[NP-полнота (NP-Completeness)]]`.
  - *Wed — Math*: Formulating Bellman recurrence equations & state-transition DAGs (`Ex. 10-2` house robber, `10-12b` coins, `10-15` rod cutting, `10-20` right-to-left 1D 0/1 Knapsack invariant), proving `d(T, P) = |SCS(T, P)| - |LCS(T, P)|` (`Ex. 10-9b`), and dimensionality reduction $O(n \cdot m) \to O(\min(n, m))$ memory (Ch. 10.9, pp. 340–341).
  - *Fri — Zig Core*: Levenshtein & Damerau-Levenshtein adjacent-transposition (`Ex. 10-6`) edit distance with two-row $O(\min(n, m))$ memory (single buffer allocation) + full 2D backpointer edit-script reconstruction.
  - *Sat — Lab `M8`*:
    - *Math in Zig*: Benchmark top-down memoization (`S2W4` `HashMap`) vs bottom-up flat-slice tabulation (`S2W1` `bench` + `CountingAllocator`) and property-test `Ex. 10-9b`.
    - *Skiena Exercises in Zig*: Ex. `10-12b` (minimum coin change with coin reconstruction), Ex. `10-20` (1D 0/1 Subset-Sum / Knapsack in $O(nT)$), $O(n \log n)$ Patience-sorting LIS (reusing `S2W5` `lowerBound`), and Ex. `10-9` line-by-line `diff` CLI tool on LCS + string hashing (`S2W4`) + 4 KB buffered reader (`S1W15`).
  - *Status*: Planned

- **S2W9 (Mar 8 – Mar 13, 2027): Stage 2 Algo-Math Capstone — Multi-Threaded DAG Task Scheduler** (`w09-capstone-dag-scheduler/`)
  - *Mon — Architecture*: Designing a parallel DAG task execution engine (`dag.zig`, `cpm.zig`, `scheduler.zig`, `main.zig`), strict error sets (`CycleDetected`, `UnknownTask`, `InvalidWeight`, `TaskFailed`), `Arena` parse phase + zero-allocation execution phase (Skiena Ch. 13, pp. 429–433; Catalog `17.9` Job Scheduling & `18.2` Topological Sorting).
  - *Wed — Math*: Critical Path Method (CPM) on weighted DAGs: forward pass Earliest Start/Finish ($ES[v] = \max_{(u,v)} EF[u], EF[v] = ES[v] + w[v]$), backward pass Latest Start/Finish ($LF[u] = \min_{(u,v)} LS[v]$), slack ($LS[v] - ES[v] \ge 0$, critical path = zero-slack chain $T_\infty$), and Work-Span (Brent's / Amdahl's) Theorem ($\max(T_1/p, T_\infty) \le T_p \le T_1/p + T_\infty$; MIT 6.042J Part II & Skiena Ch. 5.7, pp. 159–161). Hand-solve an 8–10 node reference DAG for unit tests.
  - *Fri — Zig Analytical Core*: Task specification parser (`S2W4` `HashMap` + `Arena`) into `CsrGraph` (`S2W6`), 3-color DFS cycle guard with exact cycle trace, and topological forward/backward CPM pass outputting $ES, EF, LS, LF, \text{slack}, T_1, T_\infty$ verified against Wednesday's manual calculation.
  - *Sat — Lab `M9` (Stage 2 Finale)*: Bounded multi-threaded worker pool (`std.Thread`, `std.Io.Mutex`, `std.Io.Condition`, atomic `remaining_deps` from Stage 1 `S1W16`) dispatching ready tasks from `S2W3` `BinaryHeap` ordered by critical-path priority (minimum $LS$ / slack); benchmark wall-clock $T_p$ across $p \in \{1, 2, 4, 8\}$ threads (`S2W1` `bench`) to verify $\max(T_1/p, T_\infty) \le T_p \le T_1/p + T_\infty$ with 0 runtime heap allocations.
  - *Status*: Planned

### Post-Stage 2 Consolidation (1 week)
Consolidate Stage 2 notes in Obsidian (`17 Systems Journey/Algorithms & Math/`), optional Anki TSV export of Stage 2 `Weak Spots`, transition to Stage 3 (DDIA & Distributed Homelab).

---

## 3. Saturday Algo-Math Lab Queue (`M1`–`M9`)

| # | Date (2027) | Sprint | Lab Focus (Math-in-Zig + Skiena End-of-Chapter Exercises) | Status |
| :--- | :--- | :--- | :--- | :--- |
| M1 | Jan 16 | S2W1 | Doubling ratios $T(2N)/T(N)$ & cache steps, Horner/FastPow (`1-9`, `2-6`), TSP (`1-30`), bit-div (`1-32`), `3n+1` | Planned |
| M2 | Jan 23 | S2W2 | Potential $\Phi_i$ runtime invariant (`3-5`), parens (`3-1`), list reverse (`3-3`), `MinStack` (`3-4`), locality bench | Planned |
| M3 | Jan 30 | S2W3 | $\le 2N$ `build_heap` check, cache-aligned 4-ary vs binary heap, Top-$K$ (`4-17`), $K$-way merge (`4-18`), median (`3-22`) | Planned |
| M4 | Feb 06 | S2W4 | Balls-and-Bins & Bloom FP curve (`6-12`), $O(1)$ `LRUCache` (`6-7`), Rabin-Karp (`6.7`), `rand10` (`6-10`) | Planned |
| M5 | Feb 13 | S2W5 | Quicksort $2n \ln n$ constant test, `quickselect` $p99$ (`4-21`), intervals (`4-14`), 3-way (`4-23`), search (`5-1`, `5-4`) | Planned |
| M6 | Feb 20 | S2W6 | Graph invariants & CSR bench, 2-coloring (`7-15`), expr DAG (`7-11`), 3-color cycle trace, Tarjan SCC | Planned |
| M7 | Feb 27 | S2W7 | Tropical $(\min,+)$ matrix $A^k$ (`8-26`), Kruskal MST, bottleneck (`8-22`), DAG paths (`8-25`), arbitrage (`8-27`) | Planned |
| M8 | Mar 06 | S2W8 | Memo vs tabulation bench, coins (`10-12b`), 1D Knapsack (`10-20`), $O(n \log n)$ LIS, LCS `diff` CLI (`10-9`) | Planned |
| M9 | Mar 13 | S2W9 | **Stage 2 Capstone**: Multi-threaded DAG scheduler (`Thread`/`Mutex`/`MinHeap`) & Brent's bound $\max(T_1/p, T_\infty) \le T_p$ | Planned |

---

## 4. Coverage Maps (Source of Truth)

Statuses: `Done`, `In Progress`, `Planned`, `Deferred → S2W<N>`, `Skipped (reason)`, `Optional`. Rules: `AGENTS.md` §4.3.

### 4.1 Skiena — *The Algorithm Design Manual* (3rd ed.)
| Ch. | Sections | Book Pages | Sprint | Status |
| :--- | :--- | :--- | :--- | :--- |
| 1 | 1.1–1.10 Introduction to algorithm design, correctness, induction, modeling | 3–30 | S2W1 | Planned |
| 2 | 2.1–2.11 RAM model, Big-O/Ω/Θ, dominance, summations, logarithms | 31–68 | S2W1 | Planned |
| 3 | 3.1–3.3, 3.10 Arrays, linked lists, stacks, queues, dictionaries | 69–80, 103–108 | S2W2 | Planned |
| 3 | 3.4–3.5 Binary search trees, priority queues | 81–88 | S2W3 | Planned |
| 3 | 3.7 Hashing | 93–97 | S2W4 | Planned |
| 3 | 3.6, 3.8–3.9 War stories & specialized structures overview | 89–92, 98–102 | — | Optional |
| 4 | 4.3 Heapsort & $O(n)$ heap construction | 115–124 | S2W3 | Planned |
| 4 | 4.1–4.2, 4.4–4.9 Mergesort, Quicksort, bucketing, lower bounds | 109–115, 125–146 | S2W5 | Planned |
| 5 | 5.1–5.4, 5.10 Binary search variants, divide-and-conquer recurrences | 147–155, 166–170 | S2W5 | Planned |
| 5 | 5.7 Parallel algorithms & pitfalls (Amdahl / work-span) | 159–161 | S2W9 | Planned |
| 5 | 5.5–5.6, 5.8–5.9 Fast multiplication, closest pair, convolution/FFT | 155–158, 161–165 | — | Optional |
| 6 | 6.1–6.11 Probability, Balls & Bins, Bloom filters, Birthday paradox, Rabin-Karp | 171–196 | S2W4 | Planned |
| 7 | 7.1–7.11 Graph flavors, representations, BFS, DFS, cycles, topo-sort, SCC | 197–242 | S2W6 | Planned |
| 8 | 8.1–8.3, 8.8 MST (Prim/Kruskal), Union-Find, shortest paths (Dijkstra/FW/BF) | 243–263, 276–280 | S2W7 | Planned |
| 8 | 8.4–8.7 Network flows, bipartite matching, randomized min-cut | 264–275 | — | Optional |
| 9 | 9.1–9.8 Combinatorial search, backtracking, pruning, A* | 281–306 | — | Optional |
| 10 | 10.1–10.3, 10.5, 10.9, 10.11 DP principles, Edit Distance, LIS, Subset Sum/Knapsack | 307–330, 340–354 | S2W8 | Planned |
| 10 | 10.4, 10.6–10.8, 10.10 Ordered partition, CFG parsing (CKY), war stories | 326–328, 331–339 | — | Optional |
| 11 | 11.1, 11.9 Reductions & `P` vs `NP` conceptual overview (`11.2–11.8` SAT Optional) | 355–357, 379–382 | S2W8 | Planned |
| 12 | 12.1–12.11 Approximation algorithms, local search, simulated annealing, quantum | 389–428 | — | Optional |
| 13 | 13.1 How to design algorithms (synthesis checklist) | 429–434 | S2W9 | Planned |
| 14–22 | Hitchhiker's Guide Catalog (`15.1–15.5`, `17.1–17.3`, `17.9`, `18.1–18.4`, `21.4/21.8`) | 435–718 | S2W2–W9 | Reference only |

### 4.2 Applied Discrete Mathematics & Probability (MIT 6.042J + Skiena)
| # | Mathematical Module | Primary Reference Sections | Sprint | Status |
| :--- | :--- | :--- | :--- | :--- |
| DM1 | Propositional/predicate logic, sets, relations, bijections, induction, closed-form sums ($\sum i, \sum i^2, \sum a^i, H_n$) | MIT 6.042J Part I (Proofs, Logic, Sets, Induction) & Part III (Sums & Asymptotics); Skiena `1.4`, `2.6–2.8` | S2W1 | Planned |
| DM2 | Amortized complexity: Aggregate, Accounting, and Tarjan's Potential ($\Phi$) method ($\times 2$ grow / $1/4$ shrink, 2-stack queue) | Skiena `3.1.1`, Ex. `3-5`; Tarjan potential method ($\hat{c}_i = c_i + \Phi_i - \Phi_{i-1}$) | S2W2 | Planned |
| DM3 | Tree height logarithmic bounds, differentiating geometric series $\sum h/2^h = 2$ ($O(n)$ `build_heap`), $d$-ary heap indexing | MIT 6.042J Part III (Sums); Skiena `2.7.2`, `4.3.4` | S2W3 | Planned |
| DM4 | Discrete probability, indicator RVs, Linearity of Expectation, Birthday Paradox, Balls & Bins, Coupon Collector, Bloom filter calculus ($k = \frac{m}{n}\ln 2$) | MIT 6.042J Part III–IV (Counting, Probability, Random Variables, Expectation); Skiena `6.1–6.5`, Ex. `6-12` | S2W4 | Planned |
| DM5 | Divide-and-conquer recurrences, recursion trees, Master Theorem, Stirling $\log_2(n!) = \Theta(n \log n)$, Quicksort $2n \ln n$ expectation | MIT 6.042J Part III–IV (Recurrences, Stirling, Expectation); Skiena `4.6.1`, `4.7.1`, `5.3–5.4` | S2W5 | Planned |
| DM6 | Graph invariants ($\sum \deg(v) = 2|E|$, trees $|E| = |V|-1$, bipartite odd-cycle theorem), DAG posets, DFS 4-edge classification | MIT 6.042J Part II (Directed Graphs & Partial Orders, Simple Graphs); Skiena `7.8–7.10` | S2W6 | Planned |
| DM7 | MST Cut Property exchange proof, triangle inequality relaxation, Union-Find rank/$\alpha(n)$, tropical $(\min, +)$ matrix powers $A^k$ | MIT 6.042J Part II (Spanning Trees); Skiena `8.1.3`, `8.3`, Ex. `8-26` | S2W7 | Planned |
| DM8 | Bellman recurrence equations, implicit state-space DAGs, SCS/LCS identity, memory dimensionality reduction | Skiena `10.1–10.3`, `10.9`, Ex. `10-9b`, `10-20` | S2W8 | Planned |
| DM9 | Critical Path Method (CPM: $ES, EF, LS, LF, \text{slack}$) on weighted DAGs & Work-Span (Brent's / Amdahl's) parallel bounds | MIT 6.042J Part II (Parallel Task Scheduling / Critical Path); Skiena `5.7` | S2W9 | Planned |

---

## 5. Workspace & Knowledge Conventions

1. **Practice directories** (created by the user at repo root):
   - `w01-analysis/`, `w02-data-structures/`, `w03-trees-heaps/`, `w04-hashing-probabilistic/`, `w05-sorting-search/`, `w06-graphs/`, `w07-weighted-graphs/`, `w08-dp/`, `w09-capstone-dag-scheduler/`.
   - Cross-sprint code reuse is intentional (e.g. `w01` `bench.zig` & `CountingAllocator` imported across `w02`–`w09`; `w03` `BinaryHeap` + `w06` `CsrGraph` imported in `w07` Dijkstra and `w09` DAG Scheduler).
2. **Course-ready Obsidian notes**: `/var/home/bmo/Documents/NEN/10-19 Projects/17 Systems Journey/Algorithms & Math/` (`AGENTS.md` §6.1), synced with `/var/home/bmo/Documents/NEN/10-19 Projects/17 Systems Journey/Repo files stage2/`.
