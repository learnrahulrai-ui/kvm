# KVM Repository — Inside-Out Investigation and Learning Plan

**Date:** 2026-11-24  
**Repository:** learnrahulrai-ui/kvm  
**Branch inspected:** main  
**Inspected commit:** 32198a0ade443b1b6c037a3a52fbc472abab801e  
**Scope:** Planning, source investigation, teaching and evidence collection only. No implementation is authorized by this plan.

---

## 1. Purpose

The repository needs an inside-out investigation, not an implementation pass.

The central task is to establish why each operation exists, what state it changes, who owns that state, what must happen next, and what would prove the operation incorrect.

The investigation starts in the middle of the work, follows dependencies toward the end, then traces those dependencies backward toward the beginning.

The order for the 60-question bank is:

Q11 → Q20 → Q21 → Q60 → Q10 → Q01.

This is a learning and investigation order. It is not the original file order.

The repository contains several distinct kinds of work:

- 22 university assignment workspaces.
- 28 historical Linux, KVM and QEMU bug investigations.
- Three active research investigations and one excluded investigation.
- A VM, KSM and scheduling laboratory.
- A 60-question interview reasoning bank.
- Cumulative research and evidence documents.

These must not be treated as one large KVM exercise.

The main causal chain to investigate is:

Guest operation  
↓  
Guest state changes  
↓  
KVM observes or intercepts the change  
↓  
Host memory or CPU state changes  
↓  
QEMU or a device processes the request  
↓  
Storage or another service completes it  
↓  
The guest receives a result  
↓  
The guest makes further progress

At every arrow, ask:

- Is the state still valid?
- Who owns it?
- Who can change it concurrently?
- Has the previous participant completed its obligation?
- Can the next participant make progress?
- What observation would prove that the transition was correct?

Do not implement a function merely because its name sounds appropriate.

## 2. Repository inspection findings

The inspected tree contained 657 entries and was not truncated. It contained 22 numbered assignment directories, 28 numbered bug directories, three active research directories, one excluded research directory and the Waldspurger laboratory.

### 2.1 Assignment task mapping is missing

The CHALLENGES.md and FILL_BLANKS.txt files do not define the same ten operations.

An exact function-name comparison found:

- 21 of 22 assignment folders had zero exact function-name matches.
- The MLFQ folder had one exact match out of ten.

This does not prove that the worksheets are unrelated to their assignments. It proves that the decomposition is not documented by exact task-to-function mapping.

Example:

The UNC VMM challenge asks for EPT creation, GPA mapping, VMX guest state, guest launch, guest resume, exit decoding, hypercall dispatch and memory isolation.

Its numerical worksheet instead asks for bit checks, alignment, permission changes, service selection and payload copying.

These might be useful building blocks. The missing relationship is:

Official task → worksheet operation → source function → state change → original test.

The same question applies to the MIT COW, mmap and superpage exercises, Pintos, the pager, the profiler and the KVM exercises.

### 2.2 Repeated assignment code

The tree contains 22 fixture_reader.c files with identical content.

It contains 22 logic_drill.c files but only 15 distinct contents.

Some identical groups are:

- WISC lottery, IIT CS450 lottery and HWS lottery.
- UCR lottery/stride and UCR syscall exercises.
- Georgia Tech VM coordinator and IITB libvirt PA2.
- IITB KVM PA1, IITB KVM A3 and Biswas KVM.
- UNC VMM and UT JOS hypervisor.

Shared code can be useful. The plan must establish whether each repeated exercise still tests the correct original assignment requirement.

### 2.3 Assignment CI script needs investigation

The current main version of assignments/check_all_debug.sh was fetched as a 144-line file. Its fetched content contains an incomplete test block, a broken quoted expression and duplicated trailing script content.

The earlier measured version at commit 35155f3 had 77 lines.

Commit e2d540f introduced the incomplete block and duplicated content. The later inspected main commit did not contain a correction to this file.

The assignment-debug-build workflow invokes this script. Therefore, an earlier 22/22 build measurement does not establish that the current main branch passes the same workflow.

This is an evidence problem before it is an implementation problem.

Questions:

- What exact script does the workflow execute?
- Which commit produced the previous successful measurement?
- Does the current script parse?
- Does it execute all 20 cases per folder?
- Does it distinguish blank, pass and fail?
- Does it return a nonzero result for a failed case?
- Does it execute a real assignment test, or only a numerical fixture?
- Which output proves each claim?

### 2.4 Laboratory documentation and execution scope

The laboratory README refers to a waldspurger-lab/experiments directory. That directory is absent from the inspected tree.

The current laboratory contains four C programs:

- idle_tax.c: arithmetic calculator.
- scheduler.c: userspace scheduling simulation.
- mrc.c: exact small-trace LRU baseline plus a fixed-rate sampling approximation.
- ksm_demo.c: mergeable anonymous memory and copy-on-write demonstration.

The QMP tests use a simulated QMP server. They do not prove that a real guest boots or that a real KVM migration succeeds.

Additional script questions:

- run_ksm_pair.sh ignores errors from the observation script.
- observe_ksm.sh reads host-wide counters, not counters uniquely attributable to the two test processes.
- stop_pair.sh requests QMP shutdown but does not establish that both processes have exited.
- launch_pair.sh requires 4 GiB MemAvailable and does not automatically clean up the first guest if starting the second fails.

These are experimental-control questions. They must be resolved before trusting laboratory measurements.

### 2.5 Historical bugs are not reproduced

The 28 recorded bug cases state LOCAL REPRODUCED: NO_REPRO_RUN.

A source investigation, a numerical model, a successful compilation and a real bug reproduction are different results.

The research C programs also have important limits:

- The futex PI2 workload did not run with the required real-time scheduling privileges.
- The virtio-net RX workload used TCP loopback, not virtio-net.
- The BPF workload performed getpgid calls, but did not attach the relevant BPF program or measure recursion misses.

A standalone workload cannot substitute for the actual kernel path.

## 3. The 60-question investigation

The question bank contains reconstructed questions and additional hypothetical questions. Its caveats say that the 20 reconstructed questions are not claimed to reproduce the user's original wording and that the additional hypothetical questions are not a prediction of a particular interviewer's list.

The question bank is a reasoning exercise, not evidence of interview content.

### Q11 — Balloon pressure causes storage latency

Trace what happens after a guest loses clean file-cache pages.

Questions:

- Which guest pages were actually discarded?
- Were they clean or dirty?
- Did the later read reach QEMU?
- Did it reach the storage-controller VM?
- Could another cache satisfy the request?
- How many new reads occurred per discarded page?
- Was the storage VM CPU-bound, memory-bound or storage-bound?
- Which observation proves that balloon pressure caused the latency rather than merely occurring at the same time?
- What changes if the guest never reads those pages again?

Deliverable: a time-ordered operation trace and a measurement plan that separates page eviction from later storage work.

### Q12 — Balloon target changed during page request

This task needs clarification before implementation.

