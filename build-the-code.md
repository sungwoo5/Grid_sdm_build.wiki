This is to use the latest Grid version as of 03/26/24 ([da593796123f99307b486350f8b2ef6ae7d2c375](https://github.com/paboyle/Grid/tree/da593796123f99307b486350f8b2ef6ae7d2c375))
# Source
* go to `./tioga/src`
* execute `get.sh` to download the source codes, and substitute `GaugeConfigurationMasked.h`. This basically substitute SU3 objects as SU(Nc) objects (SU3 -> FundamentalMatrices, SU3Adjoint -> AdjointMatrices) to hack the compilation error for Nc!=3. 
* GaugeConfigurationMasked.h was found not to be used for the mobius_HSDM run.

# Build Grid
* Go to `./tioga`
* Execute `build_all.sh`. This script will execute `build_lime.sh` and `build_grid.sh`. And the compilation log will be also printed into `log.lime, log.grid_Nc4`, and etcs.
* Each of `build_lime.sh` or `build_grid.sh` will first load modules by using `env.sh` script. This includes all the modules and environmental variables. 



# Build HMC for mobius_HSDM
* This is for the mobius HMC runs to generate SU(4) 1-flavor gauge configuration. 
* The script `build_all.sh` will also execute `./build_gauge_gen.sh` to install. The executable will be at `install/gauge_gen_Nc4/bin/dweofa_mobius_HSDM_v3`


# More details


## --enable-shm
In the configuration options for Grid, one can select the SHM allocation technique. 

### Tioga
For Tioga, for example, we used `--enable-shm=nvlink` (this name seems irrelevant to NVIDIA), and then the standard output will show the following in -N 2 -n 16 case:

     AcceleratorHipInit: ========================
     SharedMemoryMpi:  World communicator of size 16
     SharedMemoryMpi:  Node  communicator of size 8

### Lassen
On the other hand, for Lassen, we used `--enable-shm=no` as it becomes slightly (2.6%) faster in `Benchmark_dwf_fp32 --mpi 2.2.1.1 --grid 32.32.32.16` run compared to `--enable-shm=nvlink` build. 

     AcceleratorCudaInit: ================================================
     SharedMemoryMpi:  World communicator of size 4
     SharedMemoryMpi:  Node  communicator of size 1

With this disabled shm option, the code seems not distinguish the mpi ranks within the same node. Therefore, for example, the benchmark runs will not show flop/s per node value properly,

     [park49@lassen29:benchmarks]$ lrun -M '-gpu' -n 4 ./Benchmark_dwf_fp32 --mpi 2.2.1.1 --grid 32.32.32.16 --accelerator-threads 4 --shm 2048 --shm-mpi 1 -decomposition  --dslash-unroll --comms-concurrent --comms-overlap
     (...)
     Grid : Message : 17.520639 s : Deo mflop/s =   3.77578e+06
     Grid : Message : 17.520665 s : Deo mflop/s per rank   943946
     Grid : Message : 17.520676 s : Deo mflop/s per node   943946
     (...)

In other words, each MPI ranks are treated as separate nodes. However, this run still properly utilize GPU-aware MPI and GPUDirect (provided via nvlink for NVIDIA GPUs) as it will cause runtime error without `-M -gpu` option to use GPUDirect. If you don't want to use GPUDirect, one can bypass the runtime error by setting the environment variable `PAMI_IBV_DISABLE_SHMEM=1` as shown in this [quickstart guide](https://lc.llnl.gov/confluence/display/SIERRA/Quickstart+Guide), but it will significantly reduce the performance of the multi-rank MPI run.

## --enable-accelerator-aware-mpi
This configure option for Grid substitutes the deprecated option `--enable-accelerator-cshift` used in the old Grid version (06/15/23 [e3e1cc1](https://github.com/paboyle/Grid/commit/e3e1cc19620b8ee9834dfb35491ff6c36857d52c)). It is turned on by default. 
As explained above, turning off this feature will significantly affect the MPI performance. 

## cuda/11.2 for Lassen
* This cuda version is recommended in this relatively old threads, https://github.com/paboyle/Grid/issues/346
* Even though [the summit documentation](https://docs.olcf.ornl.gov/systems/summit_user_guide.html#unsupported-cuda-versions-do-not-work-with-gpu-aware-mpi) says the cuda version later than `cuda/11.0.3` is not officially supported for GPU-aware MPI, we checked `cuda/11.2` worked fine on the Lassen. 
* `cuda/11.8` didn't work with GPU-aware MPI. In other words, it can only work by turning off the GPUDirect `PAMI_IBV_DISABLE_SHMEM=1`, and then the performance becomes very bad. 
