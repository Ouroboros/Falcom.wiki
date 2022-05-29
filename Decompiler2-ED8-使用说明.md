## [English Documentation](https://github.com/Ouroboros/Falcom/wiki/Decompiler2-ED8-Usage)

## 特别鸣谢
* [SenScriptsDecompiler](https://github.com/TwnKey/SenScriptsDecompiler)
* [ColdSteel3Tools](https://github.com/nnguyen259/ColdSteel3Tools)
* [CS3_TableEditor](https://github.com/ijedi1234/CS3_TableEditor)


## 有什么用

* 反汇编二进制文件，并生成同名的`.py`，支持
  * 脚本: `scripts\*.dat` 
  * 数据: `text\*.tbl`
* 执行`.py`文件，会重新生成对应的二进制文件
* 目前支持
  * [空之轨迹 FC](https://github.com/Ouroboros/Falcom/tree/master/Decompiler2/Falcom/ED6)
  * [空之轨迹 SC](https://github.com/Ouroboros/Falcom/tree/master/Decompiler2/Falcom/ED62)
  * [闪之轨迹3](https://github.com/Ouroboros/Falcom/tree/master/Decompiler2/Falcom/ED83)
  * [闪之轨迹4](https://github.com/Ouroboros/Falcom/tree/master/Decompiler2/Falcom/ED84)
  * [创之轨迹](https://github.com/Ouroboros/Falcom/tree/master/Decompiler2/Falcom/ED85)
* 反汇编结果在右边目录有例子


## 如何运行

需要 Pyhton 3.10 或更新版本，**从 Python 3.9 开始不支持 Windows 10 之前的系统**

你可以
1. 到 [官网](https://www.python.org/downloads/) 下载
2. 到 [Release](https://github.com/Ouroboros/Falcom/releases/tag/python-3.10.0-embed-amd64) 下载打包好依赖的版本


## 如何安装

1. **[切换到最新的带数字的 tag](https://github.com/Ouroboros/Falcom/tags)**，然后 Clone 或者 [下载](https://github.com/Ouroboros/Falcom/archive/refs/heads/master.zip) 本 repo 到目录 `<FalcomRepo>`
2. 安装 [PyLibs](https://github.com/Ouroboros/PyLibs)（Release 里的已经打包了），如果你会用 pip
      * `pip install git+https://github.com/Ouroboros/PyLibs`
      * `pip install <Local/Path/To/PyLibs>`
3. 如果 Python 是从官网安装的，需要在 [系统环境变量](https://www.geeksforgeeks.org/pythonpath-environment-variable-in-python/) 里增加一条`PYTHONPATH`，值是`<FalcomRepo>\Decompiler2`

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

```
tbl2py.py t_name.tbl

tbl2py.py t_name.tbl t_attach.tbl

for %i in (*.tbl) do @tbl2py.py %i
```

## 为什么有部分文件无法反汇编

* 有些是`闪之轨迹1/2/3`直接复制过来的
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