Its title refers to a changing balloon target during a page request. Its body instead focuses on the 2010 VMware PPN_NOTNEEDED patch, the existing 16-refused-page bound and the author's description of the patch as a small optimization.

Questions:

- Who changes the target?
- Which participant has already submitted the page request?
- Can the old request complete after the target changes?
- What state identifies the old request?
- What does PPN_NOTNEEDED mean in the original source?
- Where is the 16-page limit maintained?
- What did the December 3 patch actually change?
- Why did the author describe it as a small optimization?
- Does the original report demonstrate a liveness defect at all?

Deliverable: reconstruct the original patch and review before assigning a new failure mechanism.

### Q13 — Swap when storage depends on the VM

Draw the actual dependency graph before considering a design change.

Questions:

- Does the host swap path really depend on the storage VM?
- Which process performs the write?
- Which process supplies its memory?
- Which process supplies its CPU time?
- Can the storage VM allocate memory while the host is reclaiming memory?
- Does the patent describe a bounded buffer or an unlimited buffer?
- What happens when the buffer fills?
- Can another reclaim mechanism complete without the storage VM?
- Is there a circular wait, or only increasing queue latency?
- What evidence distinguishes the two?

A patent is evidence of a described design. It is not evidence of a deployed CVM deadlock.

### Q14 — Charge storage VM CPU to originating guest

Trace request identity across execution contexts.

Questions:

- Where does the request first acquire an identity?
- Does that identity survive batching?
- Does it survive a context switch?
- Who executes the storage operation?
- Who executes the completion callback?
- Who executes the network softirq?
- Can one operation be charged twice?
- Can one operation serve multiple guests?
- What happens when a worker performs common work for several requests?
- Is the resource entitlement CPU time, completed I/O or end-to-end work?

Deliverable: a proposed accounting boundary and cases where exact attribution is ambiguous.

### Q15 — Estimate miss-ratio curves without all cache sizes

Connect the cache model to real storage cost.

Questions:

- What is one block identity?
- What is one reference?
- Which references belong to the same block?
- What is the reuse distance between two accesses?
- Does the sample select block identities or individual references?
- What does R=0.001 mean?
- Does every reference to a selected identity remain selected?
- How does sampled distance become estimated distance?
- What is the approximation error?
- What does the paper report: mean error, median error, worst error or a mathematical bound?
- Does a lower miss ratio imply lower application latency?
- What additional service-time and queue measurements are needed?

The local mrc.c is not a complete SHARDS implementation. Keep its fixed-rate sampling and exact small-trace LRU baseline separate from the paper's adaptive bounded-sample algorithm.

### Q16 — Concurrent boot overcommit

The supplied values describe different kinds of accounting.

Questions:

- When was each VM's memory configured?
- When did each guest touch its pages?
- When did balloon drivers start?
- When were zero pages shared?
- When did paging occur?
- Are the 325 MB and 35 MB values current quantities or events accumulated over an interval?
- Does the 160 MB overhead belong to the same time snapshot?
- Which pages were resident at the same instant?
- Can all these values be placed in one ledger without double counting?

Deliverable: a timestamped accounting table. Do not infer residual memory by subtracting measurements from different times.

### Q17 — Migration expands pages shared at the source

Distinguish equal contents from shared physical ownership.

Questions:

- How many guest pages exist?
- How many source host frames back them?
- Which guest mappings share a frame?
- What happens to the sharing relationship during migration?
- Does the destination receive the original PFN identity or only page contents?
- Can the destination reconstruct the sharing relationship?
- What happens when one guest writes after migration?
- What capacity must the destination reserve before migration starts?

Track source sharing and destination sharing separately.

### Q18 — Durability during storage locality change

Follow an acknowledged write through migration.

Questions:

- Which layer issued the ACK?
- What did that ACK promise?
- Was the data in guest memory, host memory, controller cache or persistent storage?
- Was a replica involved?
- Which copy was authoritative before migration?
- Which copy becomes authoritative afterward?
- What happens if the source fails after the ACK but before the destination completes the transition?
- Does moving guest RAM move durable data?
- Does the new storage path preserve the same failure guarantee?

Distinguish guest memory state from persistent storage state.

### Q19 — Upgrade without full guest evacuation

Compare QEMU CPR modes separately.

Questions:

- Does the QEMU process continue running?
- Does it execute a new binary?
- Does the guest stop?
- Does host RAM retain the same backing?
- Does the new process map that RAM at the same address?
- What happens to device file descriptors?
- What happens to VFIO state?
- What happens to interrupts and DMA?
- Does a host kernel reboot occur?
- Which state is preserved by the documented mode?
- Which state is not covered?

Do not treat QEMU process replacement and host kernel replacement as the same operation.

### Q20 — Full cooperation versus transparent reclaim

Balloon inflation, free-page reporting, KSM, activity sampling and host swapping do not have the same ownership rules.

Questions:

- Who identifies a candidate page?
- Who confirms that it can be reused?
- Can the guest reuse it after reporting it?
- Does the host need an acknowledgment?
- Does the guest need a driver?
- Can a guest report be dishonest?
- Does the host still own the backing page?
- Can a page be reclaimed without losing data?
- What is the difference between a temporary free-page report and an inflated balloon page?

Read the virtio specification's descriptor acknowledgment and PAGE_POISON rules directly.

### Q21 — Admission control with RAM and swap promises

Separate configured maximum, minimum reservation, host overhead and swap reservation.

Questions:

- What is reserved at VM creation?
- What is reserved only when memory is touched?
- Can two VMs both consume their maximum at the same time?
- Does the swap promise include metadata and overhead?
- What happens when swap capacity exists but swap bandwidth is insufficient?
- What happens when RAM is free but the critical storage-service reserve is not?
- Which independent admission conditions must pass?

### Q22 — Why the 6/4/2/1 states need hysteresis

Build the state machine before choosing thresholds.

Questions:

- Which event enters a state?
- Which event leaves it?
- Are entry and exit thresholds different?
- What happens at 4.1 GiB, 3.9 GiB and 4.1 GiB?
- How many transitions occur?
- How much reclaim work is triggered?
- How long does it take to complete?
- Can delayed measurements cause repeated transitions?
- What is the cost of oscillation?

### Q23 — Who loses one page with idle tax?

Connect the published formula to an actual candidate-selection decision.

Questions:

- Which VM owns each share?
- Which pages are allocated?
- How is activity measured?
- What does the tax change?
- Does the score select a VM or an individual page?
- What happens when the activity estimate changes?
- Does a reservation override the ranking?
- What happens when both VMs have equal scores?

Keep the formula, activity measurement and actual reclaim decision separate.

### Q24 — Sample-period attack on working-set estimate

Separate randomness in page selection from randomness in sampling time.

Questions:

- Are page addresses selected randomly?
- Are sampling times random?
- Can workload activity follow a periodic pattern?
- Can the workload predict the sample period?
- What happens when a page is hot only between samples?
- What happens when a page is cold during the sample but hot immediately afterward?
- How does the estimator respond to a phase change?
- What evidence establishes that the sample is representative?

