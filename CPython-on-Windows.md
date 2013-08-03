### CPython 2.x

* Installa Python 2.x x64
* Installa distribute [guida](http://packages.python.org/distribute/)
* Installa pip [guida](http://www.pip-installer.org/en/latest/installing.html)
* Aggiungere C:\Python27;C:\Python27\Scripts al PATH

NB: problemi ad installare pacchetti nativi

### Versione installata

`python -c "import sys; print(sys.version)"`

### Installazione dei pacchetti nativi

Per la compilazione e' necessario lo stesso compilatore utilizzato per buildare Python. Il compilatore viene cercato nel sistema tramite l'environment var ricavata da questo script:

``` python
import distutils, distutils.log, distutils.msvc9compiler

distutils.log.set_threshold(distutils.log.DEBUG)
version = distutils.msvc9compiler.get_build_version()
vcvarsall = distutils.msvc9compiler.find_vcvarsall(version)

print(vcvarsall)

platform = distutils.msvc9compiler.PLAT_TO_VCVARS[distutils.util.get_platform()]
distutils.msvc9compiler.query_vcvarsall(version, platform)
```

bisogna installare il compilatore C++ corrispondente, oppure utilizzarne un'altra versione in questo modo:

`SET VS100COMNTOOLS=%VS110COMNTOOLS%`

In alternativa si possono scaricare i pacchetti gia compilati da qua: [Unofficial Windows Binaries for Python Extension Packages](http://www.lfd.uci.edu/~gohlke/pythonlibs/)

