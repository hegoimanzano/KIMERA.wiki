//////////////////////////////////////////////////
///////////CHANGE_TYPE OF INITIAL BOX/////////////   --(***)  (All of the rest)

Cambia todos los atomos por el que le digas en un plano, cubo, esfera, elipsoide... CAmbiar una dislocación implica crear dislocación pero de otros elementos

    CHANGE_AB_PLANE_TYPE                            (int)pos_cell_a   (int)pos_cell_b   (int)pos_cell_c   (int)length_a   (int)length_b    (text)final_atom_type      --pos_cell start at 0
    CHANGE_AC_PLANE_TYPE                            (int)pos_cell_a   (int)pos_cell_b   (int)pos_cell_c   (int)length_a   (int)length_c    (text)final_atom_type      --pos_cell start at 0
    CHANGE_BC_PLANE_TYPE                            (int)pos_cell_a   (int)pos_cell_b   (int)pos_cell_c   (int)length_b   (int)length_c    (text)final_atom_type      --pos_cell start at 0

    CHANGE_CUBE_TYPE                               (double)x    (double)y    (double)z    (double)side  (text)final_atom_type

    CHANGE_XY_DISLOCATION_TYPE                     (double)x    (double)y   (double)radius  (text)final_atom_type  
                                                    (optional line) FROM_Z_TO_Z          (double)bot_z       (double)top_z
                                                    (optional line) ANGLE_XZ_ANGLE_YZ    (double)angle_xz    (double)angle_yz

    CHANGE_XZ_DISLOCATION_TYPE                     (double)x    (double)z   (double)radius   (text)final_atom_type   
                                                    (optional line) FROM_Y_TO_Y          (double)bot_y       (double)top_y
                                                    (optional line) ANGLE_XY_ANGLE_ZY    (double)angle_xz    (double)angle_yz

    CHANGE_YZ_DISLOCATION_TYPE                     (double)y    (double)z   (double)radius   (text)final_atom_type   
                                                   (optional line) FROM_X_TO_X          (double)bot_x       (double)top_x
                                                   (optional line) ANGLE_YX_ANGLE_ZX    (double)angle_yx    (double)angle_zx

    CHANGE_PLANE_TYPE                              (double)A    (double)B    (double)C    (double)D   (double)distance   (text)final_atom_type
    CHANGE_SPHERE_TYPE                             (double)x    (double)y    (double)z    (double)radius  (text)final_atom_type
    CHANGE_ELLIPSOID_TYPE                          (double)x    (double)y    (double)z    (double)radiusx     (double)radiusy    (double)radiusz    (text)final_atom_type
    CHANGE_GENERAL_ELLIPSOID_TYPE                  (double)A    (double)B    (double)C    (double)D    (double)E   (double)F   (double)G   (double)H   (double)J   (double)K    (text)final_atom_type    --Ax^2+By^2+Cz^2+Dxy+Exz+Fyz+Gx+Hy+Jz+K<1


Es igual que lo anterior pero si ya hay especies A B le dices que cambie una de ellas

    CHANGE_AB_PLANE_TYPE_TO_TYPE                   (text)atom_type  (int)pos_cell_a   (int)pos_cell_b   (int)pos_cell_c   (int)length_a   (int)length_b    (text)final_atom_type      --pos_cell start at 0
    CHANGE_AC_PLANE_TYPE_TO_TYPE                   (text)atom_type  (int)pos_cell_a   (int)pos_cell_b   (int)pos_cell_c   (int)length_b   (int)length_c    (text)final_atom_type      --pos_cell start at 0
    CHANGE_BC_PLANE_TYPE_TO_TYPE                   (text)atom_type  (int)pos_cell_a   (int)pos_cell_b   (int)pos_cell_c   (int)length_a   (int)length_c    (text)final_atom_type      --pos_cell start at 0

    CHANGE_CUBE_TYPE_TO_TYPE                       (text)atom_type  (double)x    (double)y    (double)z    (double)side  (text)final_atom_type

    CHANGE_XY_DISLOCATION_TYPE_TO_TYPE             (text)atom_type  (double)x    (double)y   (double)radius  (text)final_atom_type  
                                                    (optional line) FROM_Z_TO_Z          (double)bot_z       (double)top_z
                                                    (optional line) ANGLE_XZ_ANGLE_YZ    (double)angle_xz    (double)angle_yz

    CHANGE_XZ_DISLOCATION_TYPE_TO_TYPE             (text)atom_type  (double)x    (double)z   (double)radius   (text)final_atom_type   
                                                    (optional line) FROM_Y_TO_Y          (double)bot_y       (double)top_y
                                                    (optional line) ANGLE_XY_ANGLE_ZY    (double)angle_xz    (double)angle_yz

    CHANGE_YZ_DISLOCATION_TYPE_TO_TYPE             (text)atom_type  (double)y    (double)z   (double)radius   (text)final_atom_type   
                                                   (optional line) FROM_X_TO_X          (double)bot_x       (double)top_x
                                                   (optional line) ANGLE_YX_ANGLE_ZX    (double)angle_yx    (double)angle_zx

    CHANGE_PLANE_TYPE_TO_TYPE                      (text)atom_type  (double)A    (double)B    (double)C    (double)D   (double)distance   (text)final_atom_type
    CHANGE_SPHERE_TYPE_TO_TYPE                     (text)atom_type  (double)x    (double)y    (double)z    (double)radius  (text)final_atom_type
    CHANGE_ELLIPSOID_TYPE_TO_TYPE                  (text)atom_type  (double)x    (double)y    (double)z    (double)radiusx     (double)radiusy    (double)radiusz    (text)final_atom_type
    CHANGE_GENERAL_ELLIPSOID_TYPE_TO_TYPE          (text)atom_type  (double)A    (double)B    (double)C    (double)D    (double)E   (double)F   (double)G   (double)H   (double)J   (double)K    (text)final_atom_type    --Ax^2+By^2+Cz^2+Dxy+Exz+Fyz+Gx+Hy+Jz+K<1