## Build LLVM with MinGW32 and MSYS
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

- To fix a later issue with llvm-config (http://llvm.org/bugs/show_bug.cgi?id=3347)
  - open up llvm-src/tools/llvm-config/llvm-config.cpp
  - Around line 279 there should be code that looks like:
```
OS << "-L" << ActiveLibDir << ' ' << LLVM_LDFLAGS
           << ' ' << LLVM_SYSTEM_LIBS << '\n';
```
Change to 
```
OS << "-L" << ActiveLibDir << ' ' << LLVM_SYSTEM_LIBS << ' ' << LLVM_LDFLAGS << '\n';
```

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
However, there will be linking issues if you try compiling with it using `llvm-config ...` to pass arguments to GCC.
This bug describes the problem: http://llvm.org/bugs/show_bug.cgi?id=3347
Instead of using `llvm-config ...` in GCC, print the output from llvm-config, and reorder the libs so that -lLLVM* libs are BEFORE all the other -l* libs.
See this thread: http://comments.gmane.org/gmane.comp.compilers.llvm.devel/34480

At this point, I managed to compile, link and run the Kaleidoscope example: http://www.llvm.org/releases/3.1/docs/tutorial/LangImpl3.html

## Build LLVM with VS

Note: CLang cannot be used on Windows if built with VS: http://www.mail-archive.com/cfe-users@cs.uiuc.edu/msg00008.html.

Open up llvm-3.1.src\tools\clang\lib\CodeGen\CGDebugInfo.cpp.
There are two sections that need changing.

Around line 1699, there is a peice of code that looks like:

```
if (TC.Verify() && TC.isForwardDecl())
  ReplaceMap.push_back(std::make_pair(Ty.getAsOpaquePtr(), TC));
```

The `TC` needs casting to `llvm::Value*`:

```
if (TC.Verify() && TC.isForwardDecl())
  ReplaceMap.push_back(std::make_pair(Ty.getAsOpaquePtr(), static_cast<llvm::Value *>(TC)));
```
      
Around line: 1809, there is a piece of code that looks like:

```
if (T.Verify() && T.isForwardDecl())
  ReplaceMap.push_back(std::make_pair(Ty.getAsOpaquePtr(), T));
```
      
The `T` needs casting to `llvm::MDNode*`:

```
if (T.Verify() && T.isForwardDecl())
  ReplaceMap.push_back(std::make_pair(Ty.getAsOpaquePtr(), static_cast<llvm::MDNode *>(T)));
```

By default, llvm-config isn't built on windows (http://code.google.com/p/tart/issues/detail?id=35)
The fix is to edit two files.

First, in llvm-src\tools\CMakeLists.txt, comment out: `if( NOT WIN32 OR MSYS OR CYGWIN )` and its corresponding `endif()`.

Next, open up llvm-src/tools/llvm-config/CMakeLists.txt. Before `add_custom_command(OUTPUT ${BUILDVARIABLES_OBJPATH}` add:

```
if (NOT WIN32 OR MSYS OR CYGWIN)
set(BUILDVARIABLES_SRCPATH ${CMAKE_CURRENT_SOURCE_DIR}/BuildVariables.inc.in)
set(SEDSCRIPT_OBJPATH ${CMAKE_CURRENT_BINARY_DIR}/BuildVariables.configure.sed)
```

Then after

```
VERBATIM
  COMMENT "Building BuildVariables.inc include."
  )
```

add:

```
else()

if (DEFINED LLVM_MAIN_SRC_DIR)
    set(LLVM_SRC_ROOT ${LLVM_MAIN_SRC_DIR})
else()
    set(LLVM_SRC_ROOT " ")
endif()

if (DEFINED LLVM_BINARY_DIR)
    set(LLVM_OBJ_ROOT ${LLVM_BINARY_DIR})
else()
    set(LLVM_OBJ_ROOT " ")
endif()

if (DEFINED CPP_FLGS)
    set(LLVM_CPPFLAGS ${CPP_FLGS})
else()
    set(LLVM_CPPFLAGS " ")
endif()

if (DEFINED C_FLGS)
    set(LLVM_CFLAGS ${C_FLGS})
else()
    set(LLVM_CFLAGS " ")
endif()

if (DEFINED CXX_FLGS)
    set(LLVM_CXXFLAGS ${CXX_FLGS})
else()
    set(LLVM_CXXFLAGS " ")
endif()

if (DEFINED CMAKE_SHARED_LINKER_FLAGS)
    set(LLVM_LDFLAGS ${CMAKE_SHARED_LINKER_FLAGS})
else()
    set(LLVM_LDFLAGS " ")
endif()

if (DEFINED CMAKE_BUILD_TYPE)
    set(LLVM_BUILDMODE ${CMAKE_BUILD_TYPE})
else()
    set(LLVM_BUILDMODE " ")
endif()

if (DEFINED SYSTEM_LIBS)
    set(LLVM_SYSTEM_LIBS ${SYSTEM_LIBS})
else()
    set(LLVM_SYSTEM_LIBS " ")
endif()

if (DEFINED LLVM_TARGETS_TO_BUILD)
    set(LLVM_TARGETS_BUILT ${LLVM_TARGETS_TO_BUILD})
else()
    set(LLVM_TARGETS_BUILT " ")
endif()

CONFIGURE_FILE(${BUILDVARIABLES_SRCPATH} ${BUILDVARIABLES_OBJPATH})
 
endif()
```

## Install llvmpy

- add C:\LLVM\llvm-{version}\bin to path
- pip install -e git+git://github.com/llvmpy/llvmpy.git#egg=llvmpy
- it'll fail, cd into src/llvmpy
- in src/llvmpy/setup.py, change 'default_llvm_config' for win32 to 'llvm-config'
- error I got was the typical "vcvarsall.bat" thing; add distutils.cfg
  with "[build]\ncompiler=mingw32" into python Lib/distutils
- running again will likely give you a "-mno-cygwin" error; to fix this,
  go into Lib/distutils, remove "-mno-cygwin" option for cygwincompiler.py (should appear 4 times)

llvmpy should build now.
However, it looks like there are bugs SOMEWHERE, I don't know where. The code crashes sometimes. For example, always when trying to print a module, it crashes. It does work limitedly, though. It was possible for me to create and execute a short function (adds two numbers).