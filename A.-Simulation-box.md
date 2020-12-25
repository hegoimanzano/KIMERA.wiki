The first step to create your system is to define the parameters of the unit cell. The unit cell can correspond to a real mineral, like quartz, or to a theorical one, like a [Kossel crystal](https://en.wikipedia.org/wiki/Terrace_ledge_kink_model). Three considerations can be highlighted. 

1. You can define as unit cell, a supercell consisting of several unit cells, or even the hole system. As we will see in section [Events definition](https://github.com/hegoimanzano/KIMERA/wiki/D.-Events-definition), this will give more versatility to your simulation, but the program performance is reduced.  

2. The particles of your unit cell can represent actual atoms, or [coarse grains](https://en.wikipedia.org/wiki/Coarse-grained_modeling). 

3. You can define 'phantom positions' inside your unit cell without physical meaining but helping define the [events](https://github.com/hegoimanzano/KIMERA/wiki/D.-Events-definition) of your system. 

The commands for defining the unit cell are the following:

    CELL_A                             (double)				--(**)
    CELL_B                             (double)				--(**)
    CELL_C                             (double)				--(**)

    CELL_ALPHA                         (double)				--(**)
    CELL_BETA                          (double)				--(**)
    CELL_GAMMA                         (double)				--(**)

There are two ways of defining the positions of atoms or particles inside the unit cell.

1- They can be specified directly in the input file:

    POSITION         (text)element       (double)x   (double)y   (double)z    (double)occupancy     --(***)

where the 'occupancy' (number bettwen 0 and 1) represents the likelihood to find that element in that position. 

2- Or they can also be read from external files with a simple xyz format, useful to load experimental crystal structures of mineralogist databases ([AMS](http://rruff.geo.arizona.edu/AMS/amcsd.php), for example):

    READ_POSITIONS_FROM_XYZ_FILE       (text)path_xyz_file	   				    --(***)

where 'path_xyz_file' indicates the folder path of the xyz file in your computer. 
These two ways are complementary, so you can define additional positions to the imported ones of the xyz file. 

>Tip: There are some crystallographic structures in which one unit cell position can be occupied by different elements with certain likelihood. This likelihood, named occupancy, is not contemplated in a simple xyz file. Therefore, if the occupancy feature needs to be used, to way to proceed is to introduce them with the `POSITION` command by coping them from the xyz file, but taking into account the occupancy value available in the [cif](https://en.wikipedia.org/wiki/Crystallographic_Information_File) file.

>Tip: The xyz file is a simplification of the cif file. You can usually download both files from the mineralogist database, or at least the cif one. There are tools, like [VESTA](https://jp-minerals.org/vesta/en/) program that allows you to transform your cif file into a xyz file.

Once we have the unit cell with the positions defined, we replicate it in the three space directions

    DIMENSION_A                        (int)				--(**)
    DIMENSION_B                        (int)				--(**)
    DIMENSION_C                        (int)				--(**)

We can consider the resulting simulation box to have periodicity in any of the three space directions, which is known as eriodic boundary conditions (PBC). 

    PERIODICITY                         (optional)A  (optional)B  (optional)C

Usually, dissolution simulations are done in slab models to mimic macroscopic surfaces, i.e. with periodic boundary conditions (PBC) in x and y, making the reactive surface perpendicular to the z axis. In other cases we may want to simulate particles, so PBC are not considered.

>Tip: [Studies of different planes](https://ma.issp.u-tokyo.ac.jp/en/app-post/1788) are possible by  unit cell  transformations with external programs such as [VESTA](https://jp-minerals.org/vesta/en/).

Once our simulation box is defined, we can modify its shape as described in the next section [B. Topography](https://github.com/hegoimanzano/KIMERA/wiki/B.-Topography) or change the constituent particles or atoms, as described in section [C. Particle type modifiers](https://github.com/hegoimanzano/KIMERA/wiki/C.-Particle-type-modifiers).






***

Apart from the described way to define your simulation system above, KIMERA can read your system directly from a input file in [KIMERA format](https://github.com/hegoimanzano/KIMERA/wiki/KIMERA-format). The format of KIMERA can be found in this wiki, or in the 'instructions/KIMERA_format.txt' in this repository.

This feature allows the user to benefit from the simulation system of a previous simulation.


 Nevertheless, if part KIMERA is flexible,




 or with the KIMERA format (to restart jobs or perform multiple simulations with different conditions on the same structure):    

    READ_POSITIONS_FROM_XYZ_FILE       (text)path_xyz_file
    READ_SYSTEM_FROM_KIMERA_FILE       (text)path_kimera_file



Normally, dissolution simulations are done in slab models to mimic macroscopic surfaces, i.e. with periodic boundary conditions in x and y, making the reactive surface perpendicular to the z axis. In other cases we may want to simulate particles, and no Nevertheless, if part KIMERA is flexible,

This command will be moved to CELL

     PERIODICITY                         (optional)A  (optional)B  (optional)C

