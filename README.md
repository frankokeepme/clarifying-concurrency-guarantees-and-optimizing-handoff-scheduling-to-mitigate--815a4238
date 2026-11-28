# Clarifying Concurrency Guarantees and Optimizing Handoff Scheduling to Mitigate Fair Lock Bottlenecks and Wakeup Latency

## 1. The Handoff Paradox: How Strict Fairness Triggers Wakeup Latency and Scheduler Convoying

When I traced high-contention tail latency spikes down into kernel wakeup paths and lock handoff chains, the surprise was never raw atomic instruction cost. The real tax came from what strict FIFO or ticket ordering forces the operating system scheduler to do when a lock holder releases ownership. In a barging (unfair) lock, a newly arriving or just-woken thread grabs the atomic state directly while its L1/L2 cache lines are still hot and its execution context is already sitting on a hardware core. In a fair lock that relays wakeups explicitly—passing ownership or waking the next queued waiter in arrival or ticket order—that direct handoff breaks down into a chain of state transitions, cross-core interrupts, and scheduler queue waits.

Here is the core paradox: a lock designed to prevent starvation and enforce strict order can lower work-conserving throughput and inflate p99 latency under load. When thread A unlocks and wakes thread B, thread B does not magically teleport onto a CPU. The kernel moves thread B from a sleep or wait queue into a runnable queue, subject to load balancing, core affinity, preemption ticks, and cgroup or runqueue contention. While thread B waits to be dispatched, a hardware core may sit idle or run lower-priority work, or thread A may be preempted right after signaling—leaving the critical section unentered even though threads are queued behind it.

### What Actually Moves, Contends, and Stalls During a Wakeup Relay

Every mechanism claim in concurrency comes down to physical state changes across cores, caches, and runqueues. When a fair lock relays a wakeup instead of letting a hot thread barge in, three concrete physical processes degrade execution:

* **Cache-line invalidation and cross-core traffic:** Releasing a ticket or MCS/CLH queue node mutates a shared memory word or pointer owned by another core's cache hierarchy. That store triggers cache-coherency invalidations across the interconnect (such as MESI/MOESI state transitions), forcing the waking waiter's core to fetch fresh cache lines from remote caches or main memory rather than reusing hot local data.
* **Runqueue insertion and dispatch delay:** Waking a parked thread transitions its task state from blocked/sleeping to runnable and enqueues it on a target CPU's runqueue. If that CPU is busy running another task, masked by affinity, or lagging in load balancing, the waking thread sits idle in the runqueue until a scheduling decision occurs—turning a nanosecond lock release into microseconds or milliseconds of dispatch latency.
* **Preemption mid-handoff and convoy buildup:** When a lock holder wakes the next waiter and gets preempted—or when the woken thread gets preempted immediately upon acquiring the lock—downstream waiters pile up behind a stalled critical section. Once a convoy forms, threads repeatedly wake, hit an occupied or contended lock, sleep again, and burn cycles in context switches instead of advancing application work.

### Causal Chain: From Strict Ordering to Scheduler Convoying

A convoy rarely starts from a single slow critical section. It builds through a tight causal loop:

**Strict FIFO/ticket handoff** → **explicit wakeup of a sleeping waiter instead of hot-thread reuse** → **cross-core wakeup signaling plus runnable-queue wait before the woken thread actually executes** → **delayed entry into the critical section while other threads queue behind it** → **lock convoying, wasted core cycles, and sharp tail-latency spikes**.

Notice the edge case where this hits hardest: partial or asymmetric load. If ten threads hammer a fair lock across sixteen cores, a barging lock lets whichever core already holds the hot cache line and active time slice push work through back-to-back. A strict relay lock forces handoffs to threads that may be parked on busy runqueues or sleeping off-CPU. Even a brief stall on one woken waiter blocks every younger waiter behind it—even if those younger waiters are sitting on idle cores ready to run immediately.

### Comparing Lock Strategies Under Contention

Choosing a lock design is a trade-off between deterministic ordering and physical execution efficiency. The comparison below evaluates the three common patterns I see in high-contention services:

