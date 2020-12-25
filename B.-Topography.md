All the possible features you can find in a mineral surface are named as surface topography. The mineral topography has been demostrated to play an important role in the dissolution rate and mechansims. Therefore, KIMERA gathers a list of commands as complete as possible to create topographical features. Indeed, there are several ways to obtain the same simulation system.

The resulting [simulation box](https://github.com/hegoimanzano/KIMERA/wiki/A.-Simulation-box) of the previous step of  is modified, removing or adding regions of atoms to create the s

In KIMERA we have several commands to create topograpical features as  

A qué le estamos llamando topo

### Dislocations 

From dissolution theory, we know that dislocations play a key role in the dissolution rate and dissolution mechanism. In KIMERA, the dislocations are represented as...
Dislocations can be set in the xy, xz, or yz planes.

For each dislocation, the position in the surface must be given, and the radius.
Two optional lines control the length of the dislocation, where does it start and where does it end (which must be the surface or another dislocation)

    ADD_XY_DISLOCATION                   (double)x    (double)y   (double)radius     
    (optional line) FROM_Z_TO_Z          (double)bot_z       (double)top_z 
    (optional line) ANGLE_XZ_ANGLE_YZ    (double)angle_xz    (double)angle_yz
                                                 
    ADD_XZ_DISLOCATION                   (double)x    (double)z   (double)radius     
    (optional line) FROM_Y_TO_Y          (double)bot_y       (double)top_y
    (optional line) ANGLE_XY_ANGLE_ZY    (double)angle_xz    (double)angle_yz
                                                 
    ADD_YZ_DISLOCATION                   (double)y    (double)z   (double)radius     
    (optional line) FROM_X_TO_X          (double)bot_x       (double)top_x
    (optional line) ANGLE_YX_ANGLE_ZX    (double)angle_yx    (double)angle_zx
  
The topography can be built using several shapes.                                             
    
    ADD_CUBE                            (double)x    (double)y    (double)z    (double)side       
    REMOVE_CUBE                         (double)x    (double)y    (double)z    (double)side
    DEFINE_INSOLUBLE_CUBE               (double)x    (double)y    (double)z    (double)side

    ADD_SPHERE                          (double)x    (double)y    (double)z    (double)radius 
    REMOVE_SPHERE                       (double)x    (double)y    (double)z    (double)radius 
    DEFINE_INSOLUBLE_SPHERE             (double)x    (double)y    (double)z    (double)radius 

    ADD_ELLIPSOID                       (double)x    (double)y    (double)z    (double)radiusx     (double)radiusy    (double)radiusz
    REMOVE_ELLIPSOID                    (double)x    (double)y    (double)z    (double)radiusx     (double)radiusy    (double)radiusz
    DEFINE_INSOLUBLE_ELLIPSOID          (double)x    (double)y    (double)z    (double)radiusx     (double)radiusy    (double)radiusz

    ADD_GENERAL_ELLIPSOID               (double)A    (double)B    (double)C    (double)D    (double)E   (double)F   (double)G   (double)H   (double)J   (double)K     --Ax^2+By^2+Cz^2+Dxy+Exz+Fyz+Gx+Hy+Jz+K<1 
    REMOVE_GENERAL_ELLIPSOID            (double)A    (double)B    (double)C    (double)D    (double)E   (double)F   (double)G   (double)H   (double)J   (double)K     --Ax^2+By^2+Cz^2+Dxy+Exz+Fyz+Gx+Hy+Jz+K<1
    DEFINE_INSOLUBLE_GENERAL_ELLIPSOID  (double)A    (double)B    (double)C    (double)D    (double)E   (double)F   (double)G   (double)H   (double)J   (double)K     --Ax^2+By^2+Cz^2+Dxy+Exz+Fyz+Gx+Hy+Jz+K<1


Define insoluble planes. General plane equation and the distance gives the width (half por arriba y half por abajo) This can be used to XXXX or xxxx: 

    DEFINE_INSOLUBLE_PLANE              (double)A    (double)B    (double)C    (double)D   (double)distance
    DEFINE_SOLUBLE_PLANE                (double)A    (double)B    (double)C    (double)D   (double)distance  DUPLICADO!!
    REMOVE_PLANE                        (double)A    (double)B    (double)C    (double)D   (double)distance
    ADD_PLANE                           (double)A    (doubl