The simulation box dimensions are defined by:

    DIMENSION_A                        (int)				--(**)
    DIMENSION_B                        (int)				--(**)
    DIMENSION_C                        (int)				--(**)

Then, inside the box, the uni cell is defined. The unit cell can 

    CELL_A                             (double)				--(**)
    CELL_B                             (double)				--(**)
    CELL_C                             (double)				--(**)

    CELL_ALPHA                         (double)				--(**)
    CELL_BETA                          (double)				--(**)
    CELL_GAMMA                         (double)				--(**)

Normally, dissolution simulations are done in slab models to mimic macroscopic surfaces, i.e. with periodic boundary conditions in x and y, making the reactive surface perpendicular to the z axis. In other cases we may want to simulate particles, and no Nevertheless, if part KIMERA is flexible,

This command will be moved to CELL

     PERIODICITY                         (optional)A  (optional)B  (optional)C

The positions of the different sites within the cell can be specified directly in the input file, useful in simple cases like the Kossel crystal:

    POSITION         (text)element       (double)x   (double)y   (double)z    (double)occupancy --(***)

The positions can also be read from external files with a simple xyz format (useful to load experimental crystal structures), or with the KIMERA format (to restart jobs or perform multiple simulations with different conditions on the same structure):    

    READ_POSITIONS_FROM_XYZ_FILE       (text)path_xyz_file
    READ_SYSTEM_FROM_KIMERA_FILE       (text)path_kimera_file

This command will be moved to CELL. Initial value 0.0001

     DISTANCE_ACCURACY                   (double)                 --- distance threshold to group neighbours in a sligh diferent distance. 
