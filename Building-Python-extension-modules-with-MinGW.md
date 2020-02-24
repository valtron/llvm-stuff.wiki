Here, `$PY` is the path of your Python 3.4+ installation from http://python.org.

1. Setuptools assumes you have MSVC if you use Windows. To change the default compiler it uses, in `$PY/Lib/distutils`, create `distutils.cfg`:

    ```
    [build]
    compiler=mingw32
    ```

    - You can also manually set the compiler each time you run `setup.py`: `python setup.py --compiler=mingw32`; but there's no way (that I found) to change it when using pip (`CC=gcc pip install ...` doesn't work).

2. In `$PY/Lib/distutils/cygwincompiler.py`, add these lines right before the `else:` clause of `get_msvcr`:
    
    ```python
    elif msc_ver[:2] == '19':
        # VS2015 / MSVC 14.0; works without anything, somehow
        return []
    ```

Extension modules *should* build now.

## Credits

- Thanks to [@alkalinin](https://github.com/alkalinin) for the info that MSVC 14 doesn't need a runtime library, and about the `--compiler` flag to setuptools