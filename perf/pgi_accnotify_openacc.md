# PGI_ACC_NOTIFY: mpi+openacc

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
