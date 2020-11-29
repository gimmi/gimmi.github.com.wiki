Run from docker

```
docker run -it --rm --name jupyter -p 8888:8888 `
    -v "$(Resolve-Path .):/home/jovyan/work" `
    jupyter/scipy-notebook
```

Compare with SQL

[Pandas vs SQL](https://pandas.pydata.org/pandas-docs/stable/getting_started/comparison/comparison_with_sql.html)

## Sample

```python
import pandas as pd
import numpy as np
```

Load [JSON lines](https://jsonlines.org/) file

```python
logentries = pd.read_json('logentries.jsonl', lines=True, convert_dates=['t'], keep_default_dates=False)
logentries.rename(columns={'t': 'timestamp', 'n': 'name', 'v': 'value'}, inplace=True)
logentries.head()
```

Keep only `tick`, indexed by `timestamp`

```python
ticks = logentries[logentries['name'] == 'tick'].set_index('timestamp', verify_integrity=True)
ticks.head()
```

Create a index of all millisenconds from the first tick to the last tick

```python
pd.date_range(start=ticks.index.min(), end=ticks.index.max(), freq='ms')
```