### Q25 — Admission success yet runaway swap

Distinguish reserved capacity from service capacity.

Questions:

- How many bytes can be stored?
- How many bytes can be written per second?
- How many bytes become dirty per second?
- How many bytes must be read back?
- What happens when guest writes exceed effective swap service?
- Can the guest continue making progress?
- Does the admission guarantee promise capacity, latency or both?

### Q26 — One balloon page that guest touches anyway

Trace ownership of the guest page and the released host frame.

Questions:

- Who marked the page as ballooned?
- What did the guest promise?
- Did the host release the backing frame?
- What happens when the guest accesses the address again?
- Does the protocol permit that access?
- Is the observed event a protocol violation, a recovery path or actual data corruption?
- What state must be restored?
- Which source path handles the access?

### Q27 — Free-page reporting versus inflation

Trace the virtio specification.

Questions:

- What descriptor does the guest submit?
- What does the device acknowledge?
- When may the guest reuse the reported page?
- What happens before acknowledgment?
- What happens after acknowledgment?
- What does PAGE_POISON change?
- Does free-page reporting require a deflation queue?
- How does this differ from balloon inflation?

The guest's ability to reuse a page is separate from the host's ability to discard its old contents.

### Q28 — Sampling active data via DMA

Separate CPU accesses from device accesses.

Questions:

- Which address does the CPU use?
- Which address does the device use?
- Which IOMMU mapping connects the device address to host memory?
- Can the device write without the CPU touching the page?
- Which counters detect CPU access?
- Which counters detect DMA?
- What must happen before the backing frame can be reused?
- Does a CPU TLB invalidation affect an outstanding device write?

### Q29 — Buffered frontswap with a bounded deadline

Model buffer occupancy and completion.

Questions:

- Who inserts each page?
- Who drains the buffer?
- How fast can pages arrive?
- How fast can the alternative reclaim mechanism work?
- What happens at the buffer limit?
- Is there a timeout?
- Does fallback storage use the same critical resource?
- Who gets priority when several guests need space?
- Which measurement determines whether the buffer is large enough?

### Q30 — Host reclaims CVM memory while I/O waits

Identify the minimum resources needed for the storage path to finish.

Questions:

- Which CVM pages are required for the current request?
- Which pages can be reclaimed safely?
- Which memory is reserved?
- Can the CVM receive CPU time?
- Can its network queue progress?
- Can its storage queue complete?
- What happens when demand exceeds free memory plus safe reclaim?
- Why would protecting every CVM page be unnecessarily broad?

### Q31 — KVM dirty ring is readable but incomplete

Distinguish userspace-visible records from all writes that have occurred.

Questions:

- Who writes the dirty ring?
- Who consumes it?
- Can hardware hold dirty records elsewhere?
- What operation synchronizes the vCPU?
- Can userspace read before that synchronization?
- What does ring fullness mean?
- How is completeness established before migration?

### Q32 — Dirty-ring capacity and loss of progress

Examine producer and consumer progress.

Questions:

- Who fills the ring?
- Who resets entries?
- Can userspace rewrite entries while the kernel processes them?
- Can the kernel repeatedly discover new work?
- What bounds one reset operation?
- What happens when the ring is full?
- How is progress proved under a concurrent writer?

### Q33 — Two simultaneous KVM invalidation ranges

Distinguish a conservative range representation from the actual pages changed.

Questions:

- Who adds each range?
- Who consumes the range?
- Why can the represented interval become wider?
- Does the wider interval mean every intermediate page was modified?
- What does the generation field protect?
- Which invalidation must complete before a frame is reused?

### Q34 — DMA follows freed page

Follow a device write independently from CPU translation.

Questions:

- Who owns the IOVA mapping?
- Who owns the backing PFN?
- Is the device still active?
- Are writes still in flight?
- Has the IOTLB been invalidated?
- Has the device stopped accessing the range?
- What completion event proves that the frame can be reused?

### Q35 — Pre-copy cannot converge at the write rate

Calculate distinct dirty state, not total write operations.

Questions:

- How many unique pages became dirty?
- How many were dirtied repeatedly?
- How many bytes can the network transfer?
- How many bytes remain after each round?
- Does compression change the effective transfer rate?
- When should the system stop pre-copy?
- What happens if it continues indefinitely?

### Q36 — Migration-time network budget steals application capacity

Account for all traffic sharing the link.

Questions:

- Which traffic shares the link?
- What capacity is available?
- What is reserved for the application?
- What is allowed for migration?
- What happens during bursts?
- What queue becomes congested?
- Does throttling migration improve application latency?
- How much longer does migration then take?

### Q37 — Page sharing saved memory only on source

Calculate destination capacity without assuming source sharing survives.

Questions:

- How much memory is actually shared?
- What information is sent?
- Does destination KSM run?
- Does destination use the same sharing policy?
- Can it merge pages before guest resume?
- What happens if it cannot?
- What is the required destination reserve?

### Q38 — PFN identity needed for sharing-aware migration

Trace physical identity and content separately.

Questions:

- Which guest mappings refer to PFN 900?
- Which mappings remain shared?
- Which mapping becomes private after a write?
- What identity does the migration stream preserve?
- What identity does QEMU reconstruct?
- Can equal hashes preserve the original COW relationship?
- What must happen when one page diverges?

### Q39 — Post-copy blocked on unavailable source

Find the request path that supplies a missing page.

Questions:

- Which vCPU faults?
- Who receives the fault?
- Who requests the page?
- Who sends it?
- Which locks are held?
- What happens if the source disappears?
- Can another vCPU make progress?
- Can the page request wait while holding a resource needed by the source?

### Q40 — QEMU multi-fd ordering before post-copy resume

Identify the condition that makes it safe to resume vCPUs.

Questions:

- How many channels exist?
- Which channel arrives first?
- Which channel carries the required header?
- Can page installation be asynchronous?
- Who tracks completion?
- What prevents vCPUs from accessing a page before its contents arrive?
- Which event proves all required channels are ready?

### Q41 — VFIO peer-to-peer devices during migration

Consider two devices as one interacting system.

Questions:

- Can device A write to device B?
- Can either device continue DMA after the other stops?
- Who quiesces each device?
- Who saves each state?
- Can their snapshots be taken independently?
- What happens to an in-flight peer write?
- Which ordering establishes a consistent device snapshot?

### Q42 — QEMU restart with guest memory at new addresses

Separate stable guest addresses from process-local host pointers.

Questions:

- Which memory object survives?
- Which process maps it?
- Can the new process choose a different host virtual address?
- Which structures contain raw pointers?
- Which structures contain offsets?
- How are pointers rebuilt?
- Can any pointer be used before reconstruction finishes?

### Q43 — Post-copy downtime versus total migration time

Define the measurement before comparing results.

Questions:

- When does the guest stop?
- When does it resume?
- When does the first remote page fault occur?
- How long does the guest block?
- When is migration complete?
- What does the application observe?
- Can short downtime coexist with a long tail-latency spike?

