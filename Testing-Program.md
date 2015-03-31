As a practical example of FiNeR usage a testing program named __Test_Driver__ is [provided](https://github.com/szaghi/FiNeR/blob/master/src/Test_Driver.f90).

You can compile with a Fortran compiler supporting modern standards (2003+). Note that the dependency hierarchy of modules USE statement must be respected in order to successfully compile the program. If you are tired by frustrating usage of makefiles & co. you can try [FoBiS.py](https://github.com/szaghi/FoBiS) for building the program. A _fobos_ file is provided with FiNeR, see the [[Compiling instructions|Compile]].
