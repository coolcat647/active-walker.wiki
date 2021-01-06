a. Cannot find OpenCV library problem in JetPack 4 device --> create soft link near the "/usr/include/opencv4" 
```bash
$ sudo ln -s /usr/include/opencv4/ /usr/include/opencv
```
b. Cannot find LLVM-CONFIG  --> install llvm-8 and create soft link near the "/usr/bin/llvm-config-9" 
```bash
$ sudo apt-get install llvm-8
$ sudo ln -s /usr/bin/llvm-config-8 /usr/bin/llvm-config
```
c. TBB version is too old, 2019 update 5, i.e. TBB_INTERFACE_VERSION >= 11005 required
```bash
# Please check out: https://stackoverflow.com/a/56415940
```
d. Library mach has Fortran sources but no Fortran compiler found
```bash
$ sudo apt-get install gfortran
```