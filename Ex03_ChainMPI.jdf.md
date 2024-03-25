# Example03

## Description
This code example demonstrates how to use the PaRSEC (Parallel Runtime Scheduling and Execution Controller) framework to distribute tasks across different nodes, leveraging data descriptors, the `rank_of()` function, and MPI for communication and coordination. It's an advanced demonstration of task parallelism, where a piece of data is processed in a chain-like manner across multiple computational nodes. **The other steps are the same as Example02. Here we only focus on the rank_of method.**

## Task Definition: Task(k)
* The task definition `Task(k)` involves iterating over a range from `0` to `NB`, where `NB` is a variable defined outside the task definition.
* Task distribution is managed by the `taskdist(k)` function, indicating how tasks are assigned to different computational nodes.
* Data movement is defined using the `RW` syntax, specifying how data `A` is either created `(NEW)` or passed between tasks in the chain, depending on the task's position `(k)`.

## rank_of Function
The `rank_of` function determines the owner (i.e., the computing node) of a task or piece of data based on its coordinates. In this example, it implements a simple round-robin distribution scheme using modulo arithmetic with the number of nodes.

1. `int k;` - This line declares an integer variable `k`, which is used to store the coordinate value extracted from the variadic parameter list.

2. `va_list ap;` - Declares a variable `ap` of type `va_list`. `va_list` is a type suitable for holding information about a variable number of parameters, enabling the function to handle an indefinite number of parameters.

3. `va_start(ap, desc);` - Initializes the `ap` variable so that it can be used to access the variadic part of the function's parameters. Here, `desc` is the second argument to the `va_start` macro, specifying the last fixed parameter before the variadic parameter list. This means that parameters following the `desc` parameter are considered part of the variadic parameter list and can be accessed through the `ap` variable.

4. `k = va_arg(ap, int);` - Uses the `va_arg` macro to extract an integer value from the variadic parameter list pointed to by `ap` and assigns it to the variable `k`. Here, `int` specifies the expected type of data to be extracted from the variadic parameter list. Each time the `va_arg` macro is called, it updates `ap` to point to the next parameter in the list.

5. `va_end(ap);` - Cleans up the `va_list` variable `ap`. After the parameters have been extracted, the `va_end` macro must be called to end access to the variadic parameters. This is a good programming practice that helps prevent memory leaks or other undefined behaviors.

## Using samples to explain rank_of function
Assume `desc -> nodes = 4`, which means there are four nodes can be allocated for the tasks.
Assume we have 10 tasks need to be done, we can calculate by rank_of function.

* Task 0 (k = 0): 0 % 4 = 0, assigned to node 0.
* Task 1 (k = 1): 1 % 4 = 1, assigned to node 1.
* Task 2 (k = 2): 2 % 4 = 2, assigned to node 2.
* Task 3 (k = 3): 3 % 4 = 3, assigned to node 3.
* Task 4 (k = 4): 4 % 4 = 0, starts over, assigned to node 0.
* Task 5 (k = 5): 5 % 4 = 1, assigned to node 1.
* Task 6 (k = 6): 6 % 4 = 2, assigned to node 2.
* Task 7 (k = 7): 7 % 4 = 3, assigned to node 3.
* Task 8 (k = 8): 8 % 4 = 0, assigned to node 0.
* Task 9 (k = 9): 9 % 4 = 1, assigned to node 1.