### Q44 — Migration when remote storage has a locality cost

Distinguish service time from end-to-end latency.

Questions:

- Which data moves?
- Which storage remains remote?
- Which requests become remote?
- How many misses occur?
- Are they serialized?
- Which queue is shared?
- What is the actual p99 impact?
- Does calculated service time represent application latency?

### Q45 — Live upgrade preserves CPU state but loses device queue

Inventory all state needed to resume a guest.

Questions:

- Is the instruction pointer preserved?
- Are pending descriptors preserved?
- Is the device's internal state preserved?
- Are DMA writes complete?
- Are interrupts pending?
- Who owns the queue at handoff?
- What must the new QEMU process reconstruct?
- What state is outside the guest RAM image?

### Q46 — Cache MRC and unit mismatch

Convert every reference into a consistent block identity.

Questions:

- What is the cache block size?
- What is the request size?
- Can a request cross block boundaries?
- Is the trace measured in bytes, sectors or block IDs?
- Is reuse distance counted in references or distinct blocks?
- What cache capacity does the resulting curve represent?

### Q47 — One hot block omitted from SHARDS sample

Distinguish selection probability from workload frequency.

Questions:

- How is a block selected?
- Does the hash depend on block identity?
- Can a block receive most requests and still be absent?
- How is its absence represented in the estimate?
- What does the adjusted estimator use?
- Which adversarial workload makes the estimate inaccurate?

### Q48 — Adaptive SHARDS sample set eviction

Track all structures affected by removing a sampled identity.

Questions:

- Which identity is removed?
- Which hash threshold changes?
- Which distance records become invalid?
- Which histogram counts change?
- How is the sampling ratio updated?
- Can stale records remain?
- How does the algorithm keep memory bounded?

### Q49 — SHARDS is not a universal worst-case guarantee

Interpret the paper's measurements correctly.

Questions:

- What is the sample size?
- What is the trace population?
- What is median MAE?
- What is maximum observed error?
- What is an actual theorem?
- Can an adversarial trace exceed the median error?
- What does the adjusted estimator improve?

### Q50 — Two guests share one cache and displace each other

Model a shared cache, not two isolated curves.

Questions:

- Which blocks are common?
- Which blocks are private?
- What is the access order?
- Which guest evicts the other's useful block?
- Can each guest's independent MRC predict the joint result?
- How should interference be measured?

### Q51 — Cache miss benefit versus queue contention

Separate device work saved from response time saved.

Questions:

- How many misses disappear?
- How much service time is saved?
- Which queue receives the requests?
- Does another tenant use the freed capacity?
- Does utilization fall?
- Does p99 improve?
- Can queueing dominate the simple service-time calculation?

### Q52 — Stride pairwise fairness does not scale

Establish the scope of the published fairness guarantee.

Questions:

- How many clients compete?
- Which client has 100 tickets?
- How many have one ticket?
- How are ties resolved?
- What is the guarantee for a pair?
- What is the maximum global error?
- Can pairwise fairness establish a group-wide bound?

### Q53 — Hierarchical stride fixes one metric but can hurt another

Identify the metric being optimized.

Questions:

- What does throughput error measure?
- What does response-time interval measure?
- How do scheduling levels combine?
- Can an additive error guarantee coexist with multiplicative waiting variation?
- Which client experiences the longest wait?
- What tradeoff is acceptable?

### Q54 — Dynamic tickets without pass rescaling

Identify the state that remains valid after ticket changes.

Questions:

- What was the old stride?
- What is the new stride?
- What pass value has already accumulated?
- How much of the old interval remains?
- Does retaining the old pass create an immediate allocation imbalance?
- What does the dissertation prescribe for remaining service?

### Q55 — Compensation tickets and the malicious yielder

Distinguish number of wins from actual CPU consumption.

Questions:

- How much of the quantum was used?
- When is compensation created?
- When is it removed?
- Does a client block or voluntarily yield?
- How much CPU time does it receive over the full interval?
- Does extra lottery probability create extra total CPU service?

### Q56 — Ticket transfers through nested service dependencies

Follow entitlement through a dependency chain.

Questions:

- Who owns the original tickets?
- Who blocks?
- Who performs the service?
- Can several guests donate to the same worker?
- How are donated shares combined?
- When does donation end?
- Can donation create a cycle?
- Is CVM CPU part of the same entitlement?

### Q57 — CPU scheduler's owner is not its resource principal

Distinguish the executing task from the request that caused the work.

Questions:

- Who runs the vCPU?
- Who runs the CVM worker?
- Who runs the softirq?
- Which request caused each operation?
- Can one task serve multiple tenants?
- How can common work be charged once?
- What evidence supports the accounting policy?

### Q58 — EEVDF resemblance is not code provenance

Compare algorithms without assuming historical derivation.

Questions:

- What is stride pass?
- What is an eligible virtual deadline?
- What is lag?
- Which source file implements each?
- What is shared conceptually?
- What is different in the actual selection rule?
- What source proves a direct implementation relationship?

### Q59 — COW after page sharing meets a faulting guest

Trace two possible write-protection layers.

Questions:

- Which guest PTE is writable?
- Which host backing page is shared?
- Which KSM mapping is write-protected?
- Which EPT or NPT mapping is write-protected?
- Which layer reports the fault?
- Who creates the private page?
- When does the old frame become reusable?

### Q60 — The memory tax meets guest working-set phase change

Trace an activity estimate over time.

Questions:

- What is the initial active fraction?
- What happens when every page becomes hot?
- How quickly does each estimate respond?
- What is the slow estimate?
- What is the fast estimate?
- What is the current-sample-adjusted estimate?
- Why does the policy use their maximum?
- Can one sample cause a false reclaim decision?

### Q10 — Guest, host and controller caches overlap

Determine which caches actually exist in the chosen configuration. Ask who can invalidate each cache, which cache serves a read, and what cache.direct and cache.writeback change. Do not assume cache=none removes the controller's cache.

### Q09 — I/O-bound client and proportional shares

Trace the difference between a lottery win and actual CPU consumption. Ask what happens after sleep, voluntary yield, a short quantum and compensation removal. What measurement proves the service entitlement?

### Q08 — 2 MiB translations versus 4 KiB sharing

Establish the relationship between large translations and small-page sharing candidates. Ask which layer owns the large mapping, who splits it, what becomes invalid, and which TLB or mapping updates follow. Do not add independent benefits without measuring their conflicts.

### Q07 — Guest changes argument after validation

Trace the request from guest memory into host processing. Ask whether the host copies the entire request, which vCPU can modify it, whether the host reads the original address again, and whether length and address arithmetic are checked on the same snapshot.

### Q06 — Identical contents and sharing leaks

Establish the full equality check after hashing, the sharing decision, write protection and later private copy. Ask what another tenant can infer from timing and how salting changes the sharing boundary.

### Q05 — Can 100 memory samples estimate the active fraction?

Establish the sampling population, independence assumptions, sample period and estimator. Ask whether the reported error is a confidence interval, standard error or worst-case bound. Verify the three estimates in the original ESX paper.

