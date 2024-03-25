# Example02

## Description
This code demonstrates how to create a data chain using the PaRSEC (Parallel Runtime Scheduling and Execution Controller) framework that facilitates the circulation of data from one task to another through a series of dependent tasks. It is a more advanced example than the simple "HelloWorld" task, illustrating concepts like private variables, guarded calls, and the use of the parsec_arena_datatype_construct() function.

## External Definitions and Includes
The code begins with the inclusion of **parsec.h**, which is necessary for utilizing PaRSEC's functionalities.

## Globals
The code defines a global variable **NB**, which means number of tasks. It is accessible by all tasks within the scope of the instantiated taskpool. Each taskpool instance operates with its own set of variables, allowing multiple instances of the same algorithm to run concurrently with different data.

## Task Definition: Task(k)
* Task k defines starting from 0 to NB, which is **0 .. NB**. 
* Task distribution is determined by **taskdist(k)**, specifying how tasks are assigned to processes.
* The part `RW A <- (k == 0) ? NEW : A Task( k-1 )` defines the origin of the data A. If the current task is the first in the sequence (k == 0), a new data item NEW will be created as the source of data A. Otherwise, data A will be received from the previous task (k-1), meaning that the current task will read and potentially modify the data passed from the previous task.

The part `-> (k < NB) ? A Task( k+1 )` defines the destination of the data A. If the current task is not the last in the sequence (k < NB), the data A, processed by the current task, will be passed to the next task (k+1). This ensures that data can flow along the task chain from one task to the next.

## Task Body
Inside the task body, the data (an integer pointer **Aint**) is either initialized to 0 for the first task or incremented by 1 for subsequent tasks. Each task prints its position in the chain based on the value of ***Aint**.

## Main Function
The `main` function demonstrates the setup required to execute the chain of tasks:
Initializes MPI (if available) and the PaRSEC context.
Sets up a data collection `taskdist` and initializes it with `parsec_data_collection_init`, providing functions for data key generation and task distribution.
Instantiates the taskpool with `parsec_Ex02_Chain_new`, specifying the data collection and the total number of tasks.
Informs the runtime about the datatype of the data that will be circulated among tasks using `parsec_arena_datatype_construct`. This is crucial for memory allocation and data management within the runtime.
Adds the taskpool to the PaRSEC context and starts execution with `parsec_context_start,` followed by waiting for completion with `parsec_context_wait`.
Cleans up resources by freeing the taskpool and destroying the data collection, then finalizes the PaRSEC context and MPI (if used).



