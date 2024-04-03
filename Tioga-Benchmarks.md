# Benchmark runs
* Tests with some of the benchmarks provided by Grid
* The old (06/15/23 [e3e1cc1](https://github.com/paboyle/Grid/commit/e3e1cc19620b8ee9834dfb35491ff6c36857d52c)) and new (this gpu build, 03/26/24 [da59379](https://github.com/paboyle/Grid/commit/da593796123f99307b486350f8b2ef6ae7d2c375)) versions of Grid software show no performance difference. 
* The number of OMP threads (CPU) has a negligible impact on the performance of GPU runs.

## Benchmark_ITT 
* Comparison point (DWF4): average of runs for local volume 24^4 and 32^4. 
* Weak scaling test: number of tasks and the problem size are increased but **the workload per task is constant**.
* The results are automatically taken with overlapped communications.
* Single precision

| Cluster  | MPI |   Nc=4<br>TFlop/s per node | Nc=3<br>TFlop/s per node|
|----------|-----|----------|-----| 
| Ruby^ | -N 2 -n 4 (1.1.2.2)  | 0.40 | 0.32 | 
| Ruby**  | -N 2 -n 4 (1.1.2.2)  | 0.37 | 0.32 | 
| Quartz**| -N 2 -n 4 (1.1.2.2)  | 0.24 | 0.20 | 
| Tioga*  | -N 1 -n 1 (1.1.1.1)  | 1.77 |  1.75 | 
| Tioga*  | -N 1 -n 2 (1.1.1.2)  | 3.23 |  2.92 | 
| Tioga*  | -N 1 -n 4 (1.1.2.2)  | 5.81 |  5.09 | 
| Tioga*  | -N 1 -n 8 (1.2.2.2)  | 10.5 |  8.88 | 
| Tioga*  | -N 2 -n 16 (2.2.2.2)  | 9.78 |  8.26 | 

(^) Runs from Nobuyuki's cpu build, `/usr/workspace/lsd/matsumoto5/su4_dm_grid_lsd`  
(**) Runs from Oliver's cpu build, `/usr/workspace/lsd/witzel2/GRID-develop-2024-02-07`  
(*) Runs from this gpu build. 

| Cluster  | MPI |   Nc=4<br>TFlop/s per task | Nc=4<br>efficiency | Nc=3<br>TFlop/s per task| Nc=3<br>efficiency |
|----------|-----|----------|-----|----------|-----| 
| Ruby^    | -N 2 -n 4 (1.1.2.2)  | 0.10| -  | 0.08 | - | 
| Ruby**   | -N 2 -n 4 (1.1.2.2)  | 0.092| -  | 0.08 | - | 
| Quartz**  | -N 2 -n 4 (1.1.2.2)  | 0.06 | -  | 0.05 | - |
| Tioga*  | -N 1 -n 1 (1.1.1.1)  | 1.77 | 1.00 | 1.75 | 1.00 | 
| Tioga*  | -N 1 -n 2 (1.1.1.2)  | 1.62 | 0.92 | 1.46 | 0.83 | 
| Tioga*  | -N 1 -n 4 (1.1.2.2)  | 1.45 | 0.82 | 1.28 | 0.73 | 
| Tioga*  | -N 1 -n 8 (1.2.2.2)  | 1.31 | 0.74 | 1.11 | 0.63 | 
| Tioga*  | -N 2 -n 16 (2.2.2.2)  | 1.22 | 0.69 | 1.03 | 0.58 | 

## Benchmark_dwf_fp32, strong scaling

* DomainWallFermion::DhopEO, specified full communication using overlapped Comms/Compute (`--comms-concurrent --comms-overlap`)
* Global lattice size: (32 32 32 16), fixed problem size

| Cluster  | MPI | Nc=4<br>TFlop/s per task | Nc=4<br>efficiency | Nc=3<br>TFlop/s per task   | Nc=3<br>efficiency   |
|----------|-----|------------------------|----------------------|-----|-----| 
| Ruby^   | -N 2 -n 4 (1.1.1.1) | - | - | 0.14 | - |
| Tioga*  | -N 1 -n 1 (1.1.1.1) | 1.67 | 1.00 | 1.34 | 1.00 |
| Tioga*  | -N 1 -n 2 (2.1.1.1) | 1.45 | 0.87 | 1.21 | 0.90 |
| Tioga*  | -N 1 -n 4 (2.2.1.1) | 1.22 | 0.73 | 0.96 | 0.72 |
| Tioga*  | -N 1 -n 8 (2.2.2.1) | 1.04 | 0.62 | 0.78 | 0.58 |

(^) Runs from Nobuyuki's cpu build, `/usr/workspace/lsd/matsumoto5/su4_dm_grid_lsd`  
(*) Runs from this gpu build. 


# dweofa_mobius_HSDM

* [1-flavor Nc=4 mobius HMC](https://github.com/sungwoo5/Grid_sdm_build/blob/main/tioga/install/gauge_gen_Nc4/src/dweofa_mobius_HSDM_v3.cc) test run using an input [ip_hmc_mobius.xml](https://github.com/sungwoo5/Grid_sdm_build/blob/main/tioga/run_test/run_dweofa_mobius_HSDM/ip_hmc_mobius.xml)  

| Cluster  | Global lattice size | MPI | Time (s) <br>for a single HMC trajectory |   
|----------|-----|----------|-----| 
| Tioga* | (16.16.16.8)  | -N 1 -n 8 (2.2.2.1)  | 54 | 
| Tioga* | (32.32.32.16) | -N 2 -n 16 (2.2.2.2)  | 224 |
| Tioga* | (32.32.32.16) | -N 1 -n 8 (2.2.2.1)  | 352 |
| Tioga* | (64.64.64.16) | -N 1 -n 8 (2.2.2.1)  | 2412* |
| Tioga* | (64.64.64.24) | -N 1 -n 8 (2.2.2.1)  | fail |
| Tioga* | (64.64.64.32) | -N 1 -n 8 (2.2.2.1)  | fail |

(*) GPU memory usage increased to ~92% of the total node memory (64GB * 8), while CPU memory usage increased to ~45% of the total node memory (512GB)