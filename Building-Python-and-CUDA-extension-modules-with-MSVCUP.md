*This is a work in progress.*

Use [msvcup](https://github.com/marler8997/msvcup) to install your desired version of MSVC and the SDK.
For this guide I'll assume those are:
- `D:\dev\msvs\msvc-14.44.17.14`
- `D:\dev\msvs\sdk-10.0.26100.15`
and that the host is x64 (`Hostx64`) and target is x64 as well.

**Adjust your paths accordingly.**

Create `D:\dev\msvs\msvc-14.44.17.14\VC\Auxiliary\Build\vcvarsall.bat`:
```
call "%~dp0\..\..\..\vcvars-x64.bat"
call "%~dp0\..\..\..\..\sdk-10.0.26100.15\vcvars-x64.bat"
```
This needs to be here so NVCC doesn't fail with "nvcc fatal : Host compiler targets unsupported OS" (see https://forums.developer.nvidia.com/t/nvcc-fatal-host-compiler-targets-unsupported-os/83401/3), but we also need `vcvarsall.bat` because Python requires it.

Then, in `setup.py`, at the top, do this monkey patch:
```
from setuptools import msvc
MSVC_BASE = r'D:\dev\msvs\msvc-14.44.17.14'
def _msvc14_find_vcvarsall(plat_spec):
    return MSVC_BASE + r'\VC\Auxiliary\Build\vcvarsall.bat', MSVC_BASE + r'\VC\Redist\MSVC\14.44.35112\x64\Microsoft.VC143.CRT'
msvc._msvc14_find_vcvarsall = _msvc14_find_vcvarsall
# This is so `torch` doesn't emit the warning
# "W0221 Lib\site-packages\torch\utils\cpp_extension.py:484] Error checking compiler version for cl: [WinError 2] The system cannot find the file specified". AFAICT it's not needed for anything else.
if 'CXX' not in os.environ:
    os.environ['CXX'] = MSVC_BASE + r'\VC\Tools\MSVC\14.44.35207\bin\Hostx64\x64\cl.exe'
```

Finally, if you normally use GCC via MSYS (as per https://github.com/valtron/llvm-stuff/wiki/Building-Python-extension-modules-with-MinGW), you'll have to remove/comment out `compiler=mingw32` in `~/pydistutils.cfg`.

People sure do love their global variables...