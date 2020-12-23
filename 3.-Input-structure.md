The commands for a KIMERA simulation can be classified in several categories: 

**1)** Creation of the **simulation box** and the reactive sites on it. The commands are listed in section A) [Simulation box](https://github.com/hegoimanzano/KIMERA/wiki/A)-Simulation-box) .

**2)** **Simulation box modifications**. The actual topography and shape of the dissolving system can be specified by commands acting as system modifiers. The initial system box in A) can be sculpted and changed to procude the desired one. The user can use an external script to help them to create their system.
For example, In order to introduce in your system hundrends of adatoms (lonely atoms on the surface) at random postions, an external script to print the commands that  will be later used in the KIMERA input file is very handy. The topography and shape commands are listed in section B) [Topography](https://github.com/hegoimanzano/KIMERA/wiki/B)-Topography) .

Moreover, the constituent atoms or particles of your system can be also modified after the system creation. Commands intended fo this porpuse are listed in section C) [Particle type modifiers](https://github.com/hegoimanzano/KIMERA/wiki/C)-Particle-type-modifiers) .

**3)** **Event definition**. In the KMC algorithm, in order to study the time evolution of the dissolving system, it is necessary to know beforehand the possible transitions, or events, that may happen in it. KIMERA recognises several commands to do the event definition as detailed as possible. The event definition commands are listed in section D) [Event definition](https://github.com/hegoimanzano/KIMERA/wiki/D)-Events-definition) .

**4)** **Output requests**. The output of KIMERA consists of several files inteded for visualization and data analysis. The commands that handle the output files are listed in section E) [Output requests](https://github.com/hegoimanzano/KIMERA/wiki/E)-Output-requests) .

**5)** **Other parameters**. The finishing condition, the random generator seed, the desired number of cores to run the simulation, the distance threshold, or the search algorithm (lineal or binary) are some of the parameters that can be set. The commands that modify it are listed in F) [Other parameters](https://github.com/hegoimanzano/KIMERA/wiki/F)-Other-parameters) .
