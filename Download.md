The tree structure of the FiNeR project is the following:
```bash
├── CONTRIBUTING.md
├── fobos
├── LICENSE.gpl3.md
├── LICENSE.mit.md
├── README.md
├── src
│   ├── IR_Precision.f90
│   ├── Lib_INI_IO.f90
│   ├── Lib_IO_Misc.f90
│   ├── Lib_Strings.f90
...
```

A minimal manual installation requires the 4 modules:

1. [IR_Precision.f90](https://github.com/szaghi/FiNeR/blob/master/src/IR_Precision.f90);
2. [Lib_INI_IO.f90](https://github.com/szaghi/FiNeR/blob/master/src/Lib_INI_IO.f90);
2. [Lib_IO_Misc.f90](https://github.com/szaghi/FiNeR/blob/master/src/Lib_IO_Misc.f90);
3. [Lib_Strings.f90](https://github.com/szaghi/FiNeR/blob/master/src/Lib_Strings.f90);

that can be manually downloaded from the GitHub repository. However, to download all the available releases and utilities (fobos, license, readme, etc...), it can be convenient to _clone_ whole the project:
```bash
git clone https://github.com/szaghi/FiNeR
```
Alternatively, you can directly download a release from GitHub server:
#### v1.0.0
###### Download [ZIP](https://github.com/szaghi/FiNeR/archive/v1.0.0.zip) ball or [TAR](https://github.com/szaghi/FiNeR/archive/v1.0.0.tar.gz) one
First Stable Release.

### Requirements
Before the download and compile FiNeR you must check the [[requirements|Requirements]].
