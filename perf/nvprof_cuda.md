## nvprof: mpi+cuda

* Load the [modulefiles](https://github.com/vkarak/Eurohack19/wiki/nvprof)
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