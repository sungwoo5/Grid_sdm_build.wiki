1-flavor Nc=4 mobius domain wall fermion HMC using the [code](https://github.com/sungwoo5/Grid_sdm_build/blob/main/src/gauge_gen_Nc4/dweofa_mobius_HSDM_v3.cc). 

# Time estimates
Note that the commit since 04/18/24 [commit](https://github.com/sungwoo5/Grid_sdm_build/commit/0b09977e31ab662d4c1ea3e10218341faa3d9dbb) uses time anti-periodic fermionic BC, {1,1,1,-1}. The tests in this section are being done with periodic BC using the commit before 04/18/24, but the code performance was not affected by BC. 

## Tioga and Lassen
* test run using an input [ip_hmc_mobius.xml](https://github.com/sungwoo5/Grid_sdm_build/blob/main/tioga/run_test/run_dweofa_mobius_HSDM/ip_hmc_mobius.xml)  
* Go to [tioga/run_test/run_dweofa_mobius_HSDM](https://github.com/sungwoo5/Grid_sdm_build/tree/main/tioga/run_test/run_dweofa_mobius_HSDM). Execute `flux_dwf_fp32.sh` in the allocated interactive node or submit the job `flux submit submit_dwf_fp32.sh`

| Cluster  | Global lattice size | MPI | local lattice | Time (s) <br>for a single HMC trajectory |   
|----------|-----|----------|-----| -----| 
| Tioga | (16.16.16.8)  | -N 1 -n 8 (2.2.2.1)  | (8.8.8.8)    | 54 | 
| Tioga | (32.32.32.16) | -N 2 -n 16 (2.2.2.2) | (16.16.16.8) | 224 |
| Tioga | (32.32.32.16) | -N 1 -n 8 (2.2.2.1)  | (16.16.16.16)| 352 |
| Tioga | (64.64.64.16) | -N 1 -n 8 (2.2.2.1)  | (32.32.32.16)=524288| 2412* |
| Tioga | (64.64.64.24) | -N 1 -n 8 (2.2.2.1)  | (32.32.32.24)| GPU out-of-mem |
| Tioga | (64.64.64.32) | -N 1 -n 8 (2.2.2.1)  | (32.32.32.32)| GPU out-of-mem |
| Lassen | (16.16.16.8)  | -N 1 -n 4 (2.2.1.1) | (8.8.16.8)   | 88 | 
| Lassen | (24.24.24.12) | -N 1 -n 4 (2.2.1.1) | (12.12.24.12)=41472| 250 | 
| Lassen | (24.24.24.24) | -N 1 -n 4 (2.2.1.1) | (12.12.24.24)=82944| GPU out-of-mem | 
| Lassen | (32.32.32.16) | -N 1 -n 4 (2.2.1.1) | (16.16.32.16)| GPU out-of-mem | 
| Lassen | (32.32.32.16) | -N 2 -n 8 (2.2.2.1) | (16.16.16.16)=65536| 383** | 
| Lassen | (32.32.32.24) | -N 2 -n 8 (2.2.2.1) | (16.16.16.24)| GPU out-of-mem | 
| Lassen | (32.32.32.32) | -N 2 -n 8 (2.2.2.1) | (16.16.16.32)| GPU out-of-mem | 

(*) Tioga GPU memory usage increased to ~92% of the total node memory (64GB * 8), while CPU memory usage increased to ~45% of the total node memory (512GB)

(**) Lassen GPU memory usage is ~90% (14679MiB / 16384MiB). The Tioga GPU has 4x more memory, but it could fit an 8x larger local volume (32, 32, 32, 16) in (*), and I don't know why.

## CPU cluster
* test run using an input [ip_hmc_mobius_cold.xml](https://github.com/sungwoo5/Grid_sdm_build/blob/main/tioga/run_test/run_dweofa_mobius_HSDM/ip_hmc_mobius_cold.xml)  (it's a cold start, different from a hot start one [ip_hmc_mobius.xml](https://github.com/sungwoo5/Grid_sdm_build/blob/main/tioga/run_test/run_dweofa_mobius_HSDM/ip_hmc_mobius.xml))
* From cpu_timing.xlsx from Nobuyuki on 04/15/2024
![](https://github.com/sungwoo5/Grid_sdm_build/assets/92406206/538a8b53-a782-4b01-a149-9703ea813b56)
![](https://github.com/sungwoo5/Grid_sdm_build/assets/92406206/6b2d3eb0-7829-409e-a3e2-30bb9e63541e)

node | task/node | openmp | mpi |  nconf/2h | Time(s)/traj
-- | -- | -- | -- | -- | -- 
2 | 2 | 24 | 2.2.1.1 | 12 | 550.502
2 | 4 | 12 | 2.2.2.1 | 12 | 565.967917
4 | 2 | 24 | 2.2.2.1 | 40 | 178.922578
4 | 2 | 12 | 2.2.2.2 | 28 | 256.158679
8 | 2 | 24 | 2.2.2.2 | 78 | 90.7078551
8 | 4 | 12 | 4.2.2.2 | 91 | 77.9610901
16 | 2 | 24 | 4.2.2.2 | 150 | 47.2628087
16 | 4 | 12 | 4.4.2.2 | 175 | 40.422236



# Checks

* Following is the list of Plaquette, Polyakov Loop, gauge configuration and random number checksum values from the 4 trajectories generated using [ip_hmc_mobius.xml](https://github.com/sungwoo5/Grid_sdm_build/blob/main/tioga/run_test/run_dweofa_mobius_HSDM/ip_hmc_mobius.xml), obtained from Tioga. 
* Lattice volume: `--grid 16.16.16.8`

## Anti-periodic
With time anti-periodic fermionic BC, {1,1,1,-1} used since 04/18/24 [commit](https://github.com/sungwoo5/Grid_sdm_build/commit/0b09977e31ab662d4c1ea3e10218341faa3d9dbb)

    Plaquette  [ 1 ] 0.2266545062336915
    Plaquette  [ 2 ] 0.319377155912955
    Plaquette  [ 3 ] 0.3718852355764415
    Plaquette  [ 4 ] 0.405971982109836
    Polyakov Loop  [ 1 ] (-0.0003557621981903712,-0.0007811992923042938)
    Polyakov Loop  [ 2 ] (0.002783941552329262,-0.004043689489547551)
    Polyakov Loop  [ 3 ] (0.0003983519236926988,0.002875096961195159)
    Polyakov Loop  [ 4 ] (-0.00187332480136498,-0.0007542669314529512)
    Written NERSC RNG STATE ./ckpoint_rng.1 checksum bd8360a0
    Written NERSC Configuration on ./ckpoint_lat.1 checksum 8483b1ab plaq 0.226655
    Written NERSC RNG STATE ./ckpoint_rng.2 checksum 1ab8d51b
    Written NERSC Configuration on ./ckpoint_lat.2 checksum 230e565d plaq 0.319377
    Written NERSC RNG STATE ./ckpoint_rng.3 checksum 9053177e
    Written NERSC Configuration on ./ckpoint_lat.3 checksum a8515ebc plaq 0.371885
    Written NERSC RNG STATE ./ckpoint_rng.4 checksum 5b31d160
    Written NERSC Configuration on ./ckpoint_lat.4 checksum 4e3deb9b plaq 0.405972

## (deprecated) Periodic
With time periodic fermionic BC, {1,1,1,1} used in this [previous commit](https://github.com/sungwoo5/Grid_sdm_build/commit/756f65f100dca03892a07660f8e0adc352fd7ba5)

    Plaquette  [ 1 ] 0.2266553594088255
    Plaquette  [ 2 ] 0.319389310535223
    Plaquette  [ 3 ] 0.3718960872204574
    Plaquette  [ 4 ] 0.4059028740223944
    Polyakov Loop  [ 1 ] (-0.0003634006300238682,-0.0007992391842426417)
    Polyakov Loop  [ 2 ] (0.002865897016621042,-0.004305925079169087)
    Polyakov Loop  [ 3 ] (0.0009661308552689528,0.003435632989716218)
    Polyakov Loop  [ 4 ] (-0.002526383871951586,-0.0007709003278384668)
    Written NERSC RNG STATE ./ckpoint_rng.1 checksum bd8360a0
    Written NERSC Configuration on ./ckpoint_lat.1 checksum 9671f5bd plaq 0.226655
    Written NERSC RNG STATE ./ckpoint_rng.2 checksum 1ab8d51b
    Written NERSC Configuration on ./ckpoint_lat.2 checksum 700c98da plaq 0.319389
    Written NERSC RNG STATE ./ckpoint_rng.3 checksum 9053177e
    Written NERSC Configuration on ./ckpoint_lat.3 checksum 855518e0 plaq 0.371896
    Written NERSC RNG STATE ./ckpoint_rng.4 checksum 5b31d160
    Written NERSC Configuration on ./ckpoint_lat.4 checksum 6e90b33a plaq 0.405903

