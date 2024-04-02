# Benchmark runs
## Remarks
* The old (06/15/23 [e3e1cc1](https://github.com/paboyle/Grid/commit/e3e1cc19620b8ee9834dfb35491ff6c36857d52c)) and new (this gpu build, 03/26/24 [da59379](https://github.com/paboyle/Grid/commit/da593796123f99307b486350f8b2ef6ae7d2c375)) versions of Grid software show no performance difference. 
## Benchmark_ITT 
Comparison point (DWF4): average of runs for local volume 24^4 and 32^4
Unit: TFlop/s per node  

| Cluster  | MPI |   Nc=4   | Nc=3|
|----------|-----|----------|-----| 
| Ruby*    | -N 2 -n 4 (1.1.2.2)  | 0.37 | 0.32 | 
| Quartz*  | -N 2 -n 4 (1.1.2.2)  | 0.24 | 0.20 | 
| Tioga**  | -N 1 -n 4 (1.1.2.2)  | 5.8  |  5.1 | 
| Tioga**  | -N 1 -n 8 (1.2.2.2)  | 10.5 |  8.9 | 


(*) Runs from Oliver's cpu build, `/usr/workspace/lsd/witzel2/GRID-develop-2024-02-07`  
(**) Runs from this gpu build. 
Weak scaling test: number of tasks and the problem size are increased but the workload per task is constant.


