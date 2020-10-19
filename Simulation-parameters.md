FSAfg
 
     DELTA_G*                            (double)          --(*)
     DISSOLUTION_FUNDAMENTAL_FREQUENCY   (double)          --(*)
     PRECIPITATION_FUNDAMENTAL_FREQUENCY (double)          --(*)

TARGET_TIME                         (double)              ---TARGET_TIME & ESTIMATE_TIME & TARGET_STEP incompatible---          --(*)
ESTIMATE_TIME					--(*)
TARGET_STEP					    --(*)

PERIODICITY                         (optional)A  (optional)B  (optional)C

DISTANCE_ACCURACY                   (double)                 --- distance threshold to group neighbours in a sligh diferent distance. Initial value 0.0001

ACCURACY                            (double)                 ---only for unstucking simulations. the higher the number, the higher accuracy--  OBSOLETO       --(*)

PARALLELIZE_SIMULATION              (int)cores             --(*)          

LINEAL_SEARCH                                              --(*)

INITIAL_KIMERA_STATE
FINAL_KIMERA_STATE                                         --(*)

SEED_BOX                            (int)                  
SEED_SIMULATION                     (int)                   ---PARALLELIZE_SIMULATION & SEED_SIMULATION incompatible---     --(*)

DATA_ANALYSIS                       (int)                   --(*)
MEAN_DISSOLVED_ANALYSIS             (int)                   --(*)
LAYER_ANALYSIS                      (optional)A   (optional)B  (optional)C  (int)       --(*)

BOX_FRAMES                          (int)                    --(*)
SURFACE_FRAMES                      (int)                    --(*)

SET_MASS                           (text)element       (double)mass           -- atomic mass units (a)            --(*)

WORK_NAME                           (text)                   --(*)
