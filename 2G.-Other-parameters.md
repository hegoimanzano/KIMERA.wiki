Para sacar radio de giro.

    SET_MASS                           (text)element       (double)mass           -- atomic mass units (a)            --(*)

FSAfg
 
     DELTA_G*                            (double)          --(*)
     DISSOLUTION_FUNDAMENTAL_FREQUENCY   (double)          --(*)
     PRECIPITATION_FUNDAMENTAL_FREQUENCY (double)          --(*)

Simulation time. The following three commands are incompatible

     TARGET_TIME                         (double)           --(*)
     ESTIMATE_TIME					    --(*)
     TARGET_STEP			 (double)	    --(*)

Simulation in paralel and other "Control" parameters. This are not physical parameters. I will put them in 2 sections

    PARALLELIZE_SIMULATION              (int)cores             --(*) 

Linear search, otherwise automatically binay search
         
    LINEAL_SEARCH                                              --(*)

Seeds for the random processes. Seed simulation is the seed for KMC and seed box for random atomic sites in the simulation box

    SEED_BOX                            (int)                  
    SEED_SIMULATION                     (int)                   ---PARALLELIZE_SIMULATION & SEED_SIMULATION incompatible---     --(*)




     DISTANCE_ACCURACY                   (double)                 --- distance threshold to group neighbours in a sligh diferent distance. 

