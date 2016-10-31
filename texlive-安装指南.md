介绍三个平台安装texlive的方式。

## 安装镜像下载

由于没有从 [交大镜像站](ftp://ftp.sjtu.edu.cn) 上找到 CTAN 镜像，推荐使用 [中科大镜像站](http://mirrors.ustc.edu.cn) 提供的安装包:

[texlive2016-20160523.iso](http://mirrors.ustc.edu.cn/CTAN/systems/texlive/Images/texlive2016-20160523.iso)

葡萄上有2015版的iso，百度也可以找到百度网盘的版本，官网的网络安装包速度较慢，不推荐。

## Windows平台

使用虚拟光驱挂载安装镜像，进入驱动器目录双击运行`tl-install-windows.bat`即可启动安装程序，按照提示完成安装即可。(Win8及以上系统自带虚拟光驱，双击iso文件即可挂载)

## Linux平台

流行的Linux发行版的包管理器均提供了texlive，可以直接进行安装。

附从镜像安装的方法(Ubuntu为例)：

* 安装`perl-tk`以便启动可视化安装界面：
```bash
$ sudo apt-get install perl-tk
```
* 挂载安装镜像到`/mnt`目录:
```bash
$ sudo mount -t  iso9660 -o loop texlive*.iso /mnt/
```
* 进入`/mnt`目录并启动安装程序
```bash
$ cd /mnt
$ sudo ./install-tl --gui=perltk
```
* **将create symlinks in system directories后面的选项设置为Yes**，如下图所示，点击顺序：青－》红－》蓝－》黄。等待安装结束即可。
![安装示意](https://raw.githubusercontent.com/wiki/OnceMore2020/SJTUThesis/images/texlive-install.png)

## Mac平台
OS X 上推荐安装[MacTeX](https://tug.org/mactex/aboutmactex.html)安装，可直接下载`*.pkg`文件安装:

[点击下载MacTex.pkg](http://mirrors.ustc.edu.cn/CTAN/systems/mac/mactex/MacTeX.pkg)

也可以通过[homebrew cask](https://github.com/caskroom/homebrew-cask/blob/master/Casks/mactex.rb)安装:

* 安装homebrew:
```bash
$ ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```
* 安装homebrew-cask:
```bash
$ brew tap caskroom/cask
```
* 修改MacTeX下载镜像以加速:
```bash
$ brew cask edit mactex
```
替换第5行的url为[http://mirrors.ustc.edu.cn/CTAN/systems/mac/mactex/MacTeX.pkg](http://mirrors.ustc.edu.cn/CTAN/systems/mac/mactex/MacTeX.pkg)
* 开始安装:
```bash
$ brew cask install mactex
```
