# Benchmark runs


## Benchmark_ITT 
Comparison point (DWF4): average of runs for local volume 24^4 and 32^4
(Weak scaling: number of processors and the problem size are increased but the workload per task is constant)  
Unit: TFlop/s per node  

| Cluster  | MPI |   Nc=4   | Nc=3|
|----------|-----|----------|---| 
| Ruby*    | -N 2 -n 4 (1.1.2.2)  | 0.37 | 0.32 | 
| Quartz*  | -N 2 -n 4 (1.1.2.2)  | 0.24 | 0.20 | 
| Tioga**  | -N 1 -n 4 (1.1.2.2)  | 5.8  |  5.1 | 
| Tioga**  | -N 1 -n 8 (1.2.2.2)  | 10.5 |  8.9 | 


(*) Runs from Oliver's cpu build, `/usr/workspace/lsd/witzel2/GRID-develop-2024-02-07`  
(**) Runs from this gpu build. 

