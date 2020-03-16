### CPython

* Installa Python
* <del>Installa setuptools e pip [guida](http://www.pip-installer.org/en/latest/installing.html)</del> Non piu necessario da Python 3.4+ o 2.7.9+
* <del>Aggiungere C:\Python27;C:\Python27\Scripts al PATH</del> Non piu necessario, vedi [LINK](http://stackoverflow.com/a/17245543/66629)

### Utilizzo di PIP

```
py -m pip
```

[REF](https://stackoverflow.com/a/48364163/66629)

### PIP behind corporate proxy

* inspect config file locations and values

```
py -mpip config --verbose list
```

* Download [cacert.pem](https://curl.haxx.se/docs/caextract.html)
* Append the custom certificates to file
* Setup pip

```
py -mpip config --user set global.cert "C:\my\path\cacert.pem"
py -mpip config --user set global.proxy "http://ggherardi:secret@proxy.domain.it:8090"
```

### Installazione dei pacchetti nativi

Vedi [Microsoft Visual C++ Compiler for Python 2.7](https://www.microsoft.com/en-us/download/details.aspx?id=44266) e [pythonwheels](http://pythonwheels.com/)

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

### Virtualenv in Python 3.4+

```bat
IF EXIST "%~dp0venv" GOTO ACTIVATE
py -3 -mvenv "%~dp0venv"
"%~dp0venv\Scripts\pip.exe" install -r "%~dp0requirements.txt"
:ACTIVATE
CALL "%~dp0venv\Scripts\activate.bat"
```

### Installazione pacchetti precompilati

```cmd
easy_install binary_installer_built_with_distutils.exe
```

[LINK](http://stackoverflow.com/a/5442340/66629)

### Installazione pacchetti locali senza virtualenv

`pip install -r requirements.txt -t lib/`

Per vedere le librerie nel programma

```py
if __name__ == '__main__':
    import sys
    import os.path
    sys.path.insert(0, os.path.join(os.path.dirname(__file__), 'lib'))
```

### Accesso a PostgreSQL

```
(venv) C:\> easy_install psycopg2-2.5.4.win32-py2.7-pg9.3.5-release.exe
```

```py
conn = psycopg2.connect('host=localhost port=5432 dbname=prova user=postgres password=postgres')
cur = conn.cursor()
cur.execute("SELECT * FROM prova_table")
print(cur.fetchone())
```

[LINK](http://www.stickpeople.com/projects/python/win-psycopg/)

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