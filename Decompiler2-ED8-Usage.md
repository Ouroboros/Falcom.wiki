## 环境

需要 Python 3.10，可以在 [Release](https://github.com/Ouroboros/Falcom/releases/tag/python-3.10.0-embed-amd64) 下载

## 使用示例

### scena2py.py

```
scena2py.py a0000.dat

scena2py.py a0000.dat m3050.dat

for %i in (*.dat) do @scena2py.py %i

```

### tbl2py.py

目前仅支持下列 tbl:
* t_name
* t_attach
* t_evtable
* t_mons

```
tbl2py.py t_name.tbl

tbl2py.py t_name.tbl t_attach.tbl

for %i in (*.tbl) do @tbl2py.py %i

```