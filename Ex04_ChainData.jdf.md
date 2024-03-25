# Example04

## Description
* This code example demonstrates how to use and modify user data within the PaRSEC (Parallel Runtime Scheduling and Execution Controller) framework. It primarily involves creating, managing, and utilizing custom data within tasks. The example showcases these concepts through a chain of data processing tasks, where each node in the task increments the data.

* In this example, we are not go overing the function of rank_of, rank_of usage will be explained in the previous example.

## Data and Task Definitions
* **Data Collection (`mydata`):** Defines a data collection, a mechanism in PaRSEC for managing and referencing data. Data collections typically contain multiple data items, each identified by a unique key (in this case, an integer `k`).
* **Tasks (`Task(k)`):** Defines a series of tasks, each operating on a data item. The range of tasks is from 0 to `NB`, where `NB` is an integer global variable that defines the number of tasks.

## Data Flow
**Reading (<-):**
* `(k == 0) ? mydata( k ) : A Task( k-1 )`
* If the current task is the first in the sequence (`k == 0`), it reads its corresponding data item from the `mydata` data collection. This generally means the task needs to initialize or read data from a global data source.
* If it is not the first task (i.e., `k > 0`), then the current task will read the data `A` processed by the previous task (`Task(k-1)`). This indicates that all tasks, except the first one, depend on the output of their preceding task.

**Writing (->):**
* `(k == NB) ? mydata( k ) : A Task( k+1 )`
* If the current task is the last one in the sequence (`k == NB`), it writes the processed data `A` back to the corresponding position in the `mydata` data collection. This usually signifies the end of the task processing, possibly requiring finalization or saving of the processed results.
* If it is not the last task (i.e., `k < NB`), the output of the current task will be passed as input to the next task (`Task(k+1)`). This indicates that the output of each task (except for the last one) becomes the input for the subsequent task.

## Working Process
### Initialization Phase
* **PaRSEC Context Initialization**: Utilizes `parsec_init` to initialize the PaRSEC execution environment. This step prepares the necessary resources and scheduler for the execution of parallel tasks.

* **Data Creation**: `mycounter` is an integer variable, initialized to `300 + rank` on each node. This variable represents the user data that will be used and modified within parallel tasks.

* **parsec_data_t Structure Creation**: Uses `parsec_data_create` to create a `parsec_data_t` structure for the `mycounter` variable. This structure is a standard way in PaRSEC for managing and tracking the state of data, containing its location, size, and some management flags.

### Data and Task Management
* **Data Collection Initialization and Configuration**: `mydata` is a data collection structure, initialized and configured with relevant functions (such as `rank_of`, `vpid_of`, `data_key`) through `parsec_data_collection_init`. These functions are used for the allocation and identification of data.

* **Task Pool Creation**: Creates a task pool using `parsec_Ex04_ChainData_new`, which defines a series of parallel execution tasks. Each task will operate on the `mycounter` variable, accessed through the previously created `parsec_data_t` structure.

### Execution Phase
* **Task Submission and Execution**: Submits the task pool to the PaRSEC context for execution. In the execution body (`BODY`) of each task, the `mycounter` variable is incremented.

* **MPI Rank and Output**: In the execution body of each task, if MPI is enabled, it also prints the current node (rank) and the modified value of `mycounter`, showcasing how parallel tasks operate and modify the same data across different nodes.

## Result
The final value should be the initial value plus `NB`. For instance, if the initial is 300 in Ex04, the final result should be 320.

