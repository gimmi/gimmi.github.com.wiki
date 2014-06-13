### CPython

* Installa Python
* Installa setuptools e pip [guida](http://www.pip-installer.org/en/latest/installing.html)
  * Se si usa un proxy e' installare utilizzando la seguente procedura

```
SET https_proxy=http://ggherardi:secret@proxy.domain.it:8090
curl -k -o ez_setup.py https://bootstrap.pypa.io/ez_setup.py
py -3 ez_setup.py --insecure
curl -k -o get-pip.py https://bootstrap.pypa.io/get-pip.py
py -3 get-pip.py
```

* <del>Aggiungere C:\Python27;C:\Python27\Scripts al PATH</del> Non piu necessario, vedi [LINK](http://stackoverflow.com/a/17245543/66629)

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

### Virtualenv in Python 3.3+

```bat
PUSHD %~dp0
IF EXIST .venv GOTO ACTIVATE
python -mvenv .venv
CD .venv
curl -k -o ez_setup.py https://bitbucket.org/pypa/setuptools/raw/bootstrap/ez_setup.py
Scripts\python ez_setup.py
curl -k -o get-pip.py https://raw.github.com/pypa/pip/master/contrib/get-pip.py
Scripts\python get-pip.py
Scripts\pip install -r ..\requirements.txt
CD ..
:ACTIVATE
CALL .venv\Scripts\activate.bat
POPD
```

### Installazione pacchetti locali senza virtualenv

`pip install -r requirements.txt -t lib/`

Per vedere le librerie nel programma

```py
if __name__ == '__main__':
    import sys
    import os.path
    sys.path.insert(0, os.path.join(os.path.dirname(__file__), 'lib'))
```

### Accesso a SQLServer

[pypyodbc](https://code.google.com/p/pypyodbc/)

```
pip install pypyodbc
```

```py
import pypyodbc
conn_str = 'Driver={SQL Server Native Client 11.0};Server=.\\SQLEXPRESS;Database=LogFaces;Trusted_Connection=yes'

with pypyodbc.connect(conn_str) as conn:
    with conn.cursor() as cur:
        for row in cur.execute("select top 10 * from lfs_log (nolock)").fetchall():
            for field in row:
                print(field, end=' ')
```
