---
title: "I use Arch btw"
published: 2026-11-27
description: 整理记录安装Arch Linux的过程（个人向），总结一些踩坑记录还有放弃windows的心路历程
tags: [tech, archlinux, system]
catecory: tech_guide
author: parallel
---
# 前言
本文既不是像nerd🤓一样用代码塞满整篇文章，也不是为表达自己独特性的嘉豪行为艺术，而是一个曾经的Windows爱好者在经历过Win XP和Win 7的优秀，而对Windows现状的落差表达十分的不满，最后决定放弃Windows，在另一个操作系统观望着Windows能够让用户重新回到舒适区的博文，当然不属于希望所有人都来使用Linux的邪教行为，只是为感兴趣的你在互联网提供一个有用的教程。

本文无法保证覆盖安装过程中的全部可能问题，所以文章未覆盖的问题请指出，作者将尽快更正:)

**关于更新**：这篇文章将是较大工程，会把大部分遇到的问题做一个汇总，所以行文周期会比较长，期间会有较多改动

# Chapter 1 **放弃Windows？**
POV：这是最后一天你按下导航栏的win键，点下电源选项后看到那熟悉但无可奈何的更新并关机，你叹了口气对自己说，这是最后一次更新Windows了。此前你曾经在网上找到了修改注册表的方法，像黑客般按下win+R并找到了注册表，经过了一系列照葫芦画瓢但完全看不懂的操作后，你成功让更新时间推迟到了2099年甚至更久，但是好景不长，一次心血来潮的更新让你体验到了微软为你精心（大雾）准备的新特性和更大更占内存的内置大模型以外，也让你的更新并关机死灰复燃。虽然在最近的更新中可以在设置中用图形界面推迟更新一个月之久，但早就被折磨了很久的你根本就不想再看见这条通知。

POV：Windows 10 死了。2025年10月14日，微软亲自为它的生命画下了圆满的句号。起初，大家只不过是为一个不如Win 7 完美，只是为了补救Win 8 的失败而推出的继任者送上最后一句吊唁，随后期待着新的、现代化的系统像曾经Win XP那样改变大家对电脑的想象，没人知道在不远的未来，一个集历史沉重包袱的大份之作将在其后给每个人一点小小的屎山震撼。
这一天你为了赶上最新的安全性补丁，不得不离开Win 10 安装上了Win 11。起初重新设计的动画和图标确实让人眼前一亮，但是随之而来超重的系统负载让你十年前的老电脑无法再承担打开超过20个页面的任务，EDGE首页、开始菜单、甚至是文件管理器内充斥着各种自家产品广告，任务管理器上密密麻麻的进程里出现了你基本用不上的本地模型，甚至右键桌面都会卡住一秒左右才能正常显示。所以，占用了这么多硬件资源，加入了这么多精美的动画，为什么依旧连保证一个系统流畅度的基本要求，一个世界闻名的公司会从2021年Win 11 发布后始终无法做到？

POV：已经不止一次看LLM大战PowerShell因为符号问题跑任务失败了。其实windows也没什么不好的，你只需要让agent注意处理bat的utf-8被命令行的gbk和utf-16读成乱码，powershell的重定向输出默认带BOM的utf-16le,powershell读不带BOM的utf-8中文乱码，cmd读utf-8的中文乱码，括号里有没有转义的)语法错误，set-content和add-content默认用ANSL与out-file不一致，out-file -encoding utf8强制写BOM，$outputencoding默认ASCLL中文经管道变？，在命令行chcp 65001后中文变锟斤拷，同一括号内set后%var%拿到旧值，裸展开带空格变量导致脚本终止，延迟展开后变量/路径等内带有！的！全部被吞，&在set值中如果未加引号后面的内容会被当命令执行，for /f默认delims连引号内空格也分割，if errorlevel 数字的意义是>=不是==，set /p空输入残留旧值，*.txt能匹配.txtabcd，==对大小写敏感，-eq对大小写不敏感，路径分隔符一大堆并且各个工具对每个分隔符支持不一

# Chapter 2 **Arch Linux？**
参考链接:

