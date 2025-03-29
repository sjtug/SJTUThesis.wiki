TeX/LaTeX 并不是单独的程序，现在的 TeX 系统都是复杂的软件包，里面包含各种排版的引擎、编译脚本、格式转换工具、管理界面、配置文件、支持工具、字体及数以千计的宏包和文档。一个 TeX 发行版（Distribution）就是把所有这样的部件都集合起来，打包发布的软件。

以下列举了一些较为流行发行版以及所支持的操作系统：

发行版          | Linux | macOS | Windows
----------------|-------|-------|-------
TeX Live        |  yes  |  yes  |  yes
MacTeX          |       |  yes  |
MiKTeX          |  yes  |  yes  |  yes
CTeX 套装       |       |       |  yes

[TeX Live](https://www.tug.org/texlive/) 是由 [TUG](https://www.tug.org/) (TeX User Group，TeX 用户组) 发布的一个发行版；
TeX Live 可以在类 Unix/Linux、macOS 和 Windows 等不同的操作系统平台下安装使用，并且提供相当可靠的工作环境。

[MacTeX](https://www.tug.org/mactex/) 则是 TeX Live 在 macOS 下的一个独立的发行版，除 TeX Live 之外还包含一些 Mac 专有的文档和程序。

[MiKTeX](https://miktex.org/) 是由 Christian Schenk 开发的一个 Windows 系统下的发行版，目前也支持 Linux 和 macOS。MiKTeX 的优点是可以在编译时根据需要自动安装宏包。

[CTeX 套装](http://www.ctex.org/CTeX) 是由中国科学院的吴凌云制作并维护的一个面向中文用户的 Windows 系统下的发行版；这个发行版事实上是对另一个发行版 MiKTeX 的再包装。CTeX 套装自 2012 后再无更新，已不能适应当前 TeX 中文技术的发展，故不推荐使用 CTeX 套装。

本模板 **推荐使用 TeX Live/MacTeX 或 MiKTeX 的最新版。** 所有文件可以从 [SJTUG 镜像源](https://mirrors.sjtug.sjtu.edu.cn) 获取。

## 安装 TeX Live

### 在线安装

安装文件下载：

Windows: [`install-tl-windows.exe`](https://mirrors.sjtug.sjtu.edu.cn/ctan/systems/texlive/tlnet/install-tl-windows.exe)

Unix/Linux: [`install-tl-unx.tar.gz`](https://mirrors.sjtug.sjtu.edu.cn/ctan/systems/texlive/tlnet/install-tl-unx.tar.gz)

<details>
  <summary>在 Windows 上安装</summary>
  <p>以管理员权限运行文件 <code>install-tl-windows.exe</code> 进行安装，推荐安装时关闭杀毒软件。</p>
  <ul>
    <li>
      <p>一般以完整安装为宜，选择“Simple install (big)” 即可；</p>
      <p align="center">
        <img src="https://user-images.githubusercontent.com/15205102/44100353-7bf87df8-a017-11e8-9822-5cdea98e32cb.png" width="53%" />
      </p>
    </li>
    <li>
      <p>勾选“Change default repository”，并选择国内镜像源；校内用户推荐选择 SJTUG 镜像源，可以节省大量的下载时间。</p>
      <p align="center">
        <img src="https://user-images.githubusercontent.com/15205102/44100416-a3d88070-a017-11e8-9b86-ea67882cd5f8.png" width="92%" /><br />
        <img src="https://user-images.githubusercontent.com/15205102/44100445-b547c28a-a017-11e8-91a5-a8baf6739e78.png" width="92%" />
      </p>
    </li>
  </ul>
</details>

<details>
  <summary>在 Linux 上安装</summary>
  <p>Linux 发行版的软件源通常包括一套 TeX Live，可以使用 Linux 发行版自带的包管理器来安装和使用。但是发行版软件源通常更新不及时，所以推荐自己从 CTAN 安装由 TUG 官方发布的 TeX Live。</p>
  <p>解压文件 <code>install-tl-unx.tar.gz</code>，进入解压后的目录运行里面的  <code>install-tl</code> 脚本进行安装。默认是安装在 <code>/usr/local/texlive/</code> 路径下，需要以 root 权限安装，即运行：</p>
  <pre>sudo ./install-tl</pre>
  <ul>
    <li>
      <p>在线安装默认会自动选择一个 CTAN 镜像源，也可以使用 <code>-repository</code> 选项指定镜像源，例如使用 SJTUG 镜像源：</p>
      <pre>sudo ./install-tl -repository https://mirrors.sjtug.sjtu.edu.cn/ctan/systems/texlive/tlnet</pre>
    </li>
    <li>
      <p>更方便的方式则是在图形界面下进行安装；<code>install-tl</code> 是 Perl 脚本，启动图形界面需要系统安装 Perl 图形界面库 <code>perl-tk</code>，以 Ubuntu 为例：</p>
      <pre>sudo apt-get install perl-tk</pre>
      <p>之后使用 <code>-gui</code> 选项即可启动图形界面：</p>
      <pre>sudo ./install-tl -gui=perltk</pre>
      <p align="center">
        <img src="https://github.com/stone-zeng/stone-zeng.github.io/blob/51e50b779151894b68d3e590aaf43ac197fbcbf0/images/install-texlive-ubuntu/texlive-gui.png?raw=true" width="92%" />
      </p>
      <p><strong>推荐将“创建指向系统目录的符号链接”选项设置为“是”</strong></p>
    </li>
  </ul>
</details>

### 离线安装

安装镜像下载：[`texlive.iso`](https://mirrors.sjtug.sjtu.edu.cn/ctan/systems/texlive/Images/texlive.iso)

下载完成后挂载镜像，进入镜像目录。Windows 系统双击运行文件 `tl-install-windows.bat` 启动安装程序；Linux 系统运行文件 `tl-install` 启动安装程序。安装过程与在线安装基本一致。

## 安装 MacTeX

安装文件下载：[`MacTeX.pkg`](https://mirrors.sjtug.sjtu.edu.cn/ctan/systems/mac/mactex/MacTeX.pkg)

<details>
  <summary>在 macOS 上安装</summary>
  <p>macOS 推荐使用原生的 MacTeX 安装程序，打开 pkg 文件按步骤引导使用即可。</p>
  <ul>
    <li>
      <p><a href="https://brew.sh/">Homebrew</a> 用户也可以通过 <a href="https://github.com/Homebrew/homebrew-cask">Homebrew-Cask</a> 安装:</p>
      <pre>brew install --cask mactex</pre>
      <p>如果只想安装 TeX Live 而不安装 MacTeX 附带的 GUI 软件，可执行：</p>
      <pre>brew install --cask mactex-no-gui</pre>
    </li>
  </ul>
</details>

## 安装或更新宏包

当某些宏包没有在发行版中预装或者需要更新的时候，需要用户自行安装或更新。现代的 TeX 发行版都会提供包管理器帮助我们完成这项工作。

TeX Live 的包管理器叫 TeX Live Manager，有命令行和图形界面两种使用方式。注意在更新宏包之前，先确定自己安装的是最新版本的 TeX Live，TeX Live 是不支持跨版本自动更新的。

<details>
  <summary>命令行</summary>
  <p>建议使用前将源设置为国内镜像，校内用户可使用 SJTUG 镜像源：</p>
  <pre>tlmgr option repository https://mirrors.sjtug.sjtu.edu.cn/ctan/systems/texlive/tlnet</pre>
  <p>更新 <code>tlmgr</code> 包管理器：</p>
  <pre>tlmgr update --self</pre>
  <p>更新所有宏包：</p>
  <pre>tlmgr update --all</pre>
  <p>安装 <code>biblatex-gb7714-2015</code> 宏包：</p>
  <pre>tlmgr install biblatex-gb7714-2015</pre>
  <p>注：根据安装方式的不同，执行以上命令可能需要 管理员/root 权限。</p>
</details>

<details>
  <summary>图形界面</summary>
  <ul>
    <li>
      <p>Windows 上 TeX Live 安装时会在开始菜单创建 TeX Live Manager 快捷方式，打开后载入软件仓库，选中要安装（更新）的宏包，点安装（更新）按钮即可；</p>
      <p align="center">
        <img src="https://pic2.zhimg.com/80/2121e720a0b894b64bd1c10421606de7_hd.jpg" width="76%" />
      </p>
    </li>
    <li>
      <p>Linux 上可以通过给 <code>tlmgr</code> 命令添加选项 <code>--gui</code> 启动图形界面，需要系统已安装 Perl 图形界面库 <code>perl-tk</code>；</p>
      <pre>tlmgr --gui</pre>
    </li>
    <li>
      <p>macOS 上的 MacTeX 是基于 TeX Live 的，所以也可以类似地使用 TeX Live Manager；不过 MacTeX 附带一个更好看的图形界面叫 TeX Live Utility，使用方法也是类似的。</p>
    </li>
  </ul>
  <p>注：使用图形界面方式时同样推荐先将源设置为国内镜像。</p>
</details>

MiKTeX 的宏包更新方式参见下一节。

## 安装 MiKTeX

MiKTeX 的安装过程十分简单，可以根据以下官方教程进行安装：

* [在 Windows 上安装](https://miktex.org/howto/install-miktex)：[下载地址](https://mirrors.sjtug.sjtu.edu.cn/ctan/systems/win32/miktex/setup/windows-x64/)
* [在 macOS 上安装](https://miktex.org/howto/install-miktex-mac)：[下载地址](https://mirrors.sjtug.sjtu.edu.cn/ctan/systems/win32/miktex/setup/darwin-x86_64/)
* [在 Linux 上安装](https://miktex.org/howto/install-miktex-unx)

安装完成后建议立即更新宏包：与上一节的 TeX Live 或 MacTeX 更新方式不同的是，MiKTeX 用户需要在 MiKTeX Console 图形界面左侧的“更新”选项卡中进行更新，建议更新前将源设置为国内镜像，校内用户可使用 SJTUG 镜像源：`https://mirrors.sjtug.sjtu.edu.cn`。

自动构建工具 [`latexmk`](http://personal.psu.edu/jcc8//software/latexmk-jcc/) 依赖于 [`perl`](https://www.perl.org/)，MiKTeX 用户如需使用 `latexmk` 请自行安装 `perl` 解释器。
