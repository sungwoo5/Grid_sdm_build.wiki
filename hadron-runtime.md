* Tested on Tioga, 24^3*8, m=0.1, M5=1.8 (In lassen, the compilation error is not resolved yet..)
* Overall, not worth using 2 GPUs than 1 GPU 
  *  `Strange_Quark` (MDWF quark propagator inversion) is slightly faster with 2 GPUs
  *  `mres_Strange_Quark` (Ward identity meson 2pts) is much faster with 1 GPU
  *  `FlowObservables` (Wilson flow) is slightly faster with 1 GPU



# 1GPU

    ................ Memory management
    Memory: current total 743.5 MB / environment 217.7 MB / comms 2 GB / grid 217.7 MB / peak total 23.2 GB
    Garbage collection...
    Destroying object 'gauge'
    Destroying object 'flow_observables_tmp_Usmear'
    Memory: current total 743.5 MB / environment 1.7 MB / comms 2 GB / grid 1.7 MB / peak total 23.2 GB
    ---------------- Measurement time profile----------------
    Total measurement time: 340 s
    ................ Module breakdown
         Strange_Quark: 141.5 s (41.6%)
    mres_Strange_Quark: 111.1 s (32.7%)
      flow_observables: 83.92 s (24.7%)
           meson_pt_ll: 2.239 s (0.7%)
                 gauge: 758.4 ms (0.2%)
                 DWF_m: 322.9 ms (0.1%)
                    pt: 158.3 ms (0.0%)
              sink_000: 7.188 ms (0.0%)
                  CG_s: 10 us (0.0%)
    ................ Module type breakdown
           Grid::Hadrons::MFermion::GaugeProp: 141.5 s (41.6%)
    Grid::Hadrons::MContraction::WardIdentity: 111.1 s (32.7%)
       Grid::Hadrons::MGauge::FlowObservables: 83.92 s (24.7%)
           Grid::Hadrons::MContraction::Meson: 2.239 s (0.7%)
                Grid::Hadrons::MIO::LoadNersc: 758.4 ms (0.2%)
            Grid::Hadrons::MAction::MobiusDWF: 322.9 ms (0.1%)
                Grid::Hadrons::MSource::Point: 158.3 ms (0.0%)
            Grid::Hadrons::MSink::ScalarPoint: 7.188 ms (0.0%)
             Grid::Hadrons::MSolver::RBPrecCG: 10 us (0.0%)



# 2GPUs

    ................ Memory management
    Memory: current total 1.2 GB / environment 433.7 MB / comms 2 GB / grid 436.0 MB / peak total 12.0 GB
    Garbage collection...
    Destroying object 'meson_pt_ll'
    Destroying object 'Strange_Quark'
    Destroying object 'sink_000'
    Destroying object 'meson_pt_ll_tmp_c'
    Destroying object 'meson_pt_ll_tmp_q1Gq2'
    Memory: current total 996.3 MB / environment 864 KB / comms 2 GB / grid 3.1 MB / peak total 12.0 GB
    ---------------- Measurement time profile----------------
    Total measurement time: 410.3 s
    ................ Module breakdown
    mres_Strange_Quark: 181 s (44.1%)
         Strange_Quark: 138.1 s (33.7%)
      flow_observables: 89.72 s (21.9%)
                 gauge: 770.1 ms (0.2%)
           meson_pt_ll: 450.9 ms (0.1%)
                 DWF_m: 173.2 ms (0.0%)
                    pt: 84.73 ms (0.0%)
              sink_000: 6.54 ms (0.0%)
                  CG_s: 11 us (0.0%)
    ................ Module type breakdown
    Grid::Hadrons::MContraction::WardIdentity: 181 s (44.1%)
           Grid::Hadrons::MFermion::GaugeProp: 138.1 s (33.7%)
       Grid::Hadrons::MGauge::FlowObservables: 89.72 s (21.9%)
                Grid::Hadrons::MIO::LoadNersc: 770.1 ms (0.2%)
           Grid::Hadrons::MContraction::Meson: 450.9 ms (0.1%)
            Grid::Hadrons::MAction::MobiusDWF: 173.2 ms (0.0%)
                Grid::Hadrons::MSource::Point: 84.73 ms (0.0%)
            Grid::Hadrons::MSink::ScalarPoint: 6.54 ms (0.0%)
             Grid::Hadrons::MSolver::RBPrecCG: 11 us (0.0%)

