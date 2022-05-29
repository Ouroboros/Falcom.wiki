## [中文文档](https://github.com/Ouroboros/Falcom/wiki/Decompiler2-ED8-%E4%BD%BF%E7%94%A8%E8%AF%B4%E6%98%8E)

## Special Thanks

* [SenScriptsDecompiler](https://github.com/TwnKey/SenScriptsDecompiler)
* [ColdSteel3Tools](https://github.com/nnguyen259/ColdSteel3Tools)
* [CS3_TableEditor](https://github.com/ijedi1234/CS3_TableEditor)

## What's it for

* Disassemble the binary and generate a `.py` of the same name, supporting the following file types:
  * Scripts: `scripts\*.dat` 
  * Data: `text\*.tbl`
* Execute the generated `.py` files, which will regenerate the corresponding binaries
* Currently supports
  * [Trails in the Sky FC / Sora no Kiseki FC / 空の軌跡 FC](https://github.com/Ouroboros/Falcom/tree/master/Decompiler2/Falcom/ED6)
  * [Trails in the Sky SC / Sora no Kiseki SC / 空の軌跡 SC](https://github.com/Ouroboros/Falcom/tree/master/Decompiler2/Falcom/ED62)
  * [Trails of Cold Steel 3 / Sen no Kiseki Ⅲ / 閃の軌跡 Ⅲ](https://github.com/Ouroboros/Falcom/tree/master/Decompiler2/Falcom/ED83)
  * [Trails of Cold Steel 4 / Sen no Kiseki IV / 閃の軌跡 Ⅳ](https://github.com/Ouroboros/Falcom/tree/master/Decompiler2/Falcom/ED84)
  * [Trails into Reverie / Hajimari no Kiseki / 創の軌跡](https://github.com/Ouroboros/Falcom/tree/master/Decompiler2/Falcom/ED85)
* Check the sidebar on the right for sample output


## Prerequisites

Requires Pyhton 3.10 or newer, **not supported on systems prior to Windows 10 since Python 3.9**

You can either
1. go to [Official Site](https://www.python.org/downloads/) to download Python
2. go to [Release](https://github.com/Ouroboros/Falcom/releases/tag/python-3.10.0-embed-amd64) to download a pre-packed Python 3.10 with all dependencies


## How to install

1. **[Switch to latest tag with number](https://github.com/Ouroboros/Falcom/tags)**, Clone or [Download](https://github.com/Ouroboros/Falcom/archive/refs/heads/master.zip) this repository to the directory `<FalcomRepo>`
2. (Skip when choosing the pre-packed package) Install [PyLibs](https://github.com/Ouroboros/PyLibs):
      * `pip install git+https://github.com/Ouroboros/PyLibs`
      * `pip install <Local/Path/To/PyLibs>`
3. If Python was installed from the official site, you need to [add an Environment Variable](https://www.geeksforgeeks.org/pythonpath-environment-variable-in-python/) with the name `PYTHONPATH` and value `<FalcomRepo>\Decompiler2`.

   If you downloaded it from Release, you need to modify the `Decompiler2` directory in `py.bat`, and then run `py.bat` to start Python


## How to use

* If you installed Python from the official website and it has `.py` associated with it, you can use `.py` as `.exe`, double-click or drag and drop files onto the .py files.
* If you downloaded it from Release, you need to run `py.bat scena2py.py` in `cmd`.
* RTFM for CLI basics


### scena2py.py

```
scena2py.py a0000.dat

scena2py.py a0000.dat m3050.dat

for %i in (*.dat) do @scena2py.py %i
```

### tbl2py.py

```
tbl2py.py t_name.tbl

tbl2py.py t_name.tbl t_attach.tbl

for %i in (*.tbl) do @tbl2py.py %i
```

## Why some of the files can't be disassembled

* Data is directly copied from `Trails of Cold Steel 1 / 2 / 3`.
* Data is invalid, but they are not used anywhere in the game thus does no harm
* Corrupted files in Trails of Cold Steel 3
  * r4400
  * chr_enemy_template
  * mon_template
  * mon000s
  * mon037_c00
  * mon042_c00
  * mon042_c01
  * mon046_c00
  * ply000
  * ply001
  * rob013_c00
* Corrupted files for Trails of Cold Steel 4
  * a0102
  * a0104
  * a0106
  * a0108
  * a2050
  * chr_enemy_template
  * mon_template
  * mon000s
  * mon027_c00
  * mon037_c00
  * mon042_c00
  * mon042_c01
  * mon046_c00
  * mon093
  * npcx03
  * npcx04
  * ply000
  * ply001
  * rob013_c00
  * mon426
  * rob030