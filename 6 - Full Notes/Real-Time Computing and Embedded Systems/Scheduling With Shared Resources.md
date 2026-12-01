2026-11-19 17:29

Status:

Tags: [[Real-Time Operating System]] [[Real-Time Computing and Embedded Systems]]


# Scheduling With Shared Resources

#### Pathfinder
- Running VxWorks RTOS
- Preemtive Fixed Priority Scheduling
- Had a shared resource, Information Bus (IB)
	- Protected by mutexes
- Tasks
	- $\tau_H$ High priority, bus management (uses IB)
	- $\tau_M$ Medium priority, communication (does NOT use IB)
	- $\tau_L$ Low priority, meteo data gathering (uses IB)
- Problem:
	- the lock protects the IB
	![[Pasted image 20261119173354.png]]
- Priority inversion is a phenomenon in which a high-priority task must wait for a low-priority task for an indeterminate period

#### Priority Inheritance Protocol (PIP)
- Key Properties:
	- A low-priority task that holds a mutex/semaphore temporarily inherits the priority of the highest-priority task that is blocked on that mutex/semaphore
	- When a task exists a critical section (the execution time interval during which it uses a shared resource) and releases the mutex/semaphore, it resumes the priority it had before entering the critical section.
	![[Pasted image 20261119174852.png]]
 - Priority Inheritance Protocol prevents a high-priority task from being delayed by middle-priority ones which bounds the blocking time.
	![[Pasted image 20261119175038.png]]
- PIP does NOT prevent deadlocks
	![[Pasted image 20261119175058.png]]
- PIP can cause chain blocking. The highest-priority task accessing $m$ shared resources may be blocked $m$ times
- PIP Advantages:
	- Prevents the priority-inversion problem
- PIP Disadvantages:
	- It does not prevent deadlocks
	- It introduces chained blocking

#### Priority Ceiling Protocol (PCP)
- Key properties:
	- Prevents blocking chains
	- Prevents deadlocks caused by resource locking
	- Bounds the blocking duration
- Key ideas:
	- Pre-runtime (offline) configuration:
		- Define prioirty ceiling $\pi(S)$ for each synchronisation primative $S$ (mutex, semaphore, etc.)
			- $π(S) ≜$ the highest priority of all the tasks that can request $S$ 
	- At runtime:
		- Allow a task $\tau_i$ with priority $P_i$ to a free synchronised primative $S$ only if 
			- $P_i >$ highest priority ceiling of any occupied synchronisation primative
			- If the above is not satisfied, the preepted task inherits $\tau_i$'s priority 