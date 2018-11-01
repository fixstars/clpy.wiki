## Grid, Block -> Work Group, Work Item
See https://www.sharcnet.ca/help/index.php/Porting_CUDA_to_OpenCL .

`threadIdx.{x,y,z}` -> `get_local_id({0, 1, 2})`

`blockDim.{x,y,z}` -> `get_local_size({0, 1, 2})`

`blockIdx.{x,y,z}` -> `get_group_id({0, 1, 2})`

## Stuffs Related to CArray
### Function Arguments
`CArray<T, N> arr`  
-> `__global T* arr, CArray_N arr_info`

### Size Aquistion
`arr.size()`  
-> `arr_info.size_`

### Access by Index
`arr[I]`  
-> `arr[get_CArrayIndexI_N(&arr_info, I)]`

## Threads
`__syncthreads()`  
-> `barrier(CLK_LOCAL_MEM_FENCE)`