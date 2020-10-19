FSAfg
 
     DELTA_G*                            (double)          --(*)
     DISSOLUTION_FUNDAMENTAL_FREQUENCY   (double)          --(*)
     PRECIPITATION_FUNDAMENTAL_FREQUENCY (double)          --(*)

Simulation time. The following three commands are incompatible

     TARGET_TIME                         (double)           --(*)
     ESTIMATE_TIME					    --(*)
     TARGET_STEP					    --(*)

This command will be moved to CELL

     PERIODICITY                         (optional)A  (optional)B  (optional)C

This command will be moved to CELL. Initial value 0.0001

     DISTANCE_ACCURACY                   (double)                 --- distance threshold to group neighbours in a sligh diferent distance. 

An deprecated command that I might remove

     ACCURACY                            (double)                 ---only for unstucking simulations. the higher the number, the higher accuracy--  OBSOLETO       --(*)

Simulation in paralel and other "Control" parameters. This are not physical parameters. I will put them in 2 sections

    PARALLELIZE_SIMULATION              (int)cores             --(*)          
    LINEAL_SEARCH                                              --(*)
    SEED_BOX                            (int)                  
    SEED_SIMULATION                     (int)                   ---PARALLELIZE_SIMULATION & SEED_SIMULATION incompatible---     --(*)

OUTPUT control, another section

    INITIAL_KIMERA_STATE
    FINAL_KIMERA_STATE                                         --(*)


    DATA_ANALYSIS                       (int)                   --(*)
    MEAN_DISSOLVED_ANALYSIS             (int)                   --(*)
    LAYER_ANALYSIS                      (optional)A   (optional)B  (optional)C  (int)       --(*)

    BOX_FRAMES                          (int)                    --(*)
    SURFACE_FRAMES                      (int)                    --(*)

    SET_MASS                           (text)element       (double)mass           -- atomic mass units (a)            --(*)

    WORK_NAME                           (text)                   --(*)
