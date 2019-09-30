Several debugging tools are available on Piz Daint:

[//]: # (This is a comment DDT)

<details><summary>ARM Forge/DDT</summary>
<p>

# ARM DDT

* DDT provides source-level debugging of Fortran, C, and C++ codes. It can be
used for debugging serial, multi-threaded (OpenMP), multi-process (MPI) and
accelerator based (Cuda, OpenACC) programs. It can be executed either as a
graphical user interface (ddt --connect client mode) or from the command-line
(ddt --offline mode).

To use ddt on _Piz Daint_, load the modulefile:

```c
module load craype-accel-nvidia60
module swap cudatoolkit/9.2.148_3.19-6.0.7.1_2.1__g3d9acc8
module load ddt/19.1.3-Suse-12.0

ddt -v
    Arm DDT
    Part of Arm Forge. Copyright (c) 2002-2019 Arm Limited (or its affiliates).
    All rights reserved.
    Version: 19.1.3
```

For further information check the documentation: 

* [download](https://developer.arm.com/tools-and-software/server-and-hpc/arm-architecture-tools/downloads/download-arm-forge)
* [user.cscs.ch](https://user.cscs.ch/computing/analysis/)
* [eurohack18](https://github.com/fomics/EuroHack18/blob/master/debugGPUCodesDaint.pdf)

or read further:

[//]: # (--- DDT CUDA)

<details><summary>ddt with mpi+cuda</summary>
<p>

* Install the client on your laptop
* Load the modulefiles
* Compile and link your code with cuda: `nvcc -G` and `CC -g`
* Add ddt to your jobscript

```
ddt --connect srun ./exe
```

Start the ddt client on your laptop and use it to connect to Piz Daint:
![ddtTunnel](https://raw.githubusercontent.com/wiki/vkarak/Eurohack19/debug/img/ddt_tunnel.png)

Launch the debugging session:
![ddtcudarun](https://raw.githubusercontent.com/wiki/vkarak/Eurohack19/debug/img/ddt_run.png)

ddt will stop in the first cuda kernel reached:
![ddtcudabkp](https://raw.githubusercontent.com/wiki/vkarak/Eurohack19/debug/img/ddt_cuda_breakpoint.png)

start debugging your cuda code:
![ddtcudakernel](https://raw.githubusercontent.com/wiki/vkarak/Eurohack19/debug/img/ddt_cuda_kernel.png)

</p>
</details>



[//]: # (--- DDT OPENACC)

<details><summary>ddt with mpi+openacc</summary>
<p>

* Install the client on your laptop
* Load the modulefiles

```
module load daint-gpu
module unload PrgEnv-cray
module load PrgEnv-pgi
module load craype-accel-nvidia60
module load ddt/19.1.3-Suse-12.0
module unload cudatoolkit
module load cudatoolkit/9.2.148_3.19-6.0.7.1_2.1__g3d9acc8
export CRAYPE_LINK_TYPE=dynamic
export OMP_NUM_THREADS=1
export ALLINEA_FORCE_CUDA_VERSION=9.2
export PATH=/opt/cray/pe/cce/8.7.3/binutils/x86_64/bin:$PATH

CC -std=c++14 -g -O1 -acc -ta=tesla:cc60,debug sqpatch.cpp
```

* Compile and link your code with cuda: `CC -g`
* Add ddt to your jobscript

```
ddt --connect srun ./exe
```

![ddtopenacc](https://raw.githubusercontent.com/wiki/vkarak/Eurohack19/debug/img/ddt_openacc.png)

</p>
</details>

