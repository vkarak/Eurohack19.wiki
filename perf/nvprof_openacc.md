## nvprof: mpi+openacc

* Load the [modulefiles](https://github.com/vkarak/Eurohack19/wiki/nvprof)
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
