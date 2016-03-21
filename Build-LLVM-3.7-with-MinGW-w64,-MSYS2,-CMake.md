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
If it fails, here is the solution:

* after building LLVM, `cd` into `$LLVMINS\lib`
* create `main_empty_dll.c`

```C
#include <windows.h>
BOOL APIENTRY DllMain(HANDLE hModule, DWORD  ul_reason_for_call, LPVOID lpReserved) {
	return TRUE;
}
```

* compile it with `gcc -c main_empty_dll.c`
* create `export.mri` and put all *.a into it, for example:

```text
create libLLVM.a
addlib libLLVMCore.a
addlib libLLVMAnalysis.a
...
save
end
```

* produce `libLLVM.a` with `ar -M < export.mri`
* run `dlltool -z libLLVM.def --export-all-symbols libLLVM.a` and you will get `libLLVM.def` with all exported symbols
* finally execute `g++ main_empty_dll.o libLLVM.def -shared -olibLLVM.dll -L. -lLLVM -lole32` and you'll get `libLLVM.dll` of about 29MB (CMAKE_BUILD_TYPE="Release")

If you don't want to go through all that, just run the following script from your msys shell:

```sh
cat > main_empty_dll.c <<END
#include <windows.h>
BOOL APIENTRY DllMain(HANDLE hModule, DWORD ul_reason_for_call, LPVOID lpReserved) {
	return TRUE;
}
END

echo "create libLLVM.a" > export.mri
for entry in *.a
do
	echo "addlib $entry" >> export.mri
done
echo "save" >> export.mri
echo "end" >> export.mri

gcc -c main_empty_dll.c
ar -M < export.mri
dlltool -z libLLVM.def --export-all-symbols libLLVM.a
g++ main_empty_dll.o libLLVM.def -shared -olibLLVM.dll -L. -lLLVM -lole32

rm main_empty_dll.c
rm main_empty_dll.o
rm export.mri
rm libLLVM.a
rm libLLVM.def
```

If you don't need all functionality to be included in the dll, just put the *.a files you need into `export.mri`.