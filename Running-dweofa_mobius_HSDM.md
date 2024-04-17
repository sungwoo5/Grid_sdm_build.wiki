# dweofa_mobius_HSDM

* [1-flavor Nc=4 mobius HMC](https://github.com/sungwoo5/Grid_sdm_build/blob/main/src/gauge_gen_Nc4/dweofa_mobius_HSDM_v3.cc) test run using an input [ip_hmc_mobius.xml](https://github.com/sungwoo5/Grid_sdm_build/blob/main/tioga/run_test/run_dweofa_mobius_HSDM/ip_hmc_mobius.xml)  

| Cluster  | Global lattice size | MPI | Time (s) <br>for a single HMC trajectory |   
|----------|-----|----------|-----| 
| Tioga | (16.16.16.8)  | -N 1 -n 8 (2.2.2.1)  | 54 | 
| Tioga | (32.32.32.16) | -N 2 -n 16 (2.2.2.2)  | 224 |
| Tioga | (32.32.32.16) | -N 1 -n 8 (2.2.2.1)  | 352 |
| Tioga | (64.64.64.16) | -N 1 -n 8 (2.2.2.1)  | 2412* |
| Tioga | (64.64.64.24) | -N 1 -n 8 (2.2.2.1)  | fail |
| Tioga | (64.64.64.32) | -N 1 -n 8 (2.2.2.1)  | fail |

(*) GPU memory usage increased to ~92% of the total node memory (64GB * 8), while CPU memory usage increased to ~45% of the total node memory (512GB)