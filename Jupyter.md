Run from docker

```
docker run -it --rm --name jupyter -p 8888:8888 `
    -v "$(Resolve-Path .):/home/jovyan/work" `
    jupyter/scipy-notebook
```

Compare with SQL

[Pandas vs SQL](https://pandas.pydata.org/pandas-docs/stable/getting_started/comparison/comparison_with_sql.html)

Load JSON-Lines

```
import pandas as pd

logentries = pd.read_json('logentries.jl', lines=True, convert_dates=['t'], keep_default_dates=False)
logentries.rename(columns={'t': 'timestamp', 'n': 'name', 'v': 'value'}, inplace=True)
logentries.head()
```
