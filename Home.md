Welcome to the DuDuPlus wiki!


#Boost
If you do not have lib Boost installed, follow the steps described below

Steps: 
* Install 

download boost1.51 

$./bootstrap.sh --prefix=path/to/installation/prefix 

$./b2 install 

* Compile duduplus 

Edit your Makefile. 

Oldline: CXXFLAGS = -std=c++0x -O3 

Newline: CXXFLAGS = -std=c++0x -O3 -Ipath/to/yourHOMEBOOST/ -Lpath/to/yourHOMEBOOST/lib 

$ make

OK. You can run duduplus now.