[wikipedia: archlinux](https://zh.wikipedia.org/wiki/Arch_Linux)

[archwiki](https://wiki.archlinux.org/title/Main_page)

大部分熟悉Windows系统的用户应该对系统的区分停留在单一的一条主线，各个Windows版本呈线性前进，XP后是7, 7后是8...一直到了现在的win 11

在Linux这个全新语境下则截然不同，或许是对git去中心化分布式的结构的一脉相承，Linux系统的版本也犹如树杈般异彩纷呈，每一个枝杈都有自己的独特风格。在这些分支中，ArchLinux显得格外出众：

Ubuntu 作为Linux界拥有使用者几乎最多的发行版，拥有最丰富的用户生态和教学资源，但是为了其覆盖性有着非常臃肿的预装内容，正如Windows中你甚至能找到上世纪遗留下来的拨号上网功能，这样的笨重性很难让用户进行充分的个性化；

Debian 有着非常好的稳定性，资源占用也小，但为了LTS（长期支持）放弃了对最新包的支持，就像在vibe coding时代还在对vscode代码补全瞠目结舌的人；

Mint 正如其名，方便初学者使用，但是过于用户友好以至于让你产生用win，但是在细节上对不上的违和感；

而arch，在兼容极致个性化的同时，还做到了对最新特色的支持（滚动更新，简称roll或滚），甚至成为SteamOS的基础，而成为各种对个性化高要求，且保证生产力的用户的中意之选。

## 哲学（Arch Way）
### KISS（Keep It Simple, Stupid）
### Simple
如果查看wiki对Arch Linux的配图，很突出的部分是其几乎还原一个电脑UI最简单的组成：黑白终端命令行、操作靠键盘完成，仿佛人为去掉了一切雕砌，留下了最原始最基础的部分，让人完全看清一个Linux系统是怎么组成的
### Freedom
而对其上层建筑的构建则完全由用户自定义：在一块几乎空白的地基上用手上的工具搭建起完整的桌面环境，最高度的自定义培育了最多样的桌面环境，成为个性表达和满足个人需求最合适的发行版
### New
滚动更新：近乎每天都有更新的发行版，虽然有时会成为新bug的试验场，但也使体验最新特性非常方便，AUR（Arch User Repository）的存在也使其有着包数量上的优势
### Wikipedia
archwiki：作为Arch系的圣经，wiki由个人编写并维护，在发行到现在已经形成非常完整的生态，堪称Linux的使用百科全书，为其他Linux发行版用户所借鉴

***作为个人用户来说，Arch is the BEST！***
# Chapter 3 **安装**
[archlinux installation](https://wiki.archlinux.org/title/Installation_guide)
这里参考archwiki的部分内容，同时对笔记本用户补充特殊安装指引
## pre-install
值得注意的是，各大厂商对于Windows的特别优化体现在专属控制中心、固件级交互驱动、硬件优化算法以及定制声画与通信套件等处

所以单系统linux在保留原有特性上存在一定难度。例如对于华硕会失去奥创中心和MUX显示模式切换，安装前需要斟酌，部分功能可以通过开源项目（supergfxctl）保留

除了单系统，其他可选方案包括双系统，虚拟机，Docker，wsl等，但除了双系统外其余并没有完全接触底层硬件，只能算是容器，长期使用并不方便，这里以单/双系统作为重点
## 制作启动盘
[installation guide](https://archlinux.org/download/#http-downloads)
### 验证签名
从上面的页面中选择合适的镜像下载方式（建议使用国内镜像）后在pwsh中输入
```powershell
# 预期的 SHA256 校验值（真实Hash值以guide给出的为准，该Hash值取于2026-11）
$expected = "01bcdcf01af2f7d58f2794899c834770d25c9bfc945bd092b32bb66672a4a216"
# 获取文件的实际校验值
$actual = (Get-FileHash .\archlinux-2026.11.01-x86_64.iso -Algorithm SHA256).Hash
# 比较并验证文件完整性
$actual -eq $expected
```
或者使用Gpg4win验证PGP签名，验证Hash能够满足大部分情况的需求，故不多赘述

### 制作安装介质
安装介质最常用的是U盘
[Ventoy 制作安装介质](https://www.ventoy.net/cn/doc_start.html)
参考手册完成U盘安装介质制作:
 - 格式化 U 盘安装 Ventoy 
 - 将 ISO 直接拷入 U 盘分区（分区方式选择GPT）
 - 启动时选择 grub2 模式引导

就可以插入USB在BIOS界面尝试启动安装了

## 正式安装
### 进入live环境
 - 进入BIOS界面后关闭安全启动（Secure Boot）
 - 选择从U盘启动
 - 选择Arch Linux install medium并Enter进入安装环境

进入后将以root身份执行命令，其身份提示符为'#'，对应地，普通用户为'$'
默认shell为zsh

### 关于逃课
在进入安装环境后可以使用官方脚本archinstall，但自动安装会破坏实操的参与感，除非需要快速解决，该方法不做推荐

### 网络连接
使用
```zsh
# 查看网卡是否存在
ip link
```
#### Wifi
对于WIFI连接，使用iwctl
```zsh
iwctl
```
然后就会以[iwd]# 为提示符显示
可以查看支持的参数
```zsh
help
```
找到并记住你的网卡
```zsh
device list
```
以wlp99s0为例
```
# 输出如下
Name       Powered    Adapter    Mode
---------------------------------------
wlp99s0    on         phy0       station
```
若处于关闭状态，使用
```zsh
device wlp99s0 set-property Powered on
```
扫描并列出周围网络
```zsh
station wlp99s0 scan
station wlp99s0 get-networks
```
这里将会列出可连接的网络，找到你的网络
尝试连接
```zsh
# 网络名存在空格时加""括起来
station wlp99s0 connect <your network>
```
会提示输入密码，在Linux中，密码输入时不会有任何提示，连'\*'也不会出现，直接盲打即可，输错了可以按住Back删除

**这样，你就连接上了互联网，而** ___真正的安装才刚刚开始___

### 系统时间设置
#### 时区设置
系统时间将影响软件包的签名校验和服务器的TLS证书正确，我们需要准确的系统时间

对于使用北京时间的用户，需要特别的设置所在时区
```zsh
# zsh中一切区分大小写
timedatectl set-timezone Asia/Shanghai
# 查看结果
timedatectl status
```
时间的准确与否将会影响后续软件包的获取

#### 双系统（win/linux）下的时间问题
Windows和Linux对于RTC（Real Time Clock）的解释方式不同造成了即使都使用UTC+8时区也会出现两个系统相差8小时的问题

Real Time Clock 即主板上的硬件时钟，关机后依靠主板上嵌入的小纽扣电池继续运行

Windows将其解释为本地时间，即UTC+8

而Linux将其解释为UTC+0

解决方式
改变Windows对RTC的解释方式
以Admin身份运行
```cmd
# RTC=UTC
reg add "HKLM\SYSTEM\CurrentControlSet\Control\TimeZoneInformation" /v RealTimeIsUniversal /t REG_DWORD /d 1 /f
```
重启后两系统时间就不会再冲突

### 硬盘分区（纯净硬盘）
硬盘分区是一个重要的部分，关系到长期使用的体验。

现代PC推荐的的分区是EFI（FAT32）+剩余（/+/home，Btrfs）

#### 创建硬盘分区
列出识别到的存储设备
```zsh
fdisk -l
```
输出类似：
```
# 双系统双磁盘物理隔离方案，此处为windows
Disk /dev/nvme0n1: 953.87 GiB, 1024209543168 bytes, 2000409264 sectors
Disk model: HFS001TEM9X174N
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes
Disklabel type: gpt
Disk identifier: ************************************

Device              Start        End    Sectors   Size Type
/dev/nvme0n1p1       2048     534527     532480   260M EFI System
/dev/nvme0n1p2     534528     567295      32768    16M Microsoft reserved
/dev/nvme0n1p3     567296 1939192462 1938625167 924.4G Microsoft basic data
/dev/nvme0n1p4 1939193856 1941155839    1961984   958M Windows recovery environment
/dev/nvme0n1p5 1941155840 1999876095   58720256    28G Microsoft basic data
/dev/nvme0n1p6 1999876096 2000408575     532480   260M Windows recovery environment

# 此处的磁盘archlinux
Disk /dev/nvme1n1: 953.87 GiB, 1024209543168 bytes, 2000409264 sectors
Disk model: Predator SSD GM7 1TB
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes
Disklabel type: gpt
Disk identifier: ************************************

Device            Start        End    Sectors   Size Type
/dev/nvme1n1p1     2048    2099199    2097152     1G EFI System
/dev/nvme1n1p2  2099200   10487807    8388608     4G Linux swap
/dev/nvme1n1p3 10487808 2000408575 1989920768 948.9G Linux filesystem


Disk /dev/zram0: 30.46 GiB, 32704036864 bytes, 7984384 sectors
Units: sectors of 1 * 4096 = 4096 bytes
Sector size (logical/physical): 4096 bytes / 4096 bytes
I/O size (minimum/optimal): 4096 bytes / 4096 bytes
```
需要记住被分区的磁盘名/dev/<目标磁盘>

|设备类型|标识符|第一分区|
|:---|:---:|---:|
|SATA硬盘 |/dev/sda|/dev/sda1|
|NVMe固态 |/dev/nvme0n1|/dev/nvme0n1p1|
|eMMC存储 |/dev/mmcblk0|/dev/mmcblk0p1|

用分区工具更改分区表：
```zsh
# 将会进入fdisk交互界面
fdisk /dev/<目标磁盘>
# 需要创建1G（建议值）的efi分区，用于UEFI启动
# 剩余的空间可以再分swap分区（建议4G），也可以后续创建虚拟分区
# 注意：如果在没有物理隔离的双系统分区时不需要再创建EFI分区，二者可以共用分区
```
#### swap? zram?
很多用户会选择swap和zram并存，但二者分别是什么？
##### 概念
 - swap是Linux上划分出的区域，用于内存吃紧时在硬盘上拓展出的额外可用空间，更熟悉的概念是手机上的拓展运存
 - zram则是直接把数据压缩后直接存放在内存中
##### 作用
 - swap由于写入存储，掉电后数据不会丢失，因而可以用于休眠（Hibernate）
 - zram因为写入内存，所以掉电后会丢失数据，但是读写速度高于swap，也不会产生SSD读写损耗，用于保证高读写性同时拓展内存容量
##### 选择
建议在现代笔记本上二者兼用，swap实现Hibernate功能，zram满足日常内存拓展使用

### 硬盘分区（双系统共享磁盘空间） 
//TODO
#### 格式化分区
```zsh
# 注意区分大小写，参数的大小写可能有不同含义
# 参数含义：-F FAT类型的参数 32 使用FAT32格式
mkfs.fat -F 32 /dev/<EFI系统分区>
# swap分区，按需取用
mkswap /dev/<swap系统分区>
# 剩下分区使用先进的Btrfs文件系统
# 优势在于可以实现系统回滚和写时复制
mkfs.btrfs /dev/<根分区>
```

#### 挂载分区
Windows使用盘符实现了多个独立的目录树

而在Linux文件有一个统一的目录树，由'/'作为根，各种文件系统挂载在不同的目录下
```txt
/
├── /etc    ──┐
├── /usr       ├──   # 我们使用的Btrfs文件系统
├── /home   ──┘
└── /efi              # 我们使用的FAT32文件系统
```
我们需要把分好的文件系统挂载到/上
```zsh
mount /dev/<根分区> /mnt
mount /dev/<EFI分区> /mnt/boot
swapon /dev/<swap分区>
```
挂载后Linux就可以通过目录树访问文件了

实例：插入U盘后我们也需要将其挂载在目录树上才能使用内部的文件

### 硬盘分区（双系统共享磁盘空间） 
//TODO
## 进入系统前的准备
### 镜像站选择
身处国内可能无法使用墙外的镜像站，墙的问题可以在装完系统后安装clash解决，这里我们需要
```zsh
# 获取国内可用镜像站
curl -L 'https://archlinux.org/mirrorlist/?country=CN&protocol=https' -o /etc/pacman.d/mirrorlist
```
### 安装必须的软件包
安装linux内核以及方便使用的包

正如前文所述，arch提供的是最干净最基础的环境，所以区别于其他linux系统，
这里的软件包几乎都需要手动指定安装
```
# 这里选择zen和lts内核，兼顾性能和稳定性
# vim是终端使用广泛的文本编辑器，本文也在此完成，sudo是临时提权工具
# openssh是常用的远程工具
# wget和curl是CLI下载工具
# man是命令行百科全书
# grub和efibootmgr分别管理bootloader和UFEI启动
# (单系统可不选)os-prober是多系统管理器，在grub中可找到可选配置
pacstrap -K /mnt \
    base linux-zen linux-lts linux-firmware \
    amd-ucode btrfs-progs dosfstools \
    networkmanager vim sudo \
    grub efibootmgr os-prober \
    base-devel git linux-zen-headers \
    openssh pciutils usbutils wget curl \
    man-db man-pages sof-firmware
```
#### Vim
这节包含Vim大部分快捷键的备忘，下面小节的使用一般只用到i/a编辑和:q, :w, :wq即可
```txt
模式切换

• Esc / Ctrl + [：返回普通模式
• i / I：在光标前 / 当前行首进入插入模式
• a / A：在光标后 / 当前行尾进入插入模式
• o / O：在当前行下方 / 上方新建一行并进入插入模式
• v / V / Ctrl + v：进入字符 / 行 / 块可视模式
• :：进入命令行模式

光标移动（普通模式）

• h / j / k / l：左 / 下 / 上 / 右移动一格
• w / b / e：跳到下一个词首 / 上一个词首 / 当前或下一个词尾
• 0 / ^ / $：跳到当前行首（第0列）/ 第一个非空字符 / 行尾
• gg / G：跳到文件第一行 / 最后一行
• Ctrl + u / Ctrl + d：向上 / 向下翻半屏
• Ctrl + f / Ctrl + b：向下 / 向上翻一页

编辑、复制与粘贴

• x：删除光标所在字符
• dd：剪切（删除）当前行
• yy：复制当前行
• p / P：在光标后 / 前粘贴
• u / Ctrl + r：撤销 / 重做
• .：重复上一次修改操作

查找与替换

• /关键词 / ?关键词：向后 / 向前查找
• n / N：跳到下一个 / 上一个匹配项
• * / #：向前 / 向后查找光标所在词
• :%s/旧词/新词/g：全文替换
• :nohlsearch：取消查找高亮

文件与退出（命令行模式）

• :w：保存文件
• :q / :q!：退出 / 强制退出不保存
• :wq / ZZ：保存并退出
• :set number（或 :set nu）：显示行号
```

### 配置系统
#### 自动挂载
mount只作用于当前环境，重启后挂载消失，所以需要让我们的文件系统在启动时被自动挂载
```txt
# 当前系统目录树结构图示意

/                        ← Live 环境的根目录
├── bin -> usr/bin
├── boot
├── dev
├── etc                  ← Live 环境的配置文件
├── home
├── proc
├── run
├── sys
├── usr
│   ├── bin
│   └── lib
├── var
└── mnt                  ← 新安装的 Arch Linux
    ├── bin -> usr/bin
    ├── boot             ← EFI 分区（假设挂载于此）
    ├── dev
    ├── etc
    │   ├── fstab
    │   ├── pacman.conf
    │   └── ...
    ├── home
    ├── proc
    ├── root
    ├── run
    ├── sys
    ├── usr
    │   ├── bin
    │   └── lib
    └── var
```
让文件系统正确自动挂载
```zsh
genfstab -U /mnt > /mnt/etc/fstab
```

```zsh
# 查看挂载情况
cat /mnt/etc/fstab
```
以我自己的为例
```txt
# Static information about the filesystems.
# See fstab(5) for details.

# <file system> <dir> <type> <options> <dump> <pass>
# /dev/nvme1n1p3
UUID=2d725ee4-28a1-450a-ae66-b2bee48ce141	/         	btrfs     	rw,relatime,compress=zstd:3,ssd,discard=async,space_cache=v2,subvol=/@	0 0

# /dev/nvme1n1p3
UUID=2d725ee4-28a1-450a-ae66-b2bee48ce141	/home     	btrfs     	rw,relatime,compress=zstd:3,ssd,discard=async,space_cache=v2,subvol=/@home	0 0

# /dev/nvme1n1p1
UUID=EA69-5B2F      	/efi      	vfat      	rw,relatime,fmask=0022,dmask=0022,codepage=437,iocharset=ascii,shortname=mixed,utf8,errors=remount-ro	0 2

# /dev/nvme1n1p2
UUID=91ea610d-cf19-4e42-9c6e-f19bb228b4b3	none      	swap      	defaults  	0 0
```

#### chroot到新系统
```zsh
arch-chroot -S /mnt
```
所做的也就是将上一小节的/mnt 作为当前的/（根目录）

#### 设置新系统的时间和时区
```zsh
ln -sf /usr/share/zoneinfo/Asia/Shanghai /etc/localtime
hwclock --systohc
```
#### 区域和本地化
```zsh
# 编辑 /etc/locale.gen，然后取消掉 en_US.UTF-8 UTF-8 和其他需要的 UTF-8 区域设置前的注释（#）
vim /etc/locale.gen
```

```zsh
# 生成locale信息
locale-gen
```

```zsh
# 编辑
vim /etc/locale.conf
# 设置LANG变量，这将决定系统的区域设置
# 添加LANG=en_US.UTF-8
```

#### 设置主机名
```zsh
# 填入你想要的主机名称，主机名将在联网环境中起到充足的标识作用
vim /etc/hostname
# 在文件内直接写入<主机名>
```

#### 设置root密码
```zsh
# 请务必记住这个root密码
# 找回密码可非常麻烦...
passwd
```
### 安装引导程序
前面必要软件包内提到了grub

grub是功能和支持最全面的引导加载程序

系统启动时需要指定启动位置
```zsh
grub-install --target=x86_64-efi --efi-directory=/efi --bootloader-id=GRUB
# efi-directory将会是EFI分区的挂载位置
# 选择一个bootloader-id，在本例被称为 GRUB
# 执行下面的命令来将 GRUB EFI 应用 grubx64.efi 安装到 esp/EFI/GRUB/
# 并将其模块安装到 /boot/grub/x86_64-efi/
```

接下来需要配置grub
```zsh
vim /etc/default/grub
```
这里是基础配置
 - loglevel=5指8级启动日志中选5级，这是能提供启动信息但不至于刷屏的信息密度。当然，启动日志可以在启动后由journalctl查看
 - GRUB\_SAVEDEFAULT 会记住上一次的启动选项
 - 双系统用户取消GRUB\_DISABLE\_OS\_PROBER=false的注释，对应前面OS Prober软件包
```
# GRUB boot loader configuration

GRUB_DEFAULT=saved
GRUB_TIMEOUT=5
GRUB_DISTRIBUTOR="Arch"
GRUB_CMDLINE_LINUX_DEFAULT="loglevel=5"
GRUB_CMDLINE_LINUX=""

# Preload both GPT and MBR modules so that they are not missed
GRUB_PRELOAD_MODULES="part_gpt part_msdos"

# Uncomment to enable booting from LUKS encrypted devices
#GRUB_ENABLE_CRYPTODISK=y

# Set to 'countdown' or 'hidden' to change timeout behavior,
# press ESC key to display menu.
GRUB_TIMEOUT_STYLE=menu

# Uncomment to use basic console
GRUB_TERMINAL_INPUT=console

# Uncomment to disable graphical terminal
#GRUB_TERMINAL_OUTPUT=console

# The resolution used on graphical terminal
# note that you can use only modes which your graphic card supports via VBE
# you can see them in real GRUB with the command `videoinfo'
GRUB_GFXMODE=auto

# Uncomment to allow the kernel use the same resolution used by grub
GRUB_GFXPAYLOAD_LINUX=keep

# Uncomment if you want GRUB to pass to the Linux kernel the old parameter
# format "root=/dev/xxx" instead of "root=/dev/disk/by-uuid/xxx"
#GRUB_DISABLE_LINUX_UUID=true

# Uncomment to disable generation of recovery mode menu entries
GRUB_DISABLE_RECOVERY=true

# Uncomment and set to the desired menu colors.  Used by normal and wallpaper
# modes only.  Entries specified as foreground/background.
#GRUB_COLOR_NORMAL="light-blue/black"
#GRUB_COLOR_HIGHLIGHT="light-cyan/blue"

# Uncomment one of them for the gfx desired, a image background or a gfxtheme
#GRUB_BACKGROUND="/path/to/wallpaper"
#GRUB_THEME="/path/to/gfxtheme"

# Uncomment to get a beep at GRUB start
#GRUB_INIT_TUNE="480 440 1"

# Uncomment to make GRUB remember the last selection. This requires
# setting 'GRUB_DEFAULT=saved' above.
GRUB_SAVEDEFAULT=true

# Uncomment to disable submenus in boot menu
#GRUB_DISABLE_SUBMENU=y

# Probing for other operating systems is disabled for security reasons. Read
# documentation on GRUB_DISABLE_OS_PROBER, if still want to enable this
# functionality install os-prober and uncomment to detect and include other
# operating systems.
GRUB_DISABLE_OS_PROBER=false
```
##### 双系统的os-prober
```zsh
# 确认 Windows EFI 引导文件存在
ls /efi/EFI/Microsoft/Boot/bootmgfw.efi
# 执行检测
os-prober
# 可能输出
/dev/nvme0n1p1@/EFI/Microsoft/Boot/bootmgfw.efi:Windows Boot Manager:Windows:efi
```
大部分情况下都有输出，如果找不到需要手动加载

#### 生成启动流程
```zsh
grub-mkconfig -o /boot/grub/grub.cfg
```
### 重新启动计算机
输入 exit 或按 Ctrl+d 退出 chroot 环境。

可选用 umount -R /mnt 手动卸载被挂载的分区：这有助于发现任何“繁忙”的分区，并通过 [fuser(1)](https://man.archlinux.org/man/fuser.1) 查找原因。

最后，通过执行 reboot 重启系统，systemd 将自动卸载仍然挂载的任何分区。这时候不要忘记移除安装介质，然后使用 root 账户登录到新系统。

## 进入archlinux
如果你已经成功从grub引导进入并登录了archlinux

**恭喜你！**

这时候就可以fastfetch一下了：
```bash
pacman -S fastfetch
fastfetch
```
belike:
```bash
                  -`                     parallel@parallel-arch
                 .o+`                    ----------------------
                `ooo/                    OS: Arch Linux x86_64
               `+oooo:                   Host: TX Air FA401KM_FA401KM (1.0)
              `+oooooo:                  Kernel: Linux 7.3.6-zen1-1-zen
              -+oooooo+:                 Uptime: 2 days, 5 hours, 14 mins
            `/:-:++oooo+:                Packages: 1109 (pacman)
           `/++++/+++++++:               Shell: zsh 5.9.2
          `/++++++++++++++:              Display (TL140ADMP01): 2560x1600 @ 1.4x in 14", 165 Hz [Built-in]
         `/+++ooooooooooooo/`            Window Manager: niri 26.04 (Wayland)
        ./ooosssso++osssssso+`           Theme: Breeze [GTK2/3/4]
       .oossssso-````/ossssss+`          Icons: breeze [GTK2/3/4]
      -osssssso.      :ssssssso.         Font: Noto Sans (10pt) [GTK2/3/4]
     :osssssss/        osssso+++.        Cursor: breeze (24px)
    /ossssssss/        +ssssooo/-        Terminal: kitty 0.51.1
  `/ossssso+/:-        -:/+osssso+-      Terminal Font: Adwaita-Mono (13pt)
 `+sso+:-`                 `.-/+oso:     CPU: AMD Ryzen AI 7 H 350 (8+8) @ 5.09 GHz
`++:.                           `-/+/    GPU: AMD Radeon 860M Graphics [Integrated]
.`                                 `/    Memory: 16.26 GiB / 30.46 GiB (53%)
                                         Swap: 4.24 GiB / 34.46 GiB (12%)
                                         Disk (/): 225.11 GiB / 948.87 GiB (24%) - btrfs
                                         Local IP (wlp99s0): 10.60.180.35/16
                                         Battery (GA40347): 82% [AC Connected]
                                         Locale: en_US.UTF-8




```
当前还是在命令行环境，对于现代人类应该还有对美化的追求，所以接下来需要选择桌面环境

可选很多，KDE，GNOME，Hyprland，niri，Xfce等等，其中KDE的使用习惯比较接近windows，可以无痛衔接

还有应用市场化的主题配置和全面的图形化设置界面，较为推荐

# Chapter 4 **桌面环境美化**
美化部分还在施工

尝试过KDE，Gnome等桌面环境后最后选择了niri平铺桌面管理器，niri美化方式有很多，而且高度自定义，配置文件也比较好写，很适合用来搭建个性化环境

当然KDE也有很多插件和主题可供选择

想尝试niri可参考我的配置：
[parallel的niri桌面美化](https://github.com/paralle1-233/arch-dotfiles)
# Chapter 5**踩坑记录（岁月史书）**
## 找回密码
[wiki：重置root密码](https://wiki.archlinuxcn.org/wiki/%E9%87%8D%E7%BD%AE_root_%E5%AF%86%E7%A0%81)
# 后记
//TODO

