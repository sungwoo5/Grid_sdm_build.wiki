This is to use the latest Grid version as of 03/26/24 ([da593796123f99307b486350f8b2ef6ae7d2c375](https://github.com/paboyle/Grid/tree/da593796123f99307b486350f8b2ef6ae7d2c375))
# Source
* go to `./tioga/src`
* execute `get.sh` to download the source codes, and substitute `GaugeConfigurationMasked.h`. This basically substitute SU3 objects as SU(Nc) objects (SU3 -> FundamentalMatrices, SU3Adjoint -> AdjointMatrices) to hack the compilation error for Nc!=3. 
* GaugeConfigurationMasked.h was found not to be used for the mobius_HSDM run.

# Build Grid and HMC for HSDM
* Go to `./tioga`
* Execute `build_all.sh`. This script will execute `build_lime.sh` and `build_grid.sh`. And the compilation log will be also printed into `log.lime, log.grid_Nc4`, and etcs.
* Each of `build_lime.sh` or `build_grid.sh` will first load modules by using `env.sh` script. This includes all the modules and environmental variables. 


## --enable-shm
In the configuration options for Grid, one can select the SHM allocation technique. For Tioga, we used --enable-shm=nvlink (although this name seems irrelevant to NVIDIA), and then 

     SharedMemoryMpi:  World communicator of size 8
     SharedMemoryMpi:  Node  communicator of size 8

## Build mobius_HSDM
* This is for the mobius HMC runs to generate SU(4) 1-flavor gauge configuration. 
* The script `build_all.sh` will also execute `./build_gauge_gen.sh` to install. The executable will be at `install/gauge_gen_Nc4/bin/dweofa_mobius_HSDM_v3`