FiNeR has been developed on GNU/Linux architecture. Other OS are not supported (and in general there is no best alternative to GNU/Linux :-).

#### Compiler Support
[![Compiler](https://img.shields.io/badge/GNU%20Gfortran%20Compiler-build%20fail%20with%20v4.9.x-orange.svg)]()

[![Compiler](https://img.shields.io/badge/Intel%20Fortran%20Compiler-build%20pass%20with%20v12.x+-brightgreen.svg)]()

[![Compiler](https://img.shields.io/badge/IBM%20XL%20Fortran%20Compiler-not%20tested-yellow.svg)]()

[![Compiler](https://img.shields.io/badge/g95%20Fortran%20Compiler-not%20tested-yellow.svg)]()

[![Compiler](https://img.shields.io/badge/NAG%20Fortran%20Compiler-not%20tested-yellow.svg)]()

[![Compiler](https://img.shields.io/badge/PGI%20Fortran%20Compiler-not%20tested-yellow.svg)]()

FiNeR relies on 4 other modules:
+ [IR_Precision.f90](https://github.com/szaghi/FiNeR/blob/master/src/IR_Precision.f90);
+ [Lib_INI_IO.f90](https://github.com/szaghi/FiNeR/blob/master/src/Lib_INI_IO.f90);
+ [Lib_IO_Misc.f90](https://github.com/szaghi/FiNeR/blob/master/src/Lib_IO_Misc.f90);
+ [Lib_Strings.f90](https://github.com/szaghi/FiNeR/blob/master/src/Lib_Strings.f90);

The most easy way to compile FiNeR is to use [FoBiS.py](https://github.com/szaghi/FoBiS) or use the provided makefile.

Consequently, it is strongly encouraged to install [FoBiS.py](https://github.com/szaghi/FoBiS#install) or a `Make` program (preferably GNU make http://www.gnu.org/software/make/).

Adding FiNeR to your CMake project is also straightforward (see below).

### Compiling by means of FoBiS.py

FoBiS.py is a KISS tool for automatic building of modern Fortran projects. Providing very few options, FoBiS.py is able to build almost automatically complex Fortran projects with cumbersome inter-modules dependency. This removes the necessity to write complex makefile. Moreover, providing a very simple options file (in the FoBiS.py nomenclature indicated as `fobos` file) FoBiS.py can substitute the (ab)use of makefile for other project stuffs (build documentations, make project archive, etc...). FiNeR is shipped with a fobos file that can build the library in both _static_ and _shared_ forms and also build the `Test_Driver` program. The provided fobos file has several building modes.

#### Listing fobos building modes
Typing:
```bash
FoBiS.py build -lmodes
```
the following message should be printed:
```bash
The fobos file defines the following modes:
  - "shared-gnu"
  - "static-gnu"
  - "test-driver-gnu"
  - "shared-gnu-debug"
  - "static-gnu-debug"
  - "test-driver-gnu-debug"
  - "shared-intel"
  - "static-intel"
  - "test-driver-intel"
  - "shared-intel-debug"
  - "static-intel-debug"
  - "test-driver-intel-debug"
```
The modes should be self-explicative: `shared`, `static` and `test-driver` are the modes for building (in realese, optimized form) the shared and static versions of the library and the Test Driver program, respectively. The other 3 modes are the same, but in debug form instead of release one.

#### Building the library
The `shared` or `static` directories are created accordingly to the form of the library built. The compiled objects and mod files are placed inside this directory, as well as the linked library.
##### Release shared library
```bash
FoBiS.py build -mode shared-intel
```
##### Release static library
```bash
FoBiS.py build -mode static-intel
```
##### Debug shared library
```bash
FoBiS.py build -mode shared-intel-debug
```
##### Debug static library
```bash
FoBiS.py build -mode static-intel-debug
```

#### Building the Test Driver program
The `Test_Driver` directory is. The compiled objects and mod files are placed inside this directory, as well as the linked program.
##### Release test driver program
```bash
FoBiS.py build -mode test-driver-intel
```
##### Debug test driver program
```bash
FoBiS.py build -mode test-driver-intel-debug
```

#### Listing fobos rules
Typing:
```bash
FoBiS.py rule -ls
```
the following message should be printed:
```bash
The fobos file defines the following rules:
  - "makedoc" Rule for building documentation from source files
       Command => rm -rf doc/html/*
       Command => ford doc/main_page.md
       Command => cp -r doc/html/publish/* doc/html/
  - "deldoc" Rule for deleting documentation
       Command => rm -rf doc/html/*
  - "maketar" Rule for making tar archive of the project
       Command => tar -czf FiNeR.tar.gz *
  - "coverage-analysis" Rule for performing coverage analysis and saving reports in markdown
       Command => FoBiS.py clean -mode test-driver-gnu
       Command => FoBiS.py build -mode test-driver-gnu -coverage
       Command => ./Test_Driver/Test_Driver
       Command => gcov -o Test_Driver/obj/ src/*
       Command => FoBiS.py rule -gcov_analyzer wiki/ Coverage-Analysis
       Command => rm -f *.gcov
```
The rules should be self-explicative.

### Compiling by means of makefile

No makefile is provided. However it can be easily written by hand or with the help of FoBiS.py :smile:

### Compiling by means of CMake

```
 git clone git@github.com:szaghi/FiNeR.git --recursive
 cd FiNeR/
 cmake .
 make
 ctest .
```

To use if from existing CMake project put 
```
add_subdirectory(FiNeR)
```
to `CMakeLists.txt` in the same directory with a recursive clone of FiNeR. To link it put

```
target_link_libraries(your_target FiNeR::FiNeR)
```

to the target related `CMakeLists.txt` (it can be the same one, or in some other directory, when both FiNeR and your target are add_subdirectory() chained from some root `CMakeLists.txt`)
