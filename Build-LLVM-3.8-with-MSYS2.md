_This assumes you have [set up MSYS2](/valtron/llvm-stuff/wiki/Set-up-Windows-dev-environment-with-MSYS2)._

It's easier to install LLVM with `pacman` rather than building it yourself: `pacman -S mingw64/mingw-w64-x86_64-llvm`. But if you do want to build it, here's how:

1. Using `pacman`, install:
    * `mingw64/mingw-w64-x86_64-make`
    * `mingw64/mingw-w64-x86_64-gcc`
    * `mingw64/mingw-w64-x86_64-cmake`
2. Download LLVM source and uncompress to folder `$LLVMSRC`
3. Create folder `$LLVMBUILD` and create `build.sh` containing:
    ```sh
    PATH="/c/Windows/system32:/d/dev/msys64/mingw64/bin"
    
    LLVMSRC="/d/dev/llvm-3.8.0.src"
    LLVMINS="/d/dev/llvm/llvm-3.8"
    
    cmake \
        -G "MinGW Makefiles" \
        -DCMAKE_INSTALL_PREFIX="$LLVMINS" \
        -DCMAKE_BUILD_TYPE="Release" \
        -DLLVM_TARGETS_TO_BUILD="X86;CppBackend" \
        -DLLVM_INCLUDE_TESTS=OFF \
        -DLLVM_ENABLE_CXX1Y=ON \
        "$LLVMSRC"

    cmake --build .
    cmake --build . --target install
    ```
4. Customize the paths in `build.sh` accordingly
5. Customize the `LLVM_*` options according to your needs; they're documented [here](http://llvm.org/docs/CMake.html#llvm-specific-variables); the list of backends is in `$LLVMSRC/CMakeLists.txt`, near `set(LLVM_ALL_TARGETS`.
6. `cd` into `$LLVMBUILD`
7. `sh build.sh`