### Q04 — Reclaim page while translations persist

Trace host PTE, KVM secondary mapping, CPU translation cache and device DMA mapping independently. Ask which invalidation prevents new access, which operation waits for existing access, and what proves the frame can be reused.

### Q03 — Host swap and double paging

Trace the host victim decision and guest victim decision separately. Ask what each layer knows about access, dirtiness and reuse. What extra I/O occurs when the guest selects a page that the host has already swapped?

### Q02 — The price of a VM exit

Separate the number of exits, the cost per exit, polling work, idle time and cache effects. Ask which exit is actually avoided by ioeventfd and which work still occurs in hardware or in the kernel.

### Q01 — Durable write and exit ownership

Start at the application's write and fsync operation. Trace guest filesystem, virtual block device, QEMU or in-kernel backend, and persistent storage. Ask who issues each ACK, what that ACK promises, and whether the operation has actually completed when KVM returns to userspace.

## 4. University assignment investigation

For every assignment, establish this mapping:

Official task  
↓  
Actual upstream function  
↓  
Local numerical exercise  
↓  
State transition  
↓  
Original regression test  
↓  
Failure condition

No blank function should be implemented merely because its name sounds appropriate.

The exact task lists recorded in the repository are:

### 01 — WISC 2018 Lottery

Ticket validation, inheritance, runnable totals, bounded random draw, winner selection, process transitions, tick accounting, getpinfo copyout, short-window error and sleep/wakeup fairness.

Questions: Which state is shared? Is the random draw unbiased? Can runnable totals become stale? What is the original test for each requirement?

### 02 — WISC 2015 Stride

Ticket granularity, stride calculation, pass initialization, minimum-pass selection, tie-breaking, runtime charging, fork inheritance, pass normalization, overflow and multiprocessor races.

Questions: What does pass represent? What happens after ticket changes? Can two CPUs select the same process? What state is protected?

### 03 — UCR 2024 Lottery/Stride

Ticket API, lottery RNG, winner selection, stride initialization, stride winner, scheduler accounting, runnable transitions, short-window error, distribution measurement and policy comparison.

Questions: Are the two policies tested with the same workload? What is measured: wins or CPU time? What is the statistical error?

### 04 — UCR 2019 Stride Syscalls

Process counting, syscall counting, user-page counting, argument validation, ticket interface, lottery, stride, inheritance, CPU measurement and policy comparison.

Questions: Which counters are exact? Which values are snapshots? What happens if a process exits during collection?

### 05 — IIT CS450 Lottery

Ticket API, child inheritance, default tickets, runnable-process snapshots, unbiased winner selection, yield transitions, ticks, getpinfo, pointer validation and seven original test contracts.

Questions: Which original tests exercise each behavior? Does getpinfo copy a consistent snapshot? What happens on an invalid user pointer?

### 06 — WISC 2019 MLFQ

Initial queue, highest-priority selection, tick charging, quantum expiry, demotion, preemption, sleep/wakeup, level-zero FIFO, starvation and process statistics.

Questions: What happens when a process blocks halfway through a quantum? Does wakeup restore its old level? Can a runnable process starve?

### 07 — Georgia Tech VM Coordinator

Domain enumeration, vCPU CPU time, pCPU utilization, vCPU migration, pinning, guest memory statistics, host pressure, donor selection, balloon targets and load improvement.

Questions: Which measurement belongs to the host and which to the guest? What is the control interval? How is a migration's benefit measured?

### 08 — IITB CS695 KVM PA1

Guest memory mapping, memory slots, guest page tables, CPU state, I/O exits, hypercall validation, display and file hypercalls, guest resumption and isolation.

Questions: Which address space owns each address? Which state is copied? Which exit is completed by re-entering KVM_RUN? What proves guest isolation?

### 09 — IITB CS695 libvirt PA2

VM CPU sampling, host/guest CPU distinction, spike filtering, sustained overload, domain cloning, VM startup, guest readiness, replica notification, request balancing and latency validation.

Questions: What does CPU usage measure? How are transient spikes distinguished from sustained overload? What proves the new VM can serve requests?

### 10 — IITB 2023 KVM A3

Archive inspection, entry-point discovery, KVM capabilities, guest RAM, VM creation, vCPU creation, register initialization, exit handling, memory observations and viva evidence.

Questions: Which tasks are in the official archive? Which source files are authoritative? Which capabilities are required? What is still unknown?

### 11 — UNC COMP 790 VMM

VMX capability, guest environment, guest code mapping, EPT creation, GPA mapping, guest state, launch, resume, exit decoding, hypercalls and memory isolation.

Questions: What is the exact GPA-to-HPA mapping? Which permissions are installed? Which state survives VM exit? Which original task verifies isolation?

### 12 — UNC 2017 AMD SVM

SVM detection, SVM enablement, VMCB allocation, register configuration, nested page tables, intercepts, VMRUN, exit decoding, interrupt injection and guest reentry.

Questions: Which CPU feature is required? What state does the VMCB own? Which state belongs to the host? What is the exact exit reason?

This is an open-ended project that requires instructor approval. The ten local tasks must not be presented as ten official graded requirements.

### 13 — UT CS360V JOS Hypervisor

Lab baseline, guest code mapping, guest page tables, EPT, VMX controls, guest entry, CPUID, hypercalls, disk access and restart after exit.

Questions: Which mappings are shared? Which mappings differ? Which instruction executes before and after VM entry? Which state does the challenge require?

### 14 — MIT 6.1810 COW

PTE COW marking, sharing at fork, reference increments, store faults, read-only distinction, private copies, remapping, reference decrements, copyout and final release.

Questions: Who owns each reference? Which write causes a fault? When is a page copied? When can the original page be released?

### 15 — MIT 6.1810 mmap

Argument validation, virtual-region reservation, file lifetime, lazy faults, permissions, shared/private mappings, dirty writeback, partial unmapping, fork inheritance and exit cleanup.

Questions: Who owns the file reference? Which fault creates the page? Which writes reach the file? What happens when only part of the mapping is unmapped?

### 16 — MIT 6.1810 Superpages

USYSCALL mapping, shared PID data, page-table printing, 2 MiB pool, aligned allocation, superpage PTE, fork, freeing, demotion and TLB consistency.

Questions: Which entry covers the range? What happens when a small part needs different permissions? Which translations must be invalidated?

### 17 — Pintos CS318 VM

Supplemental pages, lazy faults, frame allocation, eviction, accessed bits, aliases, dirty writeback, swap allocation, restoration and lifetime release.

Questions: Which structure remembers a page that is not resident? Who owns the frame? What happens if an evicted page is dirty?

### 18 — Michigan EECS482 Pager

Address-space registration, virtual-page tracking, read/write faults, clock hand, reference protection, shared-frame eviction, disk writeback, restoration and teardown.

Questions: Which process owns a page? Can two processes share one frame? What happens if an address space exits while a page is being read?

