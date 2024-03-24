# Example01

## Description
This code snippet demonstrates how to use the PaRSEC (Parallel Runtime Scheduling and Execution Controller) framework to execute a very simple parallel algorithm, specifically printing "HelloWorld". PaRSEC is a task parallel runtime environment designed for heterogeneous distributed systems, supporting dynamic dependency-based execution. This example shows the basic steps of using the PaRSEC framework for parallel computing through a very basic task.

## External Definitions and Includes
The code starts with **extern "C"** to wrap C header inclusions and function declarations, ensuring that they are correctly processed by a C++ compiler. It then includes **parsec.h**, which is the main header file for PaRSEC.

## Task Definition: HelloWorld
Next, a **HelloWorld** task is defined, featuring:

* **Execution Space**: The variable k serves as the identifier for the execution space, here with only one value 0. In more complex scenarios, k could iterate over a larger range to facilitate parallel execution.
* **Task Distribution**: The taskdist(k) determines which process (process/thread) will execute the task.
* **Input/Output Flows**: Each task needs at least one input flow, even if it's not used. In this example, a flow named A is defined, which reads a NULL value.

## Task Body
The task's body simply prints "HelloWorld" along with the value of the variable **k**. In this example, **k** is always 0.

## Main Function: main
Main Function will be analyzed in the following samples.