* **Barging (unfair) spin/mutex locks:** Highest throughput and lowest handoff latency under moderate-to-high contention because active threads on hot cores acquire the lock directly without waiting for a woken thread to traverse the scheduler. The failure mode is starvation of unlucky threads under sustained, lopsided contention, which can stretch outlier wait times if load never lets up.
* **Strict FIFO / ticket locks with wakeup relay:** Strongest fairness guarantee—threads acquire in arrival or ticket order—but lowest peak throughput under bursty or uneven load. Because ownership depends on waking and scheduling specific waiters, any single delayed or preempted waiter stalls the queue and triggers convoying.
* **Controlled / bounded barging (phase-fair or hybrid locks):** Allows limited barging for a bounded window or retry count before enforcing FIFO ordering. This preserves hot-core throughput and suppresses convoy formation while capping worst-case starvation. It stops working well when service-level agreements demand strict, unyielding FIFO order regardless of throughput cost, or when critical sections have wide, unpredictable execution durations that still create bursts behind a single long holder.

### Typical Choice Errors and How They Fail

Engineers routinely misdiagnose lock contention because fairness looks clean on paper and hides scheduler mechanics in benchmarks:

* **Equating lock fairness with request fairness:** Teams adopt a strict FIFO lock to make request handling "fair," forgetting that thread scheduling, I/O queues, and async task executors already reorder work upstream and downstream. The mechanism of failure is paying a heavy wakeup-relay penalty at the lock layer while end-to-end request ordering remains non-deterministic anyway.
* **Benchmarking only at low contention or uniform thread speeds:** Under light load or synthetic uniform loops, wakeup latency looks negligible because runqueues are nearly empty. Under real production bursts—where background work, interrupts, or GC/runtime pauses preempt threads mid-handoff—small per-wakeup delays compound into a full convoy.
* **Using heavy fair locks around tiny in-memory mutations:** Holding a wakeup-relaying lock around a few pointer or counter updates forces threads to sleep and wake through the scheduler for nanoseconds of work. The context-switch and cache-coherency cost dwarfs the critical section itself.

### Rule for Choosing a Lock Strategy

**If** your workload prioritizes throughput, low median/tail latency under contention, and short critical sections, and can tolerate bounded starvation → **use** a barging lock or a bounded-barging hybrid rather than a strict wakeup-relaying FIFO lock. **If** strict ordering is a hard correctness or contractual requirement and contention is low or critical sections are long enough to amortize scheduling overhead → **use** a fair lock, while keeping critical sections minimal and avoiding unnecessary preemption inside them.

## 2. Five High-Stakes Production Scenarios: From Tail-Latency Spikes to Priority Inversion

Relaying a lock wakeup to a specific FIFO or ticket waiter sounds clean on paper, yet under real production load it hands control of critical-section entry to the OS scheduler and interconnect fabric. When a thread releases a fair lock and signals the next waiter, that waiter must transition from sleeping or parked state to runnable, land on a core runqueue, and acquire cache ownership before doing a single instruction of work. If that target thread is preempted, sitting behind a heavy batch task, or pinned across an interconnect hop, the critical section sits empty while younger waiters pile up behind a blocked queue head.

Below are five production environments where fair wakeup relaying turns small scheduling or coherence delays into severe operational failures.

