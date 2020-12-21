KIMERA is written in the standard c++11, which ensures its portability. Therefore, in order to install it, we will only need the proper c++ compiler. Apart from this, KIMERA is paralelizated by means of the OPENMP library [1] so such library is also requiered to be in our system. 

For the moment, I have managed the installation of KIMERA in some Windows and Linux machines:

REQUERIMENTS:

-a C++ compiler. I have used TDM-GCC [2] on Windows and GCC [3] on linux. You need 4.9.2 or higher (the current version for TDM-GCC is 9.2.0 and for GCC is 10.2) (on 21/12/2020)

-openmp library.

STEPS:

  WINDOWS: 
  1) Installation of TDM-GCC
     - Installation of openMP library, **which is available as an opcional component in the TDM-GCC compiler installation**  ![Image](https://drive.google.com/file/d/1jOLBKqnkIHV3JAjz_sFoeyZMmK8hJtUu/view?usp=sharing)




(OPCIONAL, BUT RECCOMENDED)




[1] https://www.openmp.org//wp-content/uploads/cspec20.pdf (available on 21/12/2020)
[2] https://hank.feild.org/courses/common/cpp-compiler.html (available on 21/12/2020)
[3] https://jmeubank.github.io/tdm-gcc/