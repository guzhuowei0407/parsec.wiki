## 1D Stencil Computation:
In 1D Stencil computation, the principle involves iterative updates on a one-dimensional array, where the new value of each element depends on its own value and the values of its adjacent elements. In a parallel computing environment, the array is typically divided into multiple subregions, each handled by a parallel process(or thread).

## The Purpose of 1D Stencil:
Stencil computations are well-suited for High-Performance Computing(HPC) environments primarily due to their inherent high parallelism and capability to handle large datasets. The purpose of applying stencil computations in HPC is to accelerate complex scientific, engineering, and data analysis tasks, enabling the processing and simulation of practical problems within a reasonable timeframe.

### Definition of Parameters:

- **`@param [out] A0`**: Output data
  - **Data Copied to `A0`**: Before each iteration starts, the `CORE_copydata_stencil_1D` function is called to copy the boundary data from adjacent data blocks into the ghost regions of `A0`. This ensures that boundary data is up-to-date for local computations.
  - **Computing with `A0`**: Subsequently, stencil computations are performed based on the complete data in `A0`, including the ghost regions, to update the value of each element. This process covers the update of boundary elements, ensuring accuracy across the computation.
  - **Output Results**: After iterations, `A0` contains the complete updated data of the current data block, including boundary elements that have been accurately updated to reflect boundary conditions.

- **`@param [in] AL`**: Left input data
  - Represents the data from the neighboring data block on the left side of the current process's data block. It's used to update the left ghost region of `A0`.

- **`@param [in] AR`**: Right input data
  - Similar to `AL`, this parameter represents the data from the neighboring data block on the right side of the current process's data block. It's used to update the right ghost region of `A0`.

- **`@param [in] MB`**: Row tile size
  - Specifies the size (number of elements) of each tile in the row dimension. In the context of 1D stencil, it could represent the segment length or number of rows being processed if applied in a multi-dimensional context.

- **`@param [in] NB`**: Column tile size
  - For a 1D stencil operation, this parameter specifies the total size (number of elements) of the data block (including the ghost regions) that the current process is responsible for. The total size should be `NB + 2R` if we calculate the column size and also include `R`.

- **`@param [in] myrank`**: My rank
  - Represents the rank (identifier) of the current process in the parallel computing environment. It's used to identify the process itself within a distributed computing setup.

- **`@param [in] rank_L`**: Rank of left neighbor
  - Represents the rank (identifier) of the neighboring process to the left of the current process. It's used for identifying which process to communicate with for receiving the left input data (`AL`).

- **`@param [in] rank_R`**: Rank of right neighbor
  - Similarly, this parameter represents the rank (identifier) of the neighboring process to the right of the current process. It's used for identifying which process to communicate with for receiving the right input data (`AR`).

- **`@param [in] R`**: Radius of ghost region
  - Specifies the width (number of elements) of the ghost regions on each side of the data block. It determines how much data from neighboring blocks is needed for updates at the boundaries. The radius covers adjacent elements and potentially their adjacent elements, depending on the value of `R`.

- **`@param [in] n`**: Column index
  - In the context of 1D stencil, this parameter could represent the current position or segment being processed. It's used to determine the specific part of the data block being updated.

- **`@param [in] n_max`**: Max column index
  - Specifies the maximum allowable column index or the total number of columns/data segments being processed across all processes. It's used to ensure that the process does not attempt to access or update data beyond the allocated range.

## CORE_copydata_stencil_1D Function

This function is designed for handling ghost region data in 1D Stencil computations. Its primary goal is to copy the boundary data from the left and right neighboring data blocks into the current processing unit's data block in a parallel computing environment. This facilitates the calculation of boundary elements.

## Code Logic

