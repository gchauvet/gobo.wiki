To install this package, please follow the instructions below:

## Under Windows:

+ download the package goboXX-src.7z or goboXX-src.zip
+ copy the files to a directory of your choice on your disk and set the environment variable %GOBO% to that directory, known as the distribution directory. Also put the directory %GOBO%\bin in your PATH.
+ execute commands:

With batch:
```sh
cd %GOBO%
install.bat
```
With CMake:
```sh
cd %GOBO%
cmake -G "<generator>" -DCMAKE_BUILD_TYPE=RELEASE
make
```
To find out about the already supported values for <generator> run cmake but with the option '--help'.

## Under Unix/Linux:

+ download the package goboXX-src.tar.gz
+ copy the files to a directory of your choice on your disk and set the environment variable $GOBO to that directory, known as the distribution directory. Also put the directory $GOBO/bin in your PATH.
+ execute commands:

With batch :
```sh
cd %GOBO%
install.sh
```

With CMake :
```sh
cd %GOBO%
cmake -G "Unix Makefiles" -DCMAKE_BUILD_TYPE=RELEASE
make
```
Note that if you downloaded this package from Git on on [GitHub] (http://github.com/gobo-eiffel/gobo) you will need to bootstrap it. Please read $GOBO/work/bootstrap/Readme.txt.

The supported Eiffel compilers, in alphabetical order, are: Gobo Eiffel Compiler (gec) 3.9, ISE Eiffel 6.3.7.5660 (Classic and .NET). For more details about the supported Eiffel compilers, please see the file "Release_notes.txt". This software might work with other Eiffel compilers and/or other compiler versions, however no test has been done. To have a better understanding of the way this software has been designed and implemented, you can also have a look at "$GOBO/doc/portability".
