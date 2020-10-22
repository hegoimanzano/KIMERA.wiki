FSAfg
 
     DELTA_G*                            (double)          --(*)
     DISSOLUTION_FUNDAMENTAL_FREQUENCY   (double)          --(*)
     PRECIPITATION_FUNDAMENTAL_FREQUENCY (double)          --(*)

Simulation time. The following three commands are incompatible

     TARGET_TIME                         (double)           --(*)
     ESTIMATE_TIME					    --(*)
     TARGET_STEP					    --(*)

An deprecated command that I might remove

     ACCURACY                            (double)                 ---only for unstucking simulations. the higher the number, the higher accuracy--  OBSOLETO       --(*)

Simulation in paralel and other "Control" parameters. This are not physical parameters. I will put them in 2 sections

    PARALLELIZE_SIMULATION              (int)cores             --(*)          
    LINEAL_SEARCH                                              --(*)
    SEED_BOX                            (int)                  
    SEED_SIMULATION                     (int)                   ---PARALLELIZE_SIMULATION & SEED_SIMULATION incompatible---     --(*)

