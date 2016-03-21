1. Install [MinGW-w64](http://mingw-w64.org/doku.php/download/mingw-builds); add its `bin` to your PATH
2. Install [MSYS2](http://msys2.github.io)
3. Install [CMake](https://cmake.org/download)
4. Download LLVM source and uncompress to folder `$LLVMSRC`
5. Create folder `$LLVMBUILD` and create `build.sh` with contents:

```sh
PATH="/c/Windows/system32:/c/MinGW/mingw32/bin:/c/Program Files (x86)/CMake/bin"

LLVMSRC="$LLVMSRC"
LLVMINS="install dir, e.g. /c/LLVM/llvm-3.7"

cmake \
	-G "MinGW Makefiles" \
	-DCMAKE_INSTALL_PREFIX="$LLVMINS" \
	-DLLVM_TARGETS_TO_BUILD="X86;CppBackend" \
	-DLLVM_INCLUDE_TESTS=OFF \
	-DLLVM_ENABLE_CXX1Y=ON \
	"$LLVMSRC"

cmake --build .
cmake --build . --target install
```

6. Open `msys2_shell.bat` (it's in the folder where you installed msys64)
7. `cd` into `$LLVMBUILD`
8. `sh build.sh`

### Notes

1. MSYS2 isn't strictly necessary; if you don't want to install it, translate `build.sh` to a batch file and run it in regular windows command prompt. MSYS2 comes with a package manager (`pacman`) to install UNIX tools like `flex` and `bison`.
2. `build.sh` sets some options; customize to your own needs; they're documented [here](http://llvm.org/docs/CMake.html#llvm-specific-variables); you can find the list of backends in `$LLVMSRC/CMakeLists.txt`, search for `set(LLVM_ALL_TARGETS`.

### Problems with LLVM_BUILD_LLVM_DYLIB
If you want to build `libLLVM.dll` using the instructions above, adding LLVM_BUILD_LLVM_DYLIB:ON will likely fail.
[Use this guide](/valtron/llvm-stuff/wiki/Problems-building-with-LLVM_BUILD_LLVM_DYLIB) to build it manually.