* **High-Frequency Trading Engines (Tail-Latency Spikes and Convoying):** Order-book matching and risk-check threads contend on shared instrument state. When a strict FIFO lock hands ownership to a sleeping or descheduled waiter rather than letting an active thread with hot L1/L2 cache lines reuse the lock, the waking core invalidates the shared cache line across the coherence fabric and posts an inter-processor interrupt or runqueue wakeup. If the target thread was preempted by a kernel housekeeping tick or softirq right before handoff, the critical section stays unentered while ten downstream order threads queue behind it. Impact: mid-handoff preemption of the designated waiter -> internal process: critical section remains unentered while runnable queue wait accumulates and cache lines bounce -> observable effect: p99 and p99.9 tick-to-trade latency jumps from sub-microsecond levels into tens or hundreds of microseconds during market bursts.
* **Real-Time UI and Audio Threads (Deadline Misses and Priority Inversion):** An audio render callback or UI frame compositor runs under strict deadline budgets while sharing state with lower-priority background workers. Under a fair wakeup-relay lock, a low-priority worker holding the ticket can be preempted mid-critical-section by an unthrottled background thread, or a high-priority audio thread waking a sleeping waiter triggers runqueue placement contention on a busy core. Worse, if a low-priority thread sits ahead of a high-priority thread in a strict FIFO queue, priority inversion forms directly inside the lock's arrival order. Impact: low-priority waiter precedes high-priority thread in FIFO queue and suffers CPU preemption -> internal process: runnable queue starvation delays lock handoff and critical-section completion -> observable effect: audio buffer underruns (clicks/dropouts) and dropped UI frames even when total CPU utilization appears moderate.
* **Multi-Tenant Database Pools (Connection Convoying and Throughput Collapse):** Hundreds of tenant worker threads share buffer-pool latches, lock-manager buckets, or connection-pool semaphores. With strict wakeup relaying, unlocking a latch wakes a specific tenant thread that may be throttled by a container CPU quota, delayed by cgroup runqueue contention, or running on a core currently servicing I/O completion interrupts. While that single thread waits to be dispatched onto a core, other tenant threads ready to run right now cannot barge in. Impact: cgroup throttling or runqueue contention delays the woken waiter's dispatch -> internal process: latch stays unacquired while active threads sleep-wake cycle or spin-park repeatedly -> observable effect: lock convoying across tenants, elevated context-switch rates, and a sharp drop in queries per second despite idle or underutilized capacity elsewhere.
* **NUMA-Node Hardware Contention (Interconnect Traffic and Cache-Line Bouncing):** Across a dual- or quad-socket NUMA server, threads on Node 0 and Node 1 contend on a shared lock word or MCS/CLH queue node. Relaying a wakeup from a thread on Node 0 to a waiter whose stack or queue node resides on Node 1 forces cross-socket UPI/Infinity Fabric coherence traffic, invalidating MESI/MOESI cache lines and pulling modified state across sockets. If the waking thread is descheduled right after mutating the handoff state, remote cores stall waiting on coherence ownership and remote memory/cache reads. Impact: cross-socket wakeup relay and mid-handoff descheduling -> internal process: cache-line state transitions degrade from local L1/L2 hits to remote socket interconnect fetches -> observable effect: severe scaling collapse across NUMA nodes, higher interconnect utilization, and erratic tail latency under asymmetric core counts (such as 10 active threads spread over 16 cores).
* **Distributed RDMA Lock Queues (Network Round-Trip Amplification):** Distributed lock managers or replicated state machines coordinating leases over RDMA use ordered queues to grant exclusive access across nodes. When a holder releases a fair lock and relays a wakeup message or remote write to the next queued node over the fabric, network jitter, NIC queue depth, or receiver-side core scheduling delay stalls the next holder before it can read/write its protected state. Impact: remote wakeup relay encounters NIC/fabric queue delay or receiver CPU scheduling lag -> internal process: lease handoff stalls in transit while subsequent nodes wait on ordered queue progression -> observable effect: multi-millisecond tail-latency spikes and lease-expiry churn that look like network partitions during traffic bursts.

## Decision Dominance: Choosing the Right Lock Handoff Strategy

In high-contention systems, **controlled (bounded) barging**—also known as phase-fair or bounded-retry barging—is the optimal general-purpose choice over both pure barging and strict wakeup-relaying FIFO locks. It lets an active thread on a hot core acquire the lock directly if it already holds warm cache lines and a running time slice, avoiding wakeup relays and context switches on short critical sections, while capping how many times a waiter can be bypassed before switching to ordered handoff.

Bounded barging stops working when a system has a hard correctness or contractual requirement for strict arrival order regardless of throughput, or when critical-section durations vary wildly and create large bursts behind a long-running holder. Under those conditions, a strict fair lock with minimal critical sections and no blocking or preemption inside the lock is necessary, even at the cost of lower peak throughput.

Engineers repeatedly make three selection errors: (1) assuming a strict FIFO lock guarantees end-to-end request fairness when upstream queues, I/O schedulers, and async executors already reorder requests; (2) benchmarking only at low contention or uniform thread speeds where empty runqueues hide wakeup latency; and (3) placing wakeup-relaying locks around tiny nanosecond counter or pointer updates where scheduler wakeups cost orders of magnitude more than the work itself.

**Decision rule:** If the workload needs high throughput, low median and p99 latency under contention, and short critical sections while tolerating bounded starvation -> use a bounded-barging (or barging) lock rather than a strict wakeup-relaying FIFO lock; if strict ordering is a mandatory correctness rule and contention is light or critical sections are long enough to amortize wakeup overhead -> use a fair lock, keep critical sections minimal, and prevent preemption inside them.

|  |  |  |  |
| --- | --- | --- | --- |
| **Strategy** | **Throughput & Latency** | **Primary Failure Mode** | **Operational Limits** |
| Barging (unfair) lock | Highest throughput; lowest handoff latency via hot-core direct acquisition | Unbounded starvation of unlucky threads under sustained lopsided load | Fails when strict ordering is required or starvation cannot be tolerated |
| Strict FIFO / ticket with wakeup relay | Strongest arrival fairness; lowest throughput under bursty or uneven load | Single delayed or preempted waiter stalls queue and triggers convoying | High overhead under uneven load, preemption, or tiny critical sections |
| Bounded barging (hybrid / phase-fair) | High hot-core throughput with controlled tail latency and capped wait | Degrades under strict FIFO SLAs or wide, unpredictable critical-section times | Less effective where hard ordering SLAs or long variable holds dominate |

