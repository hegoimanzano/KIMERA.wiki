KIMERA is written in the standard c++11, which ensures its portability. Therefore, in order to install it, we will only need the proper c++ compiler. Apart from this, KIMERA is paralelizated by means of the OPENMP library [1] so such library is also requiered to be in our system. 

For the moment, I have managed the installation of KIMERA in some Windows and Linux machines:

REQUERIMENTS:
-a C++ compiler [2]. I have used MinGw. You need 4.9.2 or higher (the current version is 9.2.0)
-openmp library, **which is available as an opcional component in the MinGw compiler installation** .

STEPS:
1) Installation of MinGw
   - Installation of openMP library. ![](D:\Imagenes\libgomp.png)
   


(OPCIONAL, BUT RECCOMENDED)




[1] https://www.openmp.org//wp-content/uploads/cspec20.pdf (available on 21/12/2020)
[2] https://hank.feild.org/courses/common/cpp-compiler.html (available on 21/12/2020)
[3] https://jmeubank.github.io/tdm-gcc/