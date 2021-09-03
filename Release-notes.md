# Release notes

## 3.2.4 (2021-08-31)

* Much better `find_caller()` interface and implementation

* `basename()` can optionally `follow=` symlinks

* Added `ls_dir()`, a `--dryrun` friendly version of `Path.iterdir()`


## 3.1.9 (2021-08-23)

* Automatically relativize `symlink()`

* `run(passthrough=)` now accepts a file-like object (and passes through to it)

* `[un]tar()` renamed to `[de]compress()`, support `.gz`, `.xz` or `.zip` (from filename extension)

* Added `overwrite=` flag in file operation functions

* Simplified default log formats

* Added `checksum()`

* Enhanced python detection in `pyenv` module


## 3.0.8 (2021-07-22)

* Replaced `auto_install()` function with `@AutoInstall` decorator

* Accept `pathlib.Path` in `run()`


## 3.0.3 (2021-07-15)

* Dropped support for python2

* Corrected ``@thread_local_property`` decorator

* Added ``runez.http``