### Calculate the Local Data displacement
- **Local Data Processing**:This setup is designed for local data processing, where each data segment, referred to the tile, is assigned the same rank identifier (rank_ID), which all of the rank_ID is 0 in the below graph. This implies that all the tiles are processed sequentially within a single thread. There is the communication between the current one and its neighbours. 
![image](https://github.com/guzhuowei0407/parsec/assets/157058428/f8aa7457-72e0-4f01-866a-1ee441a7a87a)


- **Condition1**: If `my_rank == rank_L`, then `disp_AL = MB * (NB - 2 * R)`.
- **Calculate AL boundry data position and copy to A0**: The above diagram illustrates the initial position of pointers calculated through `MB*(NB-2R)` (The initial pointer positions are represented by blue dots, with dashed lines extending to a solid line on the right.). After setting the data size required for memcpy to copy, it is possible to obtain the boundary data of AL, which is then copied into A0 for storage in the ghost region. 

- **Condition2**: If `my_rank == rank_R`, then `disp_AR = MB * R`.
- **Calculate AR boundry data position and copy to A0**: The above diagram illustrates the initial position of pointers calculated through `MB*R` (The initial pointer positions are represented by blue dots, with solid lines extending to a dashed line on the right.). After setting the data size required for memcpy to copy, it is possible to obtain the boundary data of AR, which is then copied into A0 for storage in the ghost region. 

### Calculate the Remote Data Displacement
- **Remote Data Processing**: This setup is designed for remote data processing, where each data segment, referred to the tile, is assigned the different rank identifier (rank_ID). Adjacent tiles do not require extra communication interaction, as all data can be directly obtained from the ghost region, eliminating the need for the current tile to access data from neighboring tiles.
![image](https://github.com/guzhuowei0407/parsec/assets/157058428/97162323-b22a-4358-b542-375368953392)


- **Condition1**: If `my_rank != rank_L`, then `disp_AL = 0`.
- **Condition2**: If `my_rank != rank_R`, then `disp_AR = 0`.
- **Calculate disp_AL and disp_AR**: When the rank_ID equals 2, the current tile does not need to access data from the adjacent tiles on the left or right. Instead, it can directly access AL and AR located below (here referring to the ghost region), which is why the values of disp_AL and disp_AR are 0. During each data transmission, the code below has already placed the boundary data from the left and right neighbors into the corresponding positions in the A0 memory by calculating location information. The boundary data of the corresponding size can be directly obtained using the memcpy method (from within A0), eliminating the need to calculate displacement values similar to MB*(NB-2R).


## Initialize variables

- **`descA`**: Represents a descriptor for a tiled matrix, where `lmt` indicates the number of blocks in the row direction, and `lnt` indicates the number of blocks in the column direction. Here, `descA` is a pointer to a `parsec_tiled_matrix_t` type, which is used in PaRSEC to describe a distributed matrix.

- **`iter`**: The number of iterations, indicating how many rounds of Stencil computation should be executed.

- **`R`**: The radius of the ghost region, indicating how many boundary elements each data block needs to copy from its neighboring blocks for local computation.

### Task Definition

- **`task(t, n)`**: Defines a task where `t` varies from 0 to `iter`, representing the iteration rounds; `n` varies from 0 to `descA->lnt-1`, representing the column indices in the matrix.

- **`myrank`**: The rank of the current processing unit.

- **`rank_L` and `rank_R`**: Calculate the ranks of the left and right neighbors, respectively. The `rank_neighbor` function is used to compute based on the position of the current block and the distribution of the matrix.

### Data Read Operations

- **`READ AL <- (t > 0 && n > 0)? A task(t-1, n-1): NULL`**:
  - This line defines a conditional read operation attempting to fetch data from the left neighbor (`AL`). This operation is executed only if it is not the first iteration (`t > 0`) and the current processing is not on the first column (`n > 0`).
  - `A task(t-1, n-1)` signifies reading data from the previous timestep (`t-1`) and one column to the left (`n-1`).
  - If the conditions are not met, i.e., it is the first iteration or the first column, this operation will not execute (returns `NULL`), as the first column has no left neighbor.

- **`READ AR <- (t > 0 && n < descA->lnt-1)? A task(t-1, n+1): NULL`**:
  - Similarly, this line attempts to read data from the right neighbor (`AR`), under the condition that it is not the first iteration and not processing the last column.
  - `A task(t-1, n+1)` indicates reading data from the previous timestep but one column to the right (`n+1`).

- **`READ A0 <- (t > 0)? A task(t-1, n): NULL`**:
  - This operation fetches data from the same column (`n`) of the previous timestep (`t-1`) in every iteration except the first.
  - This ensures that each timestep has the opportunity to compute based on the data from the previous step.

### Data Read-Write Dependencies

- **`RW A <- descA(m, n)`**:
  - This line defines which data the current task will read-write (`RW`). `descA(m, n)` specifies the current data block to operate on.

- **Data Transfer Dependencies**:
  - `-> (t < iter)? A0 task(t+1, n)`: Indicates that upon completion of the current task, data will be passed to the task of the next timestep (`t+1`) for the same column (`n`). This is a fundamental step in the iterative process.
  - `-> (t < iter && n > 0 )? AR task(t+1, n-1)`: If the current task is not in the last iteration and not in the first column, upon completion, data will be passed to the left column task of the next timestep.
  - `-> (t < iter && n < descA->lnt-1)? AL task(t+1, n+1)`: Similarly, if the current task is not in the last iteration and not in the last column, upon completion, data will be passed to the right column task of the next timestep.

### Body Variable Definitions and Conditions

- `int nb = (n == descA->lnt-1) ? parsec_imin(descA->nb, descA->ln-(descA->lnt-1)*descA->nb): descA->nb;`
  - This line of code defines a local variable `nb`, which represents the actual width of the data block or column being processed. This is because, at the far right of the matrix or array, the width of the last data block may not equal the width of other blocks (`descA->nb`).
  - If `n` (the current column index being processed) equals `descA->lnt-1` (the index of the last column), `nb` is calculated using the `parsec_imin` function, which returns the smaller of two values, ensuring not to exceed the actual width of the matrix.
  - Otherwise, `nb` equals the standard block width `descA->nb`.

- `if( t > 0 ) { ... }`
  - This conditional ensures that the block of code inside it is executed only in iterations after the first one. This is typically because some initialization operations might be required before the first iteration, which do not need to be repeated.

### Core Operations

- `CORE_copydata_stencil_1D(A0, AL, AR, descA->mb, descA->nb, myrank, rank_L, rank_R, R, n, descA->lnt-1);`
  - This function call is for copying the necessary data from the ghost regions of the left and right neighbors into the current processing unit's data block. This step is key in handling boundary data dependencies in parallel Stencil computations.
  - The passing of parameters ensures the function can access all necessary contextual information, including the position, size of the current block, information about the neighbors, and the size of the ghost region.

- `CORE_stencil_1D(A, A0, weight_1D, descA->mb, nb, descA->mb, R);`
  - This function performs the actual Stencil computation, updating the value of each element in the current data block. It utilizes multiple parameters, including the current block, ghost region data, and Stencil weights.
  - The `nb` parameter here ensures the function can correctly handle the edge of the matrix, i.e., when the current block is the last one, which may have a different width.



