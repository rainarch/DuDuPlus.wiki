Welcome to the DuDuPlus wiki!  The introduction of DuDuPlus at [LINK](https://github.com/rainarch/DuDuPlus/wiki/Introduction-of-DuDuPlus) 

# FAQ

## Windows 7, 64bit,with MinGW 64bit version 4.0.8

A: The sizeof(long) in such a system is 4, but the trained model was obtain on 64-bit Ubuntu where the sizeof(long) is 8. Please find the solutions in the question of "64-bit vs 32-bit OS or sizeof(long) is 8/4".

## 64-bit vs 32-bit OS or sizeof(long) is 8/4

A: The released packages were tested on the computer with x86-64-bit of Ubuntu 10.04.4 LTS. The trained model can not be loaded in the 32-bit systems because sizeof(long) in the system is 4 but it is 8 in my computer.

If you want to use our parser in the 32-bit systems, there are some possible solutions:

Solution 1: re-train the models;

Solution 2: replace long to int64_t


## `GLIBCXX_3.4.10' not found

If you are using a lower version libstdc++, you may have the following problem:

./DuDuPlus: /usr/lib64/libstdc++.so.6: version `GLIBCXX_3.4.10' not found (required by ./DuDuPlus)

./DuDuPlus: /usr/lib64/libstdc++.so.6: version `GLIBCXX_3.4.11' not found (required by ./DuDuPlus)

./DuDuPlus: /usr/lib64/libstdc++.so.6: version `GLIBCXX_3.4.9' not found (required by ./DuDuPlus)

A: Copy libstdc++.so.6.0.13 from somewhere (other linux computers) in the working folder, and change the name to libstdc++.so.6

## How to obtain better parsing results?

A: try the following ways: 

* Use full width characters. 

* Use more powerful seg and tagging tools.

## Boost
If you do not have lib Boost installed, follow the steps described below

### One Step in Ubuntu

$sudo apt-get install libboost-dev

### Step by Step
Steps: 
* Install Boost 

download boost1.51 

$./bootstrap.sh --prefix=path/to/installation/prefix 

$./b2 install 

* Compile duduplus 

Edit your Makefile. 

Oldline: CXXFLAGS = -std=c++0x -O3 

Newline: CXXFLAGS = -std=c++0x -O3 -Ipath/to/yourHOMEBOOST/include -Lpath/to/yourHOMEBOOST/lib 

$ make

OK. You can run duduplus now.
