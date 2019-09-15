Several tools are available on Piz Daint:

[//]: # (This is a comment NVPROF)

<details><summary>Nvidia nvprof</summary>
<p>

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

For further information check the documentation: 

* [user.cscs.ch](https://user.cscs.ch/computing/analysis/nvidia/#profiling) 
* [nvidia](https://docs.nvidia.com/cuda/profiler-users-guide/index.html#profiling-modes)
* [eurohack16](https://github.com/fomics/EuroHack16/blob/master/doc/getting_feedback_atEuroHack.pdf)

or read further:

[//]: # (--- NVPROF CUDA)

<details><summary>nvprof with mpi+cuda</summary>
<p>

* Load the modulefiles
* Compile and link your code with cuda
* Add nvprof to your jobscript

```
srun nvprof \
  -o nvprof.%h.%p.%q{SLURM_NODEID}.%q{SLURM_PROCID} \
  ./exe 2>&1
```
nvprof will generate 1 output file per mpi rank:
```
nvprof.nid03508.11812.0.0
nvprof.nid03509.7667.1.1
```

* Text report with nvprof:
```
nvprof -i nvprof.nid03508.11812.0.0
```

* A typical report will look like:
```
======== Profiling result:
            Type  Time(%)      Time     Calls       Avg       Min       Max  Name
 GPU activities:   46.13%  38.352ms         8  4.7940ms  4.7418ms  4.8599ms  void cuda::momenumAndEnergy
                   39.92%  33.189ms        84  395.11us     896ns  2.0940ms  [CUDA memcpy HtoD]
                   13.64%  11.341ms         8  1.4177ms  1.3868ms  1.4743ms  void cuda::density
                    0.31%  261.44us        40  6.5350us  5.8240us  12.608us  [CUDA memcpy DtoH]
      API calls:   76.98%  310.71ms        58  5.3571ms  2.6920us  308.81ms  cudaMalloc
                   21.58%  87.084ms       124  702.29us  10.153us  4.8844ms  cudaMemcpy
                    1.15%  4.6426ms        58  80.045us  3.0450us  803.70us  cudaFree
                    0.15%  586.09us         1  586.09us  586.09us  586.09us  cuDeviceTotalMem
                    0.07%  291.41us        16  18.213us  13.658us  34.499us  cudaLaunchKernel
                    0.07%  268.56us        97  2.7680us     105ns  109.25us  cuDeviceGetAttribute
                    0.01%  26.828us         1  26.828us  26.828us  26.828us  cuDeviceGetName
                    0.00%  3.9620us        16     247ns     167ns     416ns  cudaGetLastError
                    0.00%  2.5690us         1  2.5690us  2.5690us  2.5690us  cuDeviceGetPCIBusId
                    0.00%  1.3230us         3     441ns     119ns     736ns  cuDeviceGetCount
```

* Graphical report with nvvp (requires X11 or VNC or scp):

> nvvp &

> Menu -> Import

![Getting Started](https://raw.githubusercontent.com/wiki/vkarak/Eurohack19/perf/img/nvprof_cuda.png)
</p>
</details>

[//]: # (--- NVPROF OPENACC)

<details><summary>nvprof with mpi+openacc</summary>
<p>

* Load the modulefiles
* Compile and link your code with pgi and openacc
* Add nvprof to your jobscript

```
srun nvprof \
  -o nvprof.%h.%p.%q{SLURM_NODEID}.%q{SLURM_PROCID} \
  ./exe 2>&1
```
nvprof will generate 1 output file per mpi rank:
```
nvprof.nid03508.11813.0.0
nvprof.nid03509.7668.1.1
```

* Text report with nvprof:
```
nvprof -i nvprof.nid03508.11813.0.0
```

* A typical report will look like:
```
======== Profiling result:
No kernels were profiled.
No API activities were profiled.
            Type  Time(%)      Time     Calls       Avg       Min       Max  Name
 OpenACC (excl):   46.70%  75.119ms         8  9.3899ms  4.7630us  48.873ms  acc_enter_data@density.hpp:68
                   22.68%  36.487ms         4  9.1218ms  8.7652ms  10.113ms  acc_enter_data@density.hpp:84
                   20.51%  32.986ms         8  4.1233ms  4.1250us  7.4431ms  acc_wait@density.hpp:84
                    8.01%  12.880ms        12  1.0733ms  3.2630us  2.2892ms  acc_wait@density.hpp:68
                    0.68%  1.0907ms         1  1.0907ms  1.0907ms  1.0907ms  acc_device_init@density.hpp:68
                    0.47%  763.59us         4  190.90us  187.56us  192.88us  acc_wait@density.hpp:185
                    0.23%  371.98us        56  6.6420us  3.3560us  23.428us  acc_enqueue_upload@density.hpp:68
                    0.22%  352.62us        72  4.8970us  3.2370us  9.8350us  acc_enqueue_upload@density.hpp:84
                    0.14%  228.41us         8  28.551us  3.8130us  56.605us  acc_wait@density.hpp:111
                    0.08%  133.66us         4  33.414us  31.864us  36.421us  acc_exit_data@density.hpp:84
                    0.08%  123.56us         8  15.444us  7.2310us  34.105us  acc_exit_data@density.hpp:68
                    0.06%  91.815us        16  5.7380us  3.9610us  9.6590us  acc_enqueue_download@density.hpp:185
                    0.04%  60.579us         4  15.144us  14.281us  16.032us  acc_enqueue_launch@density.hpp:84 
                    (_ZN6sphexa3sph31computeMomentumAndEnergy_84_gpuId7SqPatchIdEEEvRKSt6vectorIiSaIiEERT0_)
```

* Graphical report with nvvp (requires X11 or VNC or scp):

> nvvp &

> Menu -> Import

![Getting Started](https://raw.githubusercontent.com/wiki/vkarak/Eurohack19/perf/img/nvprof_openacc.png)
</p>
</details>

[//]: # (--- NVPROF OPTIONS)

<details><summary>nvprof options</summary>
<p>

> nvprof --help

```
  -o,  --export-profile <filename>

Export the result file which can be imported later or opened by the NVIDIA
Visual Profiler.

    "%p" in the file name string is replaced with the process ID of the application being profiled.

    "%q{<ENV>}" in the file name string is replaced with the value of the
environment variable "<ENV>". If the environment variable is not set it is an
error.

    "%h" in the file name string is replaced with the hostname of the system.
By default, this option disables the summary output.
```

</p>
</details>

</p>
</details>

# Other tools

[//]: # (--- pgi_acctime_openacc)

<details><summary>PGI_ACC_TIME with mpi+openacc</summary>
<p>

* Load the modulefiles
* Compile and link your code with pgi and openacc
* separate the performance data into 1 file per mpi rank by using a wrapper script:

> cat tool.sh

```bash
#!/bin/bash
export PGI_ACC_TIME=1
./myexe $@ 2> `hostname`.$SLURM_NODEID.$SLURM_PROCID.rpt
```
and run your executable with:
```
chmod u+x tool.sh
srun ./tool.sh 
```
PGI_ACC_TIME will generate 1 output file per mpi rank:
```
nid04276.0.0.rpt
nid04277.1.1.rpt
```

A typical text report will look like:

> cat nid04276.0.0.rpt

```
Accelerator Kernel Timing data
density.hpp
  _ZN6sphexa3sph14computeDensityId7SqPatchIdEEEvRKSt6vectorIiSaIiEERT0_  NVIDIA  devicenum=0
    time(us): 13,927
    68: compute region reached 2 times
        68: kernel launched 2 times
            grid: [32000]  block: [128]
            elapsed time(us): total=4,580 max=2,300 min=2,280 avg=2,290
    68: data region reached 8 times
        68: data copyin transfers: 28
             device time(us): total=13,857 max=1,352 min=4 avg=494
        111: data copyout transfers: 4
             device time(us): total=70 max=25 min=7 avg=17
```
</p>
</details>




[//]: # (--- pgi_accnotify_openacc)

<details><summary>PGI_ACC_NOTIFY with mpi+openacc</summary>
<p>

* Load the modulefiles
* Compile and link your code with pgi and openacc
* separate the performance data into 1 file per mpi rank by using a wrapper script:

> cat tool.sh

```bash
#!/bin/bash
export PGI_ACC_NOTIFY=3
./myexe $@ 2> `hostname`.$SLURM_NODEID.$SLURM_PROCID.rpt
```
and run your executable with:
```
chmod u+x tool.sh
srun ./tool.sh 
```
PGI_ACC_NOTIFY will generate 1 output file per mpi rank:
```
nid03510.0.0.rpt
nid03511.1.1.rpt
```

A typical text report will look like:

> cat nid03510.0.0.rpt

```
launch CUDA kernel  file=density.hpp 
function=_ZN6sphexa3sph14computeDensityId7SqPatchIdEEEvRKSt6vectorIiSaIiEERT0_ 
line=68 device=0 threadid=1 num_gangs=32000 num_workers=1 vector_length=128
grid=32000 block=128 shared memory=1024
etc...

download CUDA data  file=density.hpp
function=_ZN6sphexa3sph14computeDensityId7SqPatchIdEEEvRKSt6vectorIiSaIiEERT0_ 
line=111 device=0 threadid=1 variable=bbox bytes=56
etc...

upload CUDA data  file=density.hpp
function=_ZN6sphexa3sph14computeDensityId7SqPatchIdEEEvRKSt6vectorIiSaIiEERT0_ 
line=68 device=0 threadid=1 variable=n bytes=8
etc...
```
</p>
</details>


[//]: # (--- COMPUTE_PROFILE)

<details><summary>COMPUTE_PROFILE</summary>
<p>

COMPUTE_PROFILE support has been dropped.
</p>
</details>


[//]: # (--- VAMPIR)

<details><summary>Score-P and Vampir</summary>
<p>

# Score-P and Vampir

* Score-P is a performance tool developed by the
[VI-HPS](http://www.vi-hps.org/tools/) Institute (Virtual Institute for High
Productivity Supercomputing). Vampir is a performance visualizer.

For further information check the documentation: 
* [user.cscs.ch](https://user.cscs.ch/computing/analysis/vihps/)
* [hands_on](https://www.vi-hps.org/cms/upload/material/tw15/CUDA_Hands_On.pdf)

or read further:

[//]: # (--- NVPROF CUDA+MPI)

<details><summary>Score-P/Vampir with mpi+cuda</summary>
<p>

To use Score-P with your cuda code on _Piz Daint_:
* Load the modulefiles (_Score-P/4.0-CrayGNU-18.08-cuda-9.1_)
* Compile and link your code with the tool (add scorep before the Cray compiler wrapper)
* Add the following variables to your jobscript:

```
export SCOREP_ENABLE_PROFILING=false
export SCOREP_ENABLE_TRACING=true
export SCOREP_CUDA_ENABLE=yes
```

More details with:

```
scorep-info config-vars --full 
```

* Graphical report with vampir (requires X11 or VNC or scp):

![Getting Started](https://raw.githubusercontent.com/wiki/vkarak/Eurohack19/perf/img/vampir_cuda.png)

</p></details>

[//]: # (--- NVPROF CUDA+OPENACC)

<details><summary>Score-P/Vampir with mpi+openacc</summary>
<p>

To use Score-P with your cuda code on _Piz Daint_:
* Load the modulefiles (_Score-P/4.0-CrayGNU-18.08-cuda-9.1_)
* Compile and link your code with the tool (add scorep before the Cray compiler wrapper)
* Add the following variables to your jobscript:

```
export SCOREP_ENABLE_PROFILING=false
export SCOREP_ENABLE_TRACING=true
export SCOREP_CUDA_ENABLE=yes
```

More details with:

```
scorep-info config-vars --full 
```

* Graphical report with vampir (requires X11 or VNC or scp):

![Getting Started](https://raw.githubusercontent.com/wiki/vkarak/Eurohack19/perf/img/vampir_cuda.png)

</p></details>

</p></details>