## 3. When Concurrency Guarantees Collide with SLAs: Operational and Contractual Disputes

A strict FIFO lock promises arrival order at the lock object, not timely execution on a CPU core. When a fair lock relays wakeup explicitly to the next queued thread, that waiter still has to transition from parked or sleeping to runnable, wait in a core runqueue, and pull warm cache lines across the interconnect before touching the critical section. If that designated thread sits behind a cgroup CPU quota cap, gets preempted by an interrupt or housekeeping tick, or is pinned to a congested NUMA node, the lock sits idle while younger threads wait behind it. Logical fairness turns into a physical stall, and a queue-level guarantee becomes a tail-latency breach.

### How Logical Lock Fairness Breaks Under Physical Scheduling

In a relay-based fair lock, releasing the lock hands ownership to a specific waiting thread rather than letting whichever active core is already running execute next. That physical handoff has a concrete chain of failure:

* **Runqueue and cgroup throttling stalls:** When a fair lock wakes a parked thread on a multi-tenant host, the kernel scheduler places that task onto a runqueue subject to CFS or EEVDF dispatch latency and container cgroup bandwidth limits. If the target thread's cgroup is throttled or its core runqueue is saturated, the thread cannot run even though other cores have spare cycles. The critical section stays unentered, and every queued thread behind the head waiter pays the full stall duration.
* **Cache-coherency and cross-socket latency:** A thread executing back-to-back on the same core keeps protected data hot in local L1 and L2 caches. Forcing a wakeup relay to a thread on another core or another NUMA socket triggers cache-line invalidation and remote memory or interconnect reads over UPI or Infinity Fabric. If the waker is preempted or delayed mid-handoff, coherence ownership stalls and tail latency jumps from microseconds to milliseconds.
* **Priority inversion and convoying:** Strict arrival order ignores thread priority and deadline urgency. A low-priority or noisy-neighbor thread holding the lock—or sitting at the front of the relay queue—can be preempted mid-critical-section, freezing lock release while high-priority or latency-sensitive requests pile up behind it.

This gap creates real friction in production. Platform and infrastructure teams often treat lock fairness as a synonym for request fairness, while product or latency-sensitive teams measure p99 and p99.9 service-level objectives (SLOs) and contractual SLAs. A lock can satisfy every ordering invariant on paper and still blow past a millisecond SLA because physical scheduling and hardware contention broke the handoff chain.

### SLA Breaches and Vendor Liability Disputes

When a tail-latency breach hits an external SLA or an internal runtime contract, disputes usually center on where the delay actually occurred:

* **Runtime/library vs. OS and cloud scheduler:** A concurrency library or database engine may claim its fair lock prevents starvation and guarantees bounded queue hops, while the host OS or container runtime argues that cgroup throttling, noisy neighbors, or kernel preemption delayed the woken thread. Without tracing wakeup-to-run latency separately from lock-acquisition wait time, teams argue over symptoms instead of isolating the stall.
* **Lock fairness vs. end-to-end request fairness:** Even if a lock grants access in exact FIFO order, upstream request queues, network/IO buffers, and async task schedulers reorder work before and after the lock. Counting on lock FIFO order to enforce end-to-end SLA fairness fails whenever upstream or downstream queues introduce variable delay.
* **Internal throughput vs. determinism clashes:** Engineers optimizing for strict ordering and zero starvation under bursty load often accept lower peak throughput. When bursts hit, queue depth grows, wakeup relays stack up, and on-call teams face simultaneous complaints about dropped throughput and p99.9 spikes.

