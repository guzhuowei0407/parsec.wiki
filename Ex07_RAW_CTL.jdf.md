## Description
This example illustrates the Read After Write problem that might happen when anti-dependencies are present in the code. Each process broadcast an information to NB/2 tasks, and to a local task that updates the information. The new feature is adding control to set up the process of each task. In this example, we only introduce the usage of control flow, all other functionality was explained by previous example.

## Control Flow
### TaskRecv (Receiving Task)
- **CTL ctl -> ctl TaskUpdate(k)**: Control flow, ensuring this task is completed before executing `TaskUpdate(k)`.

### TaskUpdate Definition (Update Task)
- **CTL ctl <- ctl TaskRecv(k, 0 .. NB .. 2)**: Waits for all tasks using this data to be done with it before writing, addressing the RAW issue.

