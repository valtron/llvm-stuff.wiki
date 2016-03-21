* Credits to [jangko](/jangko) for this guide

If building with LLVM_BUILD_LLVM_DYLIB:ON fails, try this to build `libLLVM.dll` yourself:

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