### 19 — UIUC CS423 MP3

Registration protocol, PID lifetime, task tracking, sampling work, minor/major faults, CPU runtime, ring buffer, character-device mmap and concurrent teardown.

Questions: Who owns the registered task? What happens if the PID is reused? Can the sampler access freed state?

### 20 — CMU 15213 Cache Lab

Trace parsing, instruction-fetch filtering, modify operations, set/tag decoding, hit/miss detection, LRU victim selection, eviction counting and output counters.

Questions: Which accesses are counted? How does a modify operation behave? What state identifies the least recently used line?

### 21 — Biswas OS Lab KVM

16-bit guest loading, KVM API, VM creation, guest-memory mapping, vCPU creation, real-mode state, KVM_RUN, I/O exit decoding, output emulation and HLT/shutdown.

Questions: What does the guest execute? Which I/O instruction causes an exit? What does userspace emulate? What ends the guest loop?

### 22 — HWS 331 Lottery

Ticket syscall, initialization, inheritance, runnable totals, lottery draw, winner selection, tick accounting, process statistics, utility program and schedtest.

Questions: Which tasks overlap with WISC and IIT lottery? Which requirements differ? Does the local drill test the actual assignment behavior?

### Assignment evidence required

For every assignment, record:

- Official handout and exact version.
- Original starter-code revision.
- Exact source function and first caller.
- Local worksheet item, if any.
- Input state and output state.
- Who can change the state concurrently.
- Original tests and expected result.
- A failure condition that distinguishes incorrect behavior from an incomplete harness.

Special source questions:

- UNC AMD SVM requires instructor approval.
- IITB 2023 handout/archive provenance is incomplete in the recorded evidence.
- Georgia Tech, Michigan pager and Biswas capstone material needs exact source and test provenance.
- MIT 6.1810 has a stronger official source basis, but local numerical exercises still need mapping to xv6 functions and tests.

## 5. Historical bug investigation

Each bug is a separate investigation, not a generic concurrency exercise.

### B01 — 2016 THP/AMD guest corruption

Recorded status: confirmed report, fixed release, causal commit not established.

Questions: What exact memory state was corrupted? Which operation changed it? Which report proves the mechanism? Do not invent a specific page-table primitive from the report alone.

### B02 — 2019 KVM zone-device reference leak

Recorded status: confirmed upstream causal patch; requires devdax.

Questions: Where is the reference acquired? Which KVM object owns it? Which teardown path releases it? Does the last reference survive KVM teardown?

### B03 — 2020 nested TSC migration guest hang

Recorded status: confirmed patch tested by author; moderate nested AMD requirement.

Questions: Which clock domain does a host-initiated MSR read represent? Which domain does migration restore? Which state is lost or interpreted incorrectly?

### B04 — 2023 postcopy recovery stuck

Recorded status: confirmed upstream patch with reproduction recipe.

Questions: Trace PAUSED, RECOVER and the failed return-path notification. Which participant must wake the migration thread? Which state transition is missing?

### B05 — 2024 KVM/KSM/NUMA vCPU stalls

Recorded status: confirmed report, bisected and patch validated; needs a large dual-NUMA host.

Questions: Which actors contend for mmu_lock? How long is the lock held? Which work occurs while vCPUs cannot progress? The published 256 GiB host is not a laptop-equivalent experiment.

### B06 — 2025 KVM dirty-ring reset livelock

Recorded status: confirmed patch contains a minimal concurrent reproducer; requires a suitable nested KVM guest.

Questions: Who writes the ring? Who resets it? Can a concurrent writer keep the kernel discovering work? What bounds one reset operation? How does the ioctl establish finite progress?

### B07 — 2026 KVM VFIO disabled BAR VM kill

Recorded status: confirmed production report and reduced reproducer; requires spare VFIO PCI hardware.

Questions: When is a disabled physical BAR a permanent condition? When should KVM emulate an unsupported access rather than terminate the VM? Which state determines the decision?

### B08 — 2026 QEMU postcopy page-request leak

Recorded status: confirmed upstream patch with thread traces; software-heavy vhost-user requirements.

Questions: Trace insertion and deletion keys. Do both sides use the same address space? Which request remains reachable after completion?

### B09 — 2026 QEMU multifd postcopy channel hang

Recorded status: confirmed upstream patch and exact reproduction command; good software-only laptop candidate.

Questions: Trace connection arrival, header availability and event-loop wait. Which event should wake the waiter? Can one channel wait for a condition that only another channel can create?

### B10 — 2026 clocksource jiffies boot deadlock

Recorded status: confirmed author reproduction and patch; good isolated QEMU guest candidate.

Questions: Which clock advances while interrupts are disabled? Who waits for that clock? Which event would allow the wait to finish?

### B11 — 2026 vTPM proxy release hang

Recorded status: author minimal C reproducer and negative control; cause unresolved.

Questions: Trace fd creation, automatic release, workqueue shutdown and flush_work. Which participant waits for work that cannot run? What evidence distinguishes the competing causes?

### B12 — 2026 F2FS writeback hang

Recorded status: current bug report and original reproducer link; cause unconfirmed.

Questions: Reconstruct the actual waiter and lock ownership. Does the stack establish a circular dependency? What evidence would prove it?

### B13 — 2009 KSM teardown latency

Recorded status: historical distribution changelog, no minimal reproducer.

Questions: Recover the original report and patch history. Does the changelog establish a complete causal trace? What was the actual cost being reduced?

### B14 — 2019 QEMU multifd cancel semaphore hang

Recorded status: confirmed merged fix; no minimal script in the source.

Questions: Trace sender cancellation, receiver wait and semaphore wakeup. Which operation owns the wakeup? What is the smallest deterministic reproducer?

### B15 — 2019 nested PML incorrect address space

Recorded status: confirmed KVM patch with regression test; Intel VMX PML required, not AMD Ryzen.

Questions: Distinguish L2 GPA from L1 GPA. Which address space owns the dirty record? Which translation converts it?

### B16 — 2021 KVM NSVM nested pending state lost

Recorded status: confirmed author reproducer with reviewer-corrected hypothesis; AMD SVM required.

Questions: Follow the reviewer correction. The initial hypothesis about missing interrupt bytes was rejected because the event was already in the migrated VMCB. The missing restored KVM_STATE_NESTED_RUN_PENDING state flag is the important investigation target.

### B17 — 2008 shadow page-table stale entry

Recorded status: historical reproduction is difficult.

Questions: Trace the guest PTE reader and sibling writer. When does the copied PTE stop representing current guest state? Which validation detects the change?

### B18 — 2008 shadow-page prefetch ordering

Recorded status: good original reproducer with an old shadow-MMU SMP guest.

Questions: Establish whether write protection occurs before prefetch. The recorded path is kvm_mmu_get_page → mmu.prefetch_page → sibling guest PTE update → late rmap_write_protect → repeated guest fault. Keep this separate from B17.

### B19 — 2009 virtio-net TX queue remains stopped

Recorded status: good guest-kernel exercise.

