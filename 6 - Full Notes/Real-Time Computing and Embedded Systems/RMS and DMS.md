2026-11-18 20:44

Status:

Tags: [[Real-Time Computing and Embedded Systems]]


# RMS and DMS

#### Rate-Monotonic Scheduling 
- In Rate-Monotonic (RM) scheduling 
	- Each task $\tau_i$ is assigned a fixed priority proportional to its rate
	- The shorter the minimum inter-arrival time, the higher the priority
	![[Pasted image 20261118204728.png]]
- $T_1 < T_2 < T_3$ implies that $\tau_1$ has the highest priority and $\tau_3$ has the lowest

#### Liu & Layland Schedulability Test
- For a task set $Γ ≜ \{τ_1, . . . , τ_n\}$ of $n$ tasks
- where $C_i$ is the worst-case execution time of $\tau_i$
- and $T_i = D_i$ is its period (= relative deadline)
- and tasks are independent
	- no precedence relations
	- no resource constraints
	- no blocking on I/O operations
	![[Pasted image 20261118205241.png]]
- Let $U_{LL}(n)≜n⋅(2^{\frac 1 n}-1)$ , then, is certainly RM-schedulable if  $U_Γ ≤ U_{LL}(n)$

- Hyperbolic Schedulability Test
	- Let $H_Γ ≜ Π^n_{i=1}(U_i + 1)$ , $Γ$ is certainly RM-schedulable if  $H_Γ ≤ 2$
	![[Pasted image 20261118210523.png]]
- Every task set that passes the Liu-Layland test also passes the Hyperbolic test, but not vice versa
#### Task Sets with Harmonic Periods
-  A task set $Γ = \{τ_1, τ_2, …, τ_n\}$ is said to have harmonic periods if 
	- every period is an integer multiple of every shorter period
	- (e.g. 10, 20, 40, 80 ms), so all jobs repeat in a perfectly aligned pattern.
	- Formally: $∀i, j ∈ \{1,…, n\}, T_i ≤ T_j ⇒ ∃k ∈ ℕ : T_j = k T_i .$
- $\Gamma$ is certainly RM-Schedulable if its periods are harmonic and $U_\Gamma \leq 1$ 

#### Response Time
- The response time $R_{i,j}$ of a job $\tau_{i,j}$ is defined as $R_{i,j} ≜ f _{i,j} − r_{i,j}$
- The response time of $\tau_{2,1}$ below is $R_{2,1} ≜ f _{2,1} − r_{2,1} = 16- 0 = 16$
	![[Pasted image 20261118211240.png]]

#### Response Time Analysis
- In this example we can "simply read" the response time of the first job of $\tau_2$ 
- Due to the critical instant (synchronous release) of both tasks, $R_{2, 1} = 16$ is indeed the worst-case response time, i.e. no other job can exceed this value
- But what if we analyse thousands of tasks and jobs? We cannot read it.

- Response-Time Analysis (RTA) properties:
	- Compared to utilisation and hyperbolic tests, RTA is an exact analysis: it can identify a schedulable task set even when periods are not harmonic and simple bounds fail
	- RTA essentially simulations worst-case schedule in a mathematically effective way
	- RTA gives more information; it yields the actual worst-case response time for each task, not just a yes/no schedulability answer.

- Assumptions:
	- Single processor, preemptive Rate-Monotonic Scheduling, independent tasks such that for any $\tau_i \in \Gamma, D_i \leq T_i$ 
	- Definition: For a task $\tau_i \in \Gamma$ with WCET $C_i$, period $T_i$, and set of higher-priority tasks $hp(i)$ its worst-case response time $R_i$ can be computed as the fixed point of 
		![[Pasted image 20261118214414.png]]
	![[Pasted image 20261118214433.png]]

- Schedulability test
	- Task set $Γ ≜ \{τ_1, . . . , τ_n\}$ 
		- is schedulable with RMS iff $∀τ_i ∈ Γ, R_i ≤ D_i$
		- is not schedulable with RMS iff (equivalently) $∃τ_i ∈ Γ, R_i > D_i$

#### Deadline Monotonic Scheduling
- In Deadline-Monotonic (DM) scheduling,
	- Each task $\tau_i$ is assigned a fixed priority proportional to its relative deadline
	- The shorter the relative deadline, the higher the priority
	![[Pasted image 20261118221543.png]]
- To check whether a task set $\Gamma$ is schedulable under DMS, simply use:
	- Response-Time Analysis, as defined earlier
	- NOTE: Pay attention to properly compute the sets of higher-priority tasks

#### Optimality 
- Under the assumptions stated earlier: single core system, preemptive scheduling, independent tasks:
	- RMS is an optimal static-priority scheduling system under the assumption
		- $∀τ_i ∈ Γ, T_i = D_i$
	- DMS is an optimal static priority scheduling algorithm under the assumption 
		- $∀τ_i ∈ Γ, D_i ≤ T_i$
	![[Pasted image 20261118222118.png]]