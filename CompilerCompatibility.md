These compilers are known to compile the CPU version of CarpetX's thornlist:

* GNU g++ 11
* GNU g++ 10
* GNU g++ 9
* GNU g++ 8 (needs [-lstdc++fs](https://stackoverflow.com/a/53531186))

These compilers are know to fail to compile the CPU version of CarpetX's thornlist:

* Intel icpc 19, due to incomplete C++17 support and ICE
* GNU g++ 7, due to missing `tuple_size_v` and ICE

These compilers are known to compile the GPU version of CarpetX's thornlist:

* nvcc 11.2

These compilers are known to not compile the GPU version of CarpetX's thornlist:

* nvcc 9.X + GNU as host compiler since it supports at most gcc 6.X which is too old for CarpetX
* nvcc 10.1 (or less) does not support C++17
* all versions prior to 11 (https://en.cppreference.com/w/cpp/compiler_support/17) due to lack of C++17