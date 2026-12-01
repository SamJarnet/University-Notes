2026-11-19 13:36

Status:

Tags: [[Real-Time Computing and Embedded Systems]]


# Real-Time Operating System

#### RTOS
- A real-time operating system (RTOS) is an OS that provides:
	- Predictable scheduling and timing behaviour
	- Bounded latencies (interrupt, context switch, system calls, etc)
	- System design aimed at guaranteeing 
		- soft (deadline can be occasionally missed) and
		- hard (all deadlines must be satisfied) timining requirements
	- Scheduler(s) to facilitate the task releases and execution
	- Synchronisation primatives, and many more
- RTOS is valued more for how quickly or how predicatbly it can respond than the amount of work it can perform in a given period of time

#### RTOS vs GPOS
- Primary goal
	- RTOS: predictability and bounded latency
	- GPOS: average throughput, fairness (ultimately performance)
- Scheduling
	- RTOS: typically fixed-priority pre-emptive scheduling, or EDF, schedulability being the primary goal (recall that these are optimal in certain conditions)
	- GPOS: multi-level feedback queue scheduling and dynamic priority adjustment, with schedulability NOT being the goal but fairness (best effor scheduling)
- Footprint & complexity:
	- RTOS kernels are minimal, configurable and offer fewer services than GPOS
	- GPOS kernels are way larger supporting many functionalities you use on a daily basis

#### When to use RTOS
- If there is a need to handle multiple concurrent activities that need to adhere to some timing requirements
- If the intended application is too complex for a single "super-loop" (bare-metal while loop)
- If there is a need for separation of concerns, each function in its own task is easier to maintain and evolve

#### Super Loop Architecture
- There is no OS
- In your main() function, you set up any variables, drivers, libraries, etc. and then perform one or more periodic tasks in a while(true)
- Tasks are often executed with a round-robin scheduling algorithm: each job is given a time slot, or quantum (its allowance of CPU time) and its interrupted if it is not completed by then
- Problem: what if you start adding so many tasks that some start missing deadlines or preventing other features from working? The loop does not scale properly.
	![[Pasted image 20261119135211.png]]

#### RTOS Architecture
- RTOS can be configured to apply more than one scheduling algorithm
- RTOS can significantly improve the design towards (and maintanance of) schedulability
	![[Pasted image 20261119135205.png]]


#### FreeRTOS
- Designed for embedded systems with limited resources 
- Open source (distributed under MIT license)
- Portable on many existing boards
- Containing a tiny power-saving kernel
- Characterised by a small memory footprint and low overhead
- Extensively documented
- Configurable via FreeRTOSConfig.h file

#### (Free)RTOS Scheduling
- In microcontrollers, we can set ip independent ISRs that can preempty any of the tasks to execute some code. An ISR is used to handle things like hardware timer overflows, pin state changesm or new communication on a bus.
	![[Pasted image 20261119164715.png]]
	![[Pasted image 20261119164812.png]]

- 1. As soon as a task is created (using xTaskCreate), it enters the Ready state (meaning it's ready to run).
- 2. At each tick (scheduler decision point), the scheduler chooses one of the possibly many ready tasks to run.
- 3. While running, a task is in the Running state and can be returned to the Ready state by the scheduler.
- 4. Blocking functions such as vTaskDelay(), vTaskDelayUntil(), which block for some specific time (tick count); xQueueReceive(), xQueueSend(), which wait for data/space in a queue and others put a task in a Blocked state where it waits for some event, such as the timer on the vTaskDelay() to expire, or a semaphore, resource, etc.
- 5. Finally, an explicit call to vTaskSuspend() can put a task into the Suspended state (much like putting it to sleep). Any task may put itself (and any other task) into the Suspended state. A task may only be returned to the Ready state by another task explicitly calling vTaskResume().

	![[Pasted image 20261119165454.png]]

#### FreeRTOS Configuration File
- A few examples of what can be configured in FreeRTOSConfig.h:
- Scheduling behaviour
	- $\#$define configUSE_PREEMPTION 1 $=>$ Preemptive scheduling, that is, a higher-priority ready task can preempt a lower-priority one.
	- $\#$define configUSE_PREEMPTION 0 $=>$ Co-operative/non-preemptive scheduling, tasks must yield/block explicitly. Lower-priority tasks will not be preempted by default.
	- $\#$define configMAX_PRIORITIES 5 $=>$ Enables priorities $0...4$ (increasing it allows more priority levels)
- Tick and time base
	- $\#$define configTICK_RATE_HZ ( ( TickType_t ) 100 ) $=>$ System tick every 10ms

#### Task Creation
- FreeRTOS function for task creation with its parameters
	![[Pasted image 20261119170121.png]]
- In order:
	- Pointer to the task handler, a function that implements a tasks's behaviour
	- String for task identification (useful for debugging)
	- Stack size dedicated to a task
	- Pointer to the parameter  (argument to the task function (can be NULL)) that will be passed to the task handler, the value that you pass as $^*$pvParameters is stored in the task's task control block (TCB)
	- Task priority
	- A pointer to the task's TCP, but treated as an opaque type

#### Memory Management
- We need to control both working memory (e.g. RAM) and non-volatile memory (e.g. flash)
	![[Pasted image 20261119170627.png]]
- When you create a task in FreeRTOS, e.g. with xTaskCreate(), the OS will allocate a section of heap memory for the task. For static allocation, use xTaskCreateStatic() which prevents heap violations.
	![[Pasted image 20261119170759.png]]

#### Interprocess Communication 
- A queue is a kernel object that is capable of passing information between tasks without incurring overwrites from other tasks or entering into a race condition. 
	![[Pasted image 20261119171221.png]]
- A queue is a simple FIFO system with atomic reads and writes. "Atomic operations" are those that cannot be interrupted by other tasks during their execution. This ensures that another task cannot overwrite our data before it is read by the intended target
	![[Pasted image 20261119171348.png]]

#### Mutex 
- What if reads and writes cannot be done atomically?
- For example, if each task must read the global variable from memory, increment it and write it back to memory in separate instruction cycles.
- As a result, we do not have a way to control when other tasks might interrupt this process
	![[Pasted image 20261119171518.png]]
- We can use a mutex, wich provides mutual exclusion of a thread execition within a critical section
- In an RTOS, a mutex is simply a global (or shared) binary value that can be accessed atomically. That means if a thread takes the mutex, it can read and update the value without being interrupted by other threads.
- Giving the mutex (incrementing the value by one) is also atomic.
	![[Pasted image 20261119171852.png]]
- What makes mutexes work, much like queues, is that a thread is forced to wait if a mutex is not available.
- If a thread sees that a mutex cannot be taken it enters into the Block state or it can do some other work before checking the mutex again.