## Description(Solving RAW issue)
Read After Write (RAW), also known as a data hazard, is a common issue in parallel computing. It occurs when one task (or thread) is reading a data item at the same time another task is writing to the same data item. If the read operation is executed before the write operation completes, the read operation might obtain the old value of the data, not the updated one, leading to data inconsistency and incorrect computational results.

## Difference between Ex06 and Ex05
According to Ex06, a `TaskUpdate` task is introduced, specifically to modify the data broadcasted by the `TaskBcast` task. This introduces a potential Read After Write issue:
- The `TaskBcast` task first modifies the data (e.g., setting it to `k+1`) and then broadcasts it to both `TaskRecv` and `TaskUpdate` tasks.
- If `TaskRecv` reads the data before `TaskUpdate` executes, it will obtain the value set by `TaskBcast` (i.e., `k+1`).
- However, if `TaskUpdate` executes before or simultaneously with `TaskRecv` and modifies the data (e.g., setting it to `-k-1`), `TaskRecv` might read the value modified by `TaskUpdate` instead of the original value set by `TaskBcast`.

This change introduces the need for data dependencies and synchronization to ensure `TaskRecv` gets the correct data value. Solutions might include:
- Ensuring `TaskUpdate` completes execution before all related `TaskRecv` tasks.
- Introducing an explicit synchronization point between `TaskRecv` and `TaskUpdate` to avoid data conflict.






