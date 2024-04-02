# Benchmark runs


## Benchmark_ITT 
Comparison point (DWF4): average of runs for local volume 24^4 and 32^4  
Unit: TFlop/s per node  

| Cluster  | MPI |   Nc=4   | Nc=3
|----------|-----|--------------------------------------------------------| -- | 
| Ruby*     | -N 2 -n 4 (1.1.2.2)  | 0.37 | 0.32 | 
| Quartz*  | -N 2 -n 4 (1.1.2.2)  | 0.24 | 0.20 | 
| Tioga**  | -N 1 -n 4 (1.1.2.2)  | 5.8 |  5.1 | 

(*) Runs from Oliver's build, `/usr/workspace/lsd/witzel2/GRID-develop-2024-02-07`  
(**) Runs from this build. 

## Nc=3
Unit: TFlop/s per node
| Cluster  | MPI | Benchmark_ITT <br>   Comparison point (DWF4) <br>   |Benchmark_dwf_fp32 <br>   Comparison point (DWF4) <br>   |
|----------|-----|--------------------------------------------------------| -- | 
| Ruby*     | -N 2 -n 4 (1.1.2.2)  | 0.32 |
| Quartz*  | -N 2 -n 4 (1.1.2.2)  | 0.20 |
| Tioga**  | -N 1 -n 4 (1.1.2.2)  | 5.1 | 