|  |  |  |  |
| --- | --- | --- | --- |
| **Lock Strategy** | **Throughput & Latency Behavior** | **Primary Failure Mechanism** | **Operational Limits** |
| Barging (unfair) lock | Highest throughput and lowest handoff latency under contention via hot-core direct acquisition without scheduler wakeup overhead. | Sustained, lopsided contention lets active threads repeatedly re-acquire while unlucky threads starve and stretch outlier waits. | Fails when strict ordering or bounded starvation is required by correctness or SLA terms. |
| Strict FIFO / ticket with wakeup relay | Strongest arrival order at the lock, but lowest peak throughput under bursty or uneven load due to explicit wakeup and scheduling dependencies. | A single delayed, throttled, or preempted waiter stalls the queue head and triggers convoying behind a blocked thread. | Degrades sharply under preemption, cgroup throttling, cross-NUMA relays, or tiny critical sections. |
| Bounded barging (hybrid / phase-fair) | Preserves hot-core throughput and low median/tail latency while capping bypasses to limit starvation and convoys. | Breaks down under hard strict-FIFO SLAs or wide, unpredictable critical-section hold times that build large queues behind long holders. | Not suitable where contractual ordering is mandatory or hold durations swing widely. |

### Decision Rule and Where Selection Goes Wrong

For most high-contention, short-critical-section workloads, **bounded barging (controlled/phase-fair locking)** is the optimal choice. Allowing active threads with warm caches to acquire the lock directly—up to a fixed retry or barging bound before enforcing ordered handoff—captures hot-core throughput without letting a single delayed waiter stall the entire queue.

Bounded barging stops working when a system has a hard correctness or contractual requirement for strict arrival order, or when wide, unpredictable critical-section durations create long queues behind slow holders. In those cases, a fair lock is warranted only if critical sections stay small and free of blocking or avoidable preemption.

Three selection mistakes repeatedly cause SLA and bottleneck trouble in practice:

* **Equating lock fairness with request fairness:** Paying wakeup-relay overhead for strict lock order while upstream queues, I/O schedulers, or async executors reorder requests anyway.
* **Benchmarking only at low contention or uniform thread speeds:** Testing with empty runqueues and even thread progress hides wakeup latency that only surfaces during bursty load, cgroup throttling, or preemption.
* **Wrapping tiny in-memory updates in wakeup-relaying locks:** Using scheduler-backed wakeup relays for nanosecond pointer or counter updates makes context-switch and cache-coherency costs far larger than the work itself.

**Selection rule:** If the workload needs high throughput, low median and tail latency under contention, and short critical sections—and can tolerate bounded starvation—use a **bounded barging** lock (or a barging lock when starvation is acceptable). If strict ordering is a hard correctness or SLA requirement and contention is light or critical sections are long enough to amortize wakeup costs, use a **fair lock** with minimal, non-blocking critical sections and tight control over preemption.

## 4. Mitigating the Bottleneck: Batched Critical Sections, Hybrid Spinning, and Scheduler Fast-Tracks

When a strict fair lock hands ownership down a queue, the lock object itself stops being the main bottleneck. The real delay happens between the moment a thread releases the lock and the moment the next waiter transitions from parked to runnable, wins a core slice, and pulls the protected cache line back into its local L1 or L2 cache. Under bursty load, cgroup quota throttling, or cross-socket coherence traffic, a single delayed waiter freezes the entire chain.

To keep ordering guarantees intact without paying a scheduler round-trip on every single handoff, we have to change how work enters the critical section, how threads wait, and how the runtime talks to the scheduler.

### Batched Critical Sections (BCS)

Relaying wakeups one item at a time turns every micro-operation into a scheduling event. A thread wakes, takes a narrow critical section, drops the lock, and immediately parks again while another thread repeats the dance. Under contention, each transition forces runqueue insertion, cache-line invalidation across cores or NUMA sockets, and context-switch overhead that dwarfs the actual state change.

**Batched Critical Sections (BCS)** fix this by letting a single lock holder drain or advance a bounded batch of compatible queued work during one acquisition window instead of waking a separate thread per item. Because the holder already owns the lock and holds the protected data hot in its local cache, sequential updates stay inside L1/L2 rather than bouncing across coherence interconnects (UPI or Infinity Fabric) between separate wakeups.

* **Mechanism of gain:** One lock acquisition and release amortizes wakeup and coherence cost across *N* operations; the protected memory stays warm in the holder's local cache instead of being invalidated and fetched remotely for each single-item handoff.
* **Failure and limit mechanism:** If a batch grows unbounded, head-of-line delay spikes for later arrivals and latency-sensitive tasks sit behind bulk work; if work inside the batch blocks on I/O or gets preempted by the kernel, the batch stalls all queued operations at once.
* **Decision rule:** If critical sections are short, operations are composable or queue-draining, and per-wakeup overhead exceeds work time -> use Batched Critical Sections with a hard batch-size and time cap; if operations require strict per-item external sequencing or risk blocking inside the section -> do not batch across blocking boundaries.

### Adaptive Two-Phase Spinning

