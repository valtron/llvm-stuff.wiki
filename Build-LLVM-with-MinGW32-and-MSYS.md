- download llvm source into llvm.src/
- if you also want to build clang/++ there are some changes that need to be made to the code (http://stackoverflow.com/questions/6525245/getting-clang-to-work-on-windows)
  - open up llvm-src/tools/clang/lib/Frontend/InitHeaderSearch.cpp
  - Go to around line 388
  - Check if the version of gcc that you are using with mingw has been added to the include search paths
  - If not add (for example if gcc is 4.7.2):
```
AddMinGW64CXXPaths(HSOpts.ResourceDir, "4.7.2");
AddMinGWCPlusPlusIncludePaths("c:/MinGW/lib/gcc", "mingw32", "4.7.2");
```

- To fix a later issue with llvm-config ([bug](http://llvm.org/bugs/show_bug.cgi?id=3347) and [thread](http://comments.gmane.org/gmane.comp.compilers.llvm.devel/34480))
  - Open up llvm-src/tools/llvm-config/llvm-config.cpp
  - Around line 279 there should be code that looks like:
```
OS << "-L" << ActiveLibDir << ' ' << LLVM_LDFLAGS
           << ' ' << LLVM_SYSTEM_LIBS << '\n';
```
  - Change to
```
OS << "-L" << ActiveLibDir << ' ' << LLVM_SYSTEM_LIBS << ' ' << LLVM_LDFLAGS << '\n';
```
  - The '-lLLVM*' flags need to be before the '-l*' flags when linking with the built llvm libs, otherwise you'll get linking errors.

- create llvm.build/
- install MinGW
- add MinGW/bin, MinGW/msys/1.0/bin to path
- open msys into llvm.build folder
- run "../llvm.src/configure --prefix=C:/LLVM/llvm-{version} --enable-pic --enable-optimized --disable-docs --enable-targets=x86"
  - "--prefix" MUST use forward slashes (otherwise you'll run into escape issues during make)
  - "--disable-docs" because "groff" isn't present in MinGW
  - "--enable-targets" because I only need x86
- run "make all install"

LLVM should now be built.
At this point, I managed to compile, link and run the [Kaleidoscope example](http://www.llvm.org/releases/3.1/docs/tutorial/LangImpl3.html).