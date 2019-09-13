# PGI_ACC_TIME: mpi+openacc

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