Parking a thread immediately on lock contention trades CPU cycles for a sleep-wake round-trip; spinning blindly burns core cycles and saturates interconnect bandwidth when the holder is delayed or preempted. Neither extreme holds up when critical-section hold times fluctuate.

**Adaptive two-phase spinning** pairs a short, bounded spin phase—using pause instructions and backoff to avoid hammering shared cache lines—with a fallback to parking once the holder fails to release within a measured window. By tuning the spin budget against observed holder behavior rather than a fixed guess, a waiter can catch a fast release on a warm core without burning whole time slices waiting on a preempted or cgroup-throttled thread.

* **Mechanism of gain:** Short spin windows catch rapid releases before a context switch occurs, keeping the waiter's execution context ready and avoiding runqueue re-insertion latency when the holder is actively running.
* **Failure and limit mechanism:** When the lock holder is preempted mid-critical-section, hits a cgroup CPU quota cap, or sits on a remote NUMA node with stalled coherence ownership, spinning wastes CPU cycles until the spin cap expires—and on oversubscribed cores, spinning threads steal cycles from the very thread needed to finish the critical section.
* **Decision rule:** If contention is moderate, critical sections are brief, and cores are not heavily oversubscribed -> use adaptive two-phase spinning capped below a context-switch cost threshold; if threads are frequently preempted, cgroup-throttled, or running on heavily oversubscribed cores -> bias toward earlier parking instead of prolonged spinning.

### Priority-Aware Wakeup Delegation and Bounded Barging

Strict FIFO lock queues enforce arrival order at the lock object, not urgency on the CPU. A low-priority thread holding the lock—or sitting at the queue head—can be preempted mid-section, leaving high-priority or deadline-sensitive threads starved behind a lock that no runnable thread can enter. Likewise, barring active threads from barging forces hot cores to sit idle while queued threads wait on runqueues or cross-NUMA fetches.

Combining **bounded barging** (controlled or phase-fair bypasses capped before enforcing ordered handoff) with **priority-aware wakeup delegation** addresses both sides of that tension. Bounded barging lets an already-running thread with warm local caches take short critical sections up to a strict bypass limit, while priority-aware delegation routes wakeups or ownership boosts toward urgent waiters rather than letting low-priority holders stall high-priority progress.

* **Mechanism of gain:** Capped barging preserves high throughput on warm cores while bounding worst-case starvation; elevating or prioritizing urgent handoffs shortens the path from lock release to execution for time-critical work.
* **Failure and limit mechanism:** If bypass caps are set too high or omitted, low-priority or unlucky threads starve under lopsided load; if priority delegation is applied blindly without accounting for lock-holder preemption or cross-socket delays, priority inversion still occurs whenever a preempted holder blocks the resource.
* **Decision rule:** If you need high throughput, low median and p99 latency, and short critical sections with bounded starvation tolerance -> choose bounded barging (with priority-aware handling where urgency matters); if hard contractual SLAs mandate strict arrival order with light contention or long, non-blocking, preemption-protected critical sections -> use a fair lock.

### Comparing Handoff Strategies and Avoiding Selection Errors

In real systems, **bounded barging** (paired with batching or priority-aware delegation where appropriate) is the strongest general-purpose choice for high-contention, short-critical-section workloads because it captures warm-core cache locality and avoids single-waiter queue stalls while capping starvation. Pure unfair barging wins only when starvation is acceptable and raw throughput is the sole goal; strict FIFO wakeup-relay locks fit only when arrival order is a hard correctness or SLA requirement and wakeup costs are amortized without preemption or throttling stalls.

Bounded barging stops working when a system has hard ordering SLAs that forbid any bypasses, or when wide, unpredictable hold times build deep queues behind slow holders. Even then, teams repeatedly hit preventable failures through three selection errors:

* **Mistaking lock FIFO for end-to-end fairness:** Upstream queues, network/I/O buffers, and async executors reorder requests before and after the lock anyway, so paying wakeup-relay overhead at the lock buys an illusion of fairness while hurting throughput.
* **Benchmarking only at low contention:** Testing on lightly loaded machines with empty runqueues hides cgroup throttling, runqueue delays, and preemption stalls that only surface under bursty or multi-tenant load.
* **Wrapping nanosecond operations in scheduler-backed locks:** Putting tiny counter or pointer updates behind wakeup-relaying locks lets context-switch and cache-coherency overhead exceed the work itself; separate wakeup-to-run time from lock-wait time in traces so you blame the real bottleneck.
