## [English Documentation](#whats-it-for)

## 有什么用

* 反汇编二进制文件，并生成同名的`.py`，支持
  * 脚本: `scripts\*.dat` 
  * 数据: `text\*.tbl`
* 执行`.py`文件，会重新生成对应的二进制文件
* 目前支持
  * [闪之轨迹3](https://github.com/Ouroboros/Falcom/tree/master/Decompiler2/Falcom/ED83)
  * [闪之轨迹4](https://github.com/Ouroboros/Falcom/tree/master/Decompiler2/Falcom/ED84)
* 反汇编结果在右边目录有例子


## 如何运行

需要 Pyhton 3.10 或更新版本，**从 Python 3.9 开始不支持 Windows 10 之前的系统**

你可以
1. 到 [官网](https://www.python.org/downloads/) 下载
2. 到 [Release](https://github.com/Ouroboros/Falcom/releases/tag/python-3.10.0-embed-amd64) 下载打包好依赖的版本


## 如何安装

1. Clone 或者 [下载](https://github.com/Ouroboros/Falcom/archive/refs/heads/master.zip) 本 repo 到目录 `<FalcomRepo>`
2. 安装 [PyLibs](https://github.com/Ouroboros/PyLibs)（Release 里的已经打包了），如果你会用 pip
      * `pip install git+https://github.com/Ouroboros/PyLibs`
      * `pip install <Local/Path/To/PyLibs>`
3. 如果 Python 是从官网安装的，需要在 [系统环境变量](https://www.architectryan.com/2018/08/31/how-to-change-environment-variables-on-windows-10/) 里增加一条`PYTHONPATH`，值是`<FalcomRepo>\Decompiler2`

   如果是在 Release 下载的，需要修改`py.bat`里的`Decompiler2`目录，然后运行`py.bat`启动 Python


## 如何使用

* 如果是在官网安装的，并且已经关联`.py`，那就可以把`.py`当成`.exe`来用，双击、拖曳都可以
* 如果是在 Release 下载的，就需要在`cmd`里运行`py.bat scena2py.py`
* 命令行的基础知识就不啰嗦了


### scena2py.py

```
scena2py.py a0000.dat

scena2py.py a0000.dat m3050.dat

for %i in (*.dat) do @scena2py.py %i
```

### tbl2py.py

目前支持下列 tbl:
* t_name
* t_attach
* t_evtable
* t_mons

```
tbl2py.py t_name.tbl

tbl2py.py t_name.tbl t_attach.tbl

for %i in (*.tbl) do @tbl2py.py %i
```

## 为什么有部分文件无法反汇编

* 有些是`闪之轨迹1/2`直接复制过来的
* 有些是包含无效数据，但是脚本里没有引用，所以对游戏没有影响
* 以下是闪之轨迹3的损坏文件列表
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
* 以下是闪之轨迹4的损坏文件列表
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


============


## What's it for

* Disassemble the binary and generate a `.py` of the same name, supporting the following file types:
  * Scripts: `scripts\*.dat` 
  * Data: `text\*.tbl`
* Execute the generated `.py` files, which will regenerate the corresponding binaries
* Currently supports
  * [Trails of Cold Steel 3](https://github.com/Ouroboros/Falcom/tree/master/Decompiler2/Falcom/ED83)
  * [Trails of Cold Steel 4](https://github.com/Ouroboros/Falcom/tree/master/Decompiler2/Falcom/ED84)
* Check the sidebar on the right for sample output


## Prerequisites

Requires Pyhton 3.10 or newer, **not supported on systems prior to Windows 10 since Python 3.9**

You can either
1. go to [Official Site](https://www.python.org/downloads/) to download Python
2. go to [Release](https://github.com/Ouroboros/Falcom/releases/tag/python-3.10.0-embed-amd64) to download a pre-packed Python with all dependencies


## How to install

1. Clone or [Download](https://github.com/Ouroboros/Falcom/archive/refs/heads/master.zip) this repository to the directory `<FalcomRepo>`.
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

The following tbl's are currently supported:
* t_name
* t_attach
* t_evtable
* t_mons

```
tbl2py.py t_name.tbl

tbl2py.py t_name.tbl t_attach.tbl

for %i in (*.tbl) do @tbl2py.py %i
```

## Why some of the files can't be disassembled

* Data is directly copied from `Trails of Cold Steel 1` or `Trails of Cold Steel 2`.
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