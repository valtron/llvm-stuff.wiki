Here, `$PY35` is the path of your Python 3.5 installation from http://python.org.

1. In `$PY35/Lib/distutils`, create `distutils.cfg`:

    ```
    [build]
    compiler=mingw32
    ```
2. In `$PY35/Lib/distutils/cygwincompiler.py`, add these lines right before the `else:` clause or `get_msvcr`:
    
    ```python
    elif msc_ver == '1900':
        # VS2015 / MSVC 14.0
        return ['vcruntime140']
    ```
3. Copy `$PY/vcruntime140.dll` to `$PY/libs/vcruntime140.dll`.

Extension modules *should* build now, but I haven't thoroughly tested this yet.