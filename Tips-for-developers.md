# Tips for ClPy developers

## Get OpenCL raw kernel source

Temporary files remain on `/tmp`

* Before ultima: `export CLPY_SAVE_PRE_KERNEL_SOURCE=1`
* After ultima=clCreateProgramWithSources's arg: `export CLPY_SAVE_CL_KERNEL_SOURCE=1`