# Nvidia nvprof

* NVIDIA nvprof is CUDA standard performance tool. 

To use nvprof on _Piz Daint_, load the cudatoolkit:

```c
module load craype-accel-nvidia60
module swap cudatoolkit/9.2.148_3.19-6.0.7.1_2.1__g3d9acc8

nvprof -V
    nvprof: NVIDIA (R) Cuda command line profiler
    Copyright (c) 2012 - 2018 NVIDIA Corporation
    Release version 9.2.148 (21)
```

For further information, read further:
* [nvprof with MPI+CUDA](https://github.com/vkarak/Eurohack19/wiki/nvprof_cuda)
* [nvprof with MPI+OPENACC](https://github.com/vkarak/Eurohack19/wiki/nvprof_openacc)

or check the documentation: 
* [user.cscs.ch](https://user.cscs.ch/computing/analysis/nvidia/#profiling) 
* [nvidia](https://docs.nvidia.com/cuda/profiler-users-guide/index.html#profiling-modes)

## nvprof options

> nvprof --help

```
  -o,  --export-profile <filename>

Export the result file which can be imported later or opened by the NVIDIA
Visual Profiler.

    "%p" in the file name string is replaced with the process ID of the application being profiled.

    "%q{<ENV>}" in the file name string is replaced with the value of the
environment variable "<ENV>". If the environment variable is not set it's an
error.

    "%h" in the file name string is replaced with the hostname of the system.
By default, this option disables the summary output.
```