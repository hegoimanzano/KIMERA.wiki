KIMERA is written in the standard C++11. Therefore, in order to install it, we will need the proper C++ compiler. Moreover, KIMERA is paralelizated by means of the OPENMP library [1] so such library is also requiered. 

For the moment, I have managed the installation of KIMERA in some Windows and Linux machines:

**REQUERIMENTS:**

-a **C++ compiler**. I have used TDM-GCC [2] on Windows and GCC [3] on linux. You need 4.9.2 or higher (the current version on 21/12/2020 for TDM-GCC is 9.2.0 and for GCC is 10.2)

-**openmp library**.

***
  WINDOWS: 


  1. Installation of [TDM-GCC](https://jmeubank.github.io/tdm-gcc/)
     - Installation of openMP library, **which is available as an optional component in the TDM-GCC compiler installation**  

       [Image](https://drive.google.com/file/d/1jOLBKqnkIHV3JAjz_sFoeyZMmK8hJtUu/view?usp=sharing)

[comment]: <> (To check that your compiler has been successfully installed, access to the command prompt and write `g++` you can access the windows command prompt by writting `cmd` after preessig Windows key and 'r' key) 

[comment]: <> (A. If you get a fatal error because you don't have the neccesary inputs, it is nice. It means that your computer recognise the g++ command and so your compiler is correctly installed.)

[comment]: <> (B. If g++ is not recognised, try by restarting your system. If you get the same error, you will need to 'edit the system environment variables'.)


  2. Compilation of KIMERA. 

     In the command prompt (you can access the windows command prompt by writting `cmd` after preessig Windows key and 'r' key), go to your KIMERA folder by indicating the path to it. 

      `cd C:\Path\to\your\KIMERA\folder\`

     for example: 

      `cd C:\Programs\Kimera\` 

     compile it with the following command, change the compilator paths if neccesary. (In this example we have installed the 64 version in the default installation folder):

      `C:\TDM-GCC-64\bin\g++.exe -L\C:\TDM-GCC-64\lib\gcc\x86_64-w64-mingw32\9.2.0\include\  -Wl,-rpath=C:\TDM-GCC-64\lib\gcc\x86_64-w64-mingw32\9.2.0\include\   -Wall -fexceptions -fopenmp -std=c++11 -O3 include\Atom.h include\Box.h include\Cell.h include\Control.h include\Data_printer.h include\Data_reader.h include\Event.h include\Event_definition.h include\Event_stack.h include\Event_stack_unstuck.h include\Linked_neighbour.h include\Models.h include\Position.h include\RandomGenerator.h include\Record.h include\Simulation.h include\Sym_equation.h include\Tracker.h include\Util.h  main.cpp src\Atom.cpp src\Box.cpp src\Cell.cpp src\Control.cpp src\Data_printer.cpp src\Data_reader.cpp src\Event.cpp src\Event_definition.cpp src\Event_stack.cpp src\Event_stack_unstuck.cpp src\Linked_neighbour.cpp src\Models.cpp src\Position.cpp src\RandomGenerator.cpp src\Record.cpp src\Simulation.cpp src\Sym_equation.cpp src\Tracker.cpp src\Util.cpp -Iinclude -o Kimera.exe` 

 3. (OPTIONAL, BUT RECOMMENDED) Install zip program. KIMERA will automatically zip your output files.
      [zip 3.0](https://sourceforge.net/projects/gnuwin32/files/zip/3.0/zip-3.0-setup.exe/download?use_mirror=kumisystems) 
       
     For Windows to recognise the 'zip' command, you will need to 'edit the system environment variables'. [4]                         
     1- [image](https://drive.google.com/file/d/1KzccSxn93tkGJ1euRS87dPSkn1t5po9x/view?usp=sharing)                          
     2- [image](https://drive.google.com/file/d/1zp34OxpAQSXOZZoSS07_aAsZmJJWvLes/view?usp=sharing)                          
     3- [image](https://drive.google.com/file/d/16q9xW-JoeCFiFjY8ibLLCRj53fqHvPAt/view?usp=sharing)                          
     4- add new line with the path where zip have been installed, for example by default `C:\Program Files (x86)\GnuWin32\bin`                          
     5- Ok to all                          


4. USAGE TIPS

     A. It is better to use KIMERA from the command prompt by specifying the path to the input file

      `Kimera.exe  path\to\kimera\inputfile\kimera.input`

      for example 

      `Kimera.exe C:\Programs\Kimera\examples\AB_Kossel_crystal_random\kimera.input`

      same, but print the log in a text file:
 
      `Kimera.exe C:\Programs\Kimera\examples\AB_Kossel_crystal_random\kimera.input > log.txt`

     B. Nevertheless, you can also move your input files to the same folder as Kimera.exe, and double-click it.

 
***
  LINUX: 

1) Installation of [GCC](https://gcc.gnu.org/)

      `sudo apt update`

      `sudo apt install build-essential`

      `sudo apt-get install manpages-dev`

     - Installation of openMP library

      `sudo apt-get install libomp-dev`

2) Compilation of KIMERA. In the terminal, go to KIMERA folder

     for example 

     `cd  /home/user/Kimera`

     execute the makefile with `make`

     If it doesn't work, try to specify the path to your compliler (see and edit the makefile in the KIMERA folder)

     make sure that the program have execution rights:

     `sudo chmod 777 Kimera.exe`

3) (OPTIONAL, BUT RECOMMENDED) Install zip program. KIMERA will automatically zip your output files.

     `sudo apt-get install zip`

4) USAGE TIPS

     A. It is better to use KIMERA from the terminal by specifying the path to the input file

     `./Kimera.exe  path/to/kimera/inputfile/kimera.input`

     for example 

     `./Kimera.exe /home/user/Kimera/examples/AB_Kossel_crystal_random/kimera.input`

      same, but print the log in a text file:
 
     `./Kimera.exe /home/user/Kimera/examples/AB_Kossel_crystal_random/kimera.input > log.txt`

     B. Nevertheless, you can also move your input files to the same folder as Kimera.exe, and execute it.


***
Sources.

[1] https://www.openmp.org//wp-content/uploads/cspec20.pdf (available on 21/12/2020)

[2] https://jmeubank.github.io/tdm-gcc/ (available on 21/12/2020)

[2] https://gcc.gnu.org/ (available on 21/12/2020)

[4] https://hank.feild.org/courses/common/cpp-compiler.html (available on 21/12/2020)
