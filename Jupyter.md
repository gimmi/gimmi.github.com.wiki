Run from docker

```
docker run -it --rm --name jupyter -p 8888:8888 `
    -v "$(Resolve-Path .):/home/jovyan/work" `
    jupyter/scipy-notebook
```

Load JSON-Lines

```
import pandas as pd

logentries = pd.read_json('logentries.json', lines=True, convert_dates=['t'], keep_default_dates=False)
logentries.rename(columns={'t': 'timestamp', 'n': 'name', 'v': 'value'}, inplace=True)
logentries.head()
```