Questions: Trace descriptor completion and queue wakeup. Why do available descriptors not automatically imply a running producer? Which completion path must wake the queue?

### B20 — 2010 KVM dirty/write-protect conflict

Recorded status: original reproduction needs old Intel non-EPT.

Questions: Trace the invariant that a page must be recorded as dirty or protected so its next write is detected. Which ordering allows old guest memory to survive migration?

### B21 — 2010 vhost dirty state lost during final migration

Recorded status: good with old QEMU and guest.

Questions: Can the backend modify guest state after QEMU's final dirty scan? Which actor owns the last dirty update? What ordering makes the final snapshot complete?

### B22 — 2011 vhost dirty-address conversion

Recorded status: original GDB recipe on an old distribution.

Questions: Reconstruct the registered memory region and QEMU guest-address conversion. Which address space owns each base and offset? Where does the wrong conversion occur?

### B23 — 2011 paused guest false soft-lockup

Recorded status: good safe guest experiment.

Questions: Separate elapsed wall time from guest CPU progress. Which clock correction creates the false warning? What does the original report observe?

### B24 — 2012 QEMU zero-page optimization and host page size

Recorded status: difficult to reproduce on Ryzen hardware.

Questions: Determine the exact range affected by MADV_DONTNEED when one host page covers multiple guest pages. Which neighboring guest bytes are affected?

### B25 — 2013 QEMU source zero page skipped during migration

Recorded status: good software-only old-QEMU candidate.

Questions: Establish destination contents before deciding whether omitting the source page is safe. Can destination firmware bytes remain where source zeros should be?

### B26 — 2013 QEMU AIO drain exits early

Recorded status: conditional software-only candidate.

Questions: Separate immediate progress from outstanding work. What condition proves draining is complete? Does no immediate progress mean no pending I/O?

### B27 — 2013 KVM VMX invalid-state emulation leaves stale halt state

Recorded status: Intel-only old kernel.

Questions: Trace who sets the halt request, who consumes it and whether a later unrelated exception can observe stale state.

### B28 — 2014 NUMA scan causes excessive KVM invalidation

Recorded status: historical large-VM case; exact published scale exceeds 2 TiB.

Questions: Establish the cost of traversing unpopulated address ranges and the actual resident-page condition. The original report links sparse NUMA scanning to expensive KVM invalidations and watchdog soft-lockup latency.

A smaller local experiment must be labelled a mechanism demonstration, not a reproduction.

### Bug evidence required

For every bug, obtain:

- Original report and author.
- Original source revision.
- Exact patch and review history.
- First affected function.
- Second actor, if concurrency is involved.
- State before the operation.
- State after the operation.
- Earliest incorrect transition.
- Smallest meaningful reproducer.
- Required hardware and kernel features.
- Expected failure signal.
- Negative control.
- Pre-patch and post-patch observations.
- Local reproduction status.

### Initial bug priorities

Start with B09, B04, B10 and B11 because their recorded requirements are relatively accessible.

Then investigate B06 after checking nested KVM and dirty-ring support.

B25 and B26 are useful historical QEMU source investigations.

Do not treat B01, B12 or B13 as causally established without more evidence.

B02, B05, B07, B15, B20, B24 and B28 have specific hardware, memory or version constraints. Check those before allocating laboratory time.

The bug catalog excludes several cases by design:

- The 2010 VMware balloon PPN_NOTNEEDED patch was described by its author as a small optimization, not a liveness failure.
- The 2026 hugetlb migration/punch-hole deadlock is excluded because it is a CVE.
- The KVM GFN-PFN-cache use-after-free is excluded because the primary reports concern host memory corruption and security.
- The 2024 KVM CMPXCHG dirty-log regression is excluded because it is CVE-2024-35804.

Do not silently reintroduce excluded bugs into the non-security catalog.

## 6. Active research investigations

### 6.1 Futex PI2 timeout and cleanup

Question: Why can timeout expiration and completion of priority-inheritance cleanup occur at different times?

The local C program compiled, but runtime setup returned 2 because real-time scheduling privileges were unavailable. The kernel defect was not reproduced.

Next questions:

- Which task owns the futex?
- Which task waits?
- Which task owns the priority-inheritance state?
- Which operation starts timeout handling?
- Which operation completes cleanup?
- Can timeout return before cleanup completes?
- Which lock or state prevents progress?
- Which kernel trace proves the order?

Do not treat a compiled workload as a reproduced kernel defect.

### 6.2 Virtio-net RX notification ordering

Question: Can an older completion clear notification state after a newer completion has enabled notifications?

The local TCP loopback test transferred 8,388,608 bytes. It did not exercise virtio-net. The upstream patch is contested.

Next questions:

- Which queue state is read?
- Which completion changes it?
- Which actor enables notifications?
- Which actor disables them?
- Can the two operations overlap?
- Which memory-ordering rule is required?
- What event proves that no work was missed?
- Which actual virtio-net path must the reproducer exercise?

A loopback TCP transfer does not prove virtio-net correctness.

### 6.3 BPF preemption and recursion counter

Question: Can a per-CPU recursion counter confuse a new event after preemption with recursive entry by the suspended caller?

The local program performed 600,000 getpgid calls. It did not attach the relevant BPF program or measure recursion misses. Maintainers dispute the proposed attribution.

Next questions:

- Which context increments the counter?
- Which context decrements it?
- Can the first context be preempted?
- Can another event run on the same CPU?
- Does the second event represent recursion or a separate invocation?
- Which state identifies the actual caller?
- What exact event is lost?
- Which trace proves the loss?

A syscall pressure workload does not establish a BPF recursion failure.

## 7. Laboratory investigation

The laboratory has a 22-step runbook.

### Steps 00–03: machine and scheduler baselines

Establish machine capabilities, build baselines, lottery scheduling and stride scheduling.

Questions:

- Is /dev/kvm accessible?
- Is nested virtualization enabled?
- Which compiler and QEMU versions are installed?
- Are scheduler assumptions satisfied?
- Which values are measurements and which are constructed inputs?

### Steps 04–09: KVM, guest pair, KSM and ballooning

Establish KVM entry, two guest machines, KSM sharing and ballooning.

Questions:

- Does KVM_RUN actually execute?
- Which guest image boots?
- Which host pages are mergeable?
- Which pages are actually shared?
- Are KSM counters attributable to the test processes?
- Does balloon acknowledgment occur?
- What happens when a guest writes to a shared page?

### Steps 10–15: activity, idle tax and cache estimation

Establish activity sampling, idle-memory tax, cache cost, reuse distance and SHARDS approximation.

Questions:

- What does the sample measure?
- What is its time window?
- What is the block identity?
- What is the sampling rate?
- Which values are estimates and which are exact?
- Which assumptions does the paper require?

### Steps 16–20: migration, nested KVM and dirty ring

Establish pre-copy migration, historical QEMU behavior, nested KVM, dirty-ring behavior and hardware-dependent limits.

Questions:

