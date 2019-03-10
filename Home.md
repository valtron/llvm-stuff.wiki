- [Set up Windows dev environment with MSYS2](/valtron/llvm-stuff/wiki/Set-up-Windows-dev-environment-with-MSYS2)
- [Build LLVM with MSYS2](/valtron/llvm-stuff/wiki/Build-LLVM-with-MSYS2)
- [Build llvmlite with MSYS2](/valtron/llvm-stuff/wiki/Build-llvmlite-with-MSYS2)
- [Building Python 3.4+ extension modules with MinGW](/valtron/llvm-stuff/wiki/Building-Python-3.4--extension-modules-with-MinGW)
- [Theano, CUDA, CuDNN on Win10](/valtron/llvm-stuff/wiki/Theano,-CUDA,-CuDNN-on-Win10)
- [libgpuarray on Win10](/valtron/llvm-stuff/wiki/libgpuarray-on-Win10)
- [neuralcoref on Win10](/valtron/llvm-stuff/wiki/Neuralcoref-on-Windows)

Old
-----------------
- [Patching llvm config.cpp to fix a bug](/valtron/llvm-stuff/wiki/Patching-llvm-config.cpp-to-fix-a-bug)
- [Problems building with LLVM_BUILD_LLVM_DYLIB](/valtron/llvm-stuff/wiki/Problems-building-with-LLVM_BUILD_LLVM_DYLIB)
- [Build LLVM 3.7 with MinGW-w64, MSYS2, CMake](/valtron/llvm-stuff/wiki/Build-LLVM-3.7-with-MinGW-w64,-MSYS2,-CMake)
- [Build LLVM [3.2, 3.6] with MinGW32 and MSYS](/valtron/llvm-stuff/wiki/Build-LLVM-%5B3.2,-3.6%5D-with-MinGW32-and-MSYS)
- [Build LLVM with VS](/valtron/llvm-stuff/wiki/Build-LLVM-with-VS)
- [Install llvmpy with MinGW32](/valtron/llvm-stuff/wiki/Install-llvmpy-with-MinGW32)

Pre-built Packages
------------------

LLVM builds (and lots of other things) for MinGW can be downloaded here:

	http://sourceforge.net/projects/msys2/files/REPOS/MINGW

The mingw-w64 LLVM worked for me on regular mingw32.

Useful Resources
----------------

[Mapping High Level Constructs to LLVM IR](http://llvm.lyngvig.org/Articles/Mapping-High-Level-Constructs-to-LLVM-IR) (site down as of 2016-04-14; use [Wayback Machine version](https://web.archive.org/web/20160314100019/http://llvm.lyngvig.org/Articles/Mapping-High-Level-Constructs-to-LLVM-IR))

[LLVM Demo](http://ellcc.org/demo/index.cgi) - use this easily see what IR gets generated for the given C/++ code,
and how to generate that IR using the C++ API. There used to be an [official](http://llvm.org/demo) version
of this, but it's since been disabled.
