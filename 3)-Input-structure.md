The commands for a KIMERA simulation can be classified in several categories: 

**1)** Creation of the **simulation box** and the reactive sites on it. The commands are listed in section 4) [Simulation box](https://github.com/hegoimanzano/KIMERA/wiki/4)

**2)** **Simulation box modifications**. The actual topography and shape of the dissolving system can be specified by commands acting as system modifiers. The initial system box in 1) can be sculpted and changed to procude the desired one. The user can use an external script to help them to create their system.
For example, In order to introduce in your system hundrends of adatoms (lonely atoms on the surface) at random postions, an external script to print the commands that  will be later used in the KIMERA input file is very handy. The topography and shape commands are listed in section 5) [Topography](https://github.com/hegoimanzano/KIMERA/wiki/5)

Moreover, the constituent atoms or particules of your system can be also modified after the system creation. Commands intended fo this porpuse are listed in section 6) [Topography](https://github.com/hegoimanzano/KIMERA/wiki/6)

 that modify the dissolving system.  sculping the 

built using external codes and uploaded directly in step 1. But you can also build it in KIMERA introducing modifications in the simulation box. There are two types of operations. 

On one hand, [topography modifiers](https://github.com/hegoimanzano/KIMERA/wiki/5) For instance, half of the sites in the z direction can be removed to create a flat surface, and then atoms can be added to create add atoms, islands, etc. 

3) Atom modifiers
4) Dissolution parameters 
5) Event definitions 
6) Simulation parameters 
7) Output requests