- Does migration complete?
- Which pages are newly dirty?
- Does the destination receive the same sharing relationships?
- Is nested SVM available?
- Does the dirty-ring capability exist?
- Is the hardware equivalent to the paper?

### Steps 21–22: full chain and experiment record

Establish the complete cross-layer interview chain and reproducible experiment record.

Questions:

- Can every address be tied to a real observation?
- Can every page reference be traced?
- Can every completion event be tied to its producer?
- Which links are still only models?

### Laboratory limitations

- idle_tax.c is an arithmetic calculator.
- scheduler.c is a userspace scheduling simulation.
- mrc.c is an exact small-trace LRU implementation plus a fixed-rate sampling approximation.
- ksm_demo.c tests mergeable anonymous memory and copy-on-write behavior.
- QMP tests use a simulated QMP server. They do not prove that a real guest boots or that real KVM migration succeeds.

The laboratory must distinguish a userspace model, a mechanism demonstration and a real kernel reproduction.

## 8. Evidence status

Every future result must receive exactly one status:

**PLANNED** — no execution.

**SOURCE_VERIFIED** — original source and relevant code inspected.

**MODEL_EXECUTED** — constructed or standalone model executed.

**COMPILED_ONLY** — source compiled; target operation not executed.

**EXECUTED_NO_REPRO** — actual target workload executed without observing the reported defect.

**REPRODUCED_OLD** — original defect observed on the affected version.

**VERIFIED_FIXED** — the same controlled experiment passed on the fixed version.

**UNKNOWN** — available evidence cannot distinguish the competing explanations.

A successful compilation must never promote a task to REPRODUCED_OLD.

A passing numerical example must never promote a task to SOURCE_VERIFIED.

A patch author's explanation must never replace the actual diff and reviewer discussion.

A patent must never be treated as proof of product deployment.

A local result must never be presented as a published measurement.

## 9. Required investigation record

Each task should have a self-contained record with these fields:

1. Exact question from the source.
2. Original source or handout.
3. User-visible operation.
4. First executable function.
5. First caller.
6. State read.
7. State writer.
8. Owner of each state object.
9. Operation performed.
10. Expected state after the operation.
11. Competing actor or failure path.
12. Earliest invalid state.
13. Observable failure.
14. Original test or reproduction command.
15. Negative control.
16. Required hardware and version.
17. Actual result.
18. Evidence status.
19. Remaining counter-questions.
20. What would falsify the current explanation.

Do not fill missing fields with assumptions. Mark them UNKNOWN and identify the evidence needed.

## 10. Work order

The work should proceed in this order.

### First: establish the evidence system

- Inspect the current assignment CI script.
- Establish which commit produced each previous build result.
- Establish whether the current workflow runs the intended tests.
- Define the evidence status for every existing task.
- Keep models, builds and real reproductions separate.

### Second: repair the assignment mapping on paper

- Read each official handout.
- Identify each original starter function.
- Map each local worksheet operation to that function.
- Identify the original test.
- Record missing mappings as UNKNOWN.
- Do not implement the blank functions yet.

### Third: investigate Q11–Q20

For each question:

- Read its primary source.
- Find the original operation.
- Trace the state from the middle toward the final result.
- Trace the same state backward toward its creation.
- Identify ownership and competing actors.
- Record the first point where an assumption could fail.
- Define the evidence that would prove or disprove the explanation.

### Fourth: connect questions to bugs and assignments

Map each question to:

- One or more official assignment tasks.
- One or more historical bug cases.
- One primary source.
- One practical experiment, if feasible.

A conceptual relationship is not proof that the assignment contains the bug. Preserve the distinction between DIRECT and RELATED mappings in bugs/ASSIGNMENT-MAP.txt.

### Fifth: build the experiment plan

For each selected experiment:

- Pin the source revision.
- Record host and guest versions.
- Check hardware capabilities.
- Use a disposable guest and disk.
- Set a time limit.
- Capture guest logs and host traces.
- Define the expected failure before execution.
- Define a negative control.
- Compare the affected and corrected versions under the same conditions.

### Sixth: expand through Q21–Q60 and return to Q10–Q01

Use the same state-ownership method. Do not turn the question bank into a list of memorized definitions.

### Seventh: produce the final proof

A task is ready for implementation only when it has:

- Defined original source.
- First execution path.
- State owners.
- Legal state transitions.
- Required invariant.
- Observable failure signal.
- Falsification test.
- A clear distinction between known facts and inference.

## 11. Immediate next milestone

The immediate next work is to:

1. Resolve the broken assignment CI script as an evidence problem.
2. Establish the challenge-to-worksheet mappings.
3. Build the Q11–Q20 source and state-transition map.

These are planning and evidence tasks, not implementation fixes.

No source-code edits, bug fixes, commits to implementation files or pull requests are authorized by this document.

---

## 12. Source locations inspected

Repository paths:

- assignments/README.md
- assignments/ERROR-AUDIT.md
- assignments/BUILD-MEASUREMENTS.txt
- assignments/NUMERIC-REASONING-EXERCISE.md
- assignments/VISUAL_BUG_EVIDENCE.txt
- assignments/START-HERE-LOGIC.txt
- assignments/check_all_debug.sh
- assignments/01-wisc-2018-lottery through assignments/22-hws-331-lottery
- bugs/README.txt
- bugs/ASSIGNMENT-MAP.txt
- bugs/01-2016-thp-amd-guest-corruption through bugs/28-2014-numa-scan-sparse-kvm-mmu-notifier-softlockup
- research/2026-11-futex-pi2
- research/2026-11-virtio-net-rx
- research/2026-10-bpf-preemption
- waldspurger-lab/README.md
- waldspurger-lab/RUNBOOK.txt
- waldspurger-lab/BUG-BRIDGE.txt
- waldspurger-lab/LIMITS.txt
- waldspurger-lab/SOURCES.txt
- waldspurger-lab/scripts
- waldspurger-lab/src
- waldspurger-lab/tests

Important external primary sources already recorded in the repository:

- ESX 2002 paper, sections 3–7.
- MIT 1995 Lottery Scheduling dissertation, MIT-LCS-TR-667.
- FAST 2015 SHARDS paper.
- Linux KVM API documentation.
- Linux KVM host memory invalidation source.
- Linux mmu_notifier header and contracts.
- Linux KSM documentation.
- QEMU cache, CPR, postcopy and VFIO migration documentation.
- Virtio 1.3 specification.
- Original Linux Kernel Mailing List reports and patches for historical cases.

Version warning: KVM API documentation, QEMU master documentation and Linux current source may differ from kernel 6.8 or a Nutanix AHV build. Every source-level conclusion must name the version actually inspected.

## 13. Final rule

The objective is not to finish 220 blank functions or to make every folder compile.

The objective is to explain each requested operation from its cause:

Who needed it?  
What state existed before it?  
Why was the operation necessary?  
Who could change the state?  
What must happen next?  
What would happen if the operation occurred in the wrong order?  
What evidence would prove the explanation wrong?

Only after those questions have evidence should implementation begin.
