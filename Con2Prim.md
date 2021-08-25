For our testing case we need a relativistic con2prim. Initially we will use [Reprimand](https://github.com/wokast/RePrimAnd).

## Building RePrimand

There are build instructions its repository's [README](https://github.com/wokast/RePrimAnd#user-content-building-from-source) file.

RePrimand comes with an ExternalLibrary like thorn: https://github.com/wokast/RePrimAnd/tree/public/ET_interface/thorns/RePrimAnd/src that can build the library for the ET. It requires meson and ninja to be installed.

TODO: flesh this out

___

### Installation on Linux Mint 19.3 Tricia

We installed and tested the library on a Linux laptop (Linux Mint 19.3 Tricia). The process was straightforward from [this](https://github.com/wokast/RePrimAnd#user-content-building-from-source) instructions, but here are some comments that might be useful:

1. While the *Meson build system* can be installed with the *Advanced Package Tool* (apt), you might get an older version that won't work. We suggest installing through 
```bash

pip3 install --upgrade meson
```

2. While many uses of the *Boost* library do not require compilation, we need the compiled libraries for building RePrimAnd. Follow [this](https://www.boost.org/doc/libs/1_77_0/more/getting_started/unix-variants.html#install-boost-build) instructions, up to Section 5.2.1.

3. Notice that, when compiling the example ```RePrimAnd/example/minimal.cc```, you might need to include the library after the source:
```bash

g++ minimal.cc -lRePrimAnd
```