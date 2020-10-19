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

The positions of the different sites within the cell can be specified directly in the input file (useful in simple cases like the Kossel crystal), or they can be read from 

POSITION                           (text)element       (double)x        (double)y        (double)z      (double)occupancy			--(***)


    READ_POSITIONS_FROM_XYZ_FILE       (text)path_xyz_file
    READ_SYSTEM_FROM_KIMERA_FILE       (text)path_kimera_file