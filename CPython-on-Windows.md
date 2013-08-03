### CPython 2.x

* Installa Python 2.x x64
* Installa distribute [guida](http://packages.python.org/distribute/)
* Installa pip [guida](http://www.pip-installer.org/en/latest/installing.html)
* Aggiungere C:\Python27;C:\Python27\Scripts al PATH

NB: problemi ad installare pacchetti nativi

### Versione installata

`python -c "import sys; print(sys.version)"`

### Installazione dei pacchetti nativi

Per la compilazione e' necessario lo stesso compilatore utilizzato per buildare Python. Il compilatore viene cercato nel sistema tramite l'environment var icavata da questo script:

``` py
import distutils, distutils.log, distutils.msvc9compiler

distutils.log.set_threshold(distutils.log.DEBUG)
version = distutils.msvc9compiler.get_build_version()
vcvarsall = distutils.msvc9compiler.find_vcvarsall(version)

print(vcvarsall)

platform = distutils.msvc9compiler.PLAT_TO_VCVARS[distutils.util.get_platform()]
distutils.msvc9compiler.query_vcvarsall(version, platform)
```

[Unofficial Windows Binaries for Python Extension Packages](http://www.lfd.uci.edu/~gohlke/pythonlibs/)

````
"C:\Program Files (x86)\Microsoft Visual Studio 11.0\VC\vcvarsall.bat"
SET VS90COMNTOOLS=C:\Program Files (x86)\Microsoft Visual Studio 11.0\VC\
SET VS100COMNTOOLS=C:\Program Files (x86)\Microsoft Visual Studio 11.0\VC\
````