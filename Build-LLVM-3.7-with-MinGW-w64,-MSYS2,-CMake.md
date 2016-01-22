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
if you want to build libLLVM.dll using the above mentioned ways, adding LLVM_BUILD_LLVM_DYLIB:ON will likely failed.
if it failed, here is the solution:

* after compiling with the above mentioned script, cd into `$LLVMINS\lib`
* create a main_empty_dll.c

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
* produce libLLVM.a with `ar -M <export.mri`
* run `dlltool -z libLLVM.def --export-all-symbols libLLVM.a` and you will get libLLVM.def contains all exported symbols
* finally execute `g++ main_empty_dll.o libLLVM.def -shared -olibLLVM.dll -L. -lLLVM -lole32` and you'll get libLLVM.dll about 29MB(CMAKE_BUILD_TYPE="Release")

if you don't want going through all that, just run the following script from your msys shell.

```sh
if [ -e "main_empty_dll.c" ]
then
  rm main_empty_dll.c
fi

echo "#include <windows.h>" >> main_empty_dll.c
echo "BOOL APIENTRY DllMain(HANDLE hModule, DWORD  ul_reason_for_call, LPVOID lpReserved) {" >> main_empty_dll.c
echo "  return TRUE;" >> main_empty_dll.c
echo "}" >> main_empty_dll.c

if [ -e "export.mri" ]
then
  rm export.mri
fi

echo "create libLLVM.a" >> export.mri

for entry in *.a
do
  echo "addlib $entry" >> export.mri
done

echo "save" >> export.mri
echo "end" >> export.mri

gcc -c main_empty_dll.c
ar -M <export.mri
dlltool -z libLLVM.def --export-all-symbols libLLVM.a
g++ main_empty_dll.o libLLVM.def -shared -olibLLVM.dll -L. -lLLVM -lole32

rm main_empty_dll.c
rm main_empty_dll.o
rm export.mri
rm libLLVM.a
rm libLLVM.def
```

sometimes, not all functionality need to be included in the resulted dll, in that case just put yourneed*.a into export.mri