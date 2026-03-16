# PVE FQA | 知识星球

**URL:** https://wiki.abitacc.com/home/athand/tools/pve/pve_fqa

**Path:** home/athand/tools/pve/pve_fqa

---

PVE FQA
PVE Host下ISO和模板文件备份

有时候会重置PVE，导致以前下载的ISO镜像文件和模板文件都会丢失，这些文件都是通过代理下载的，你也知道，国内访问外网的不容易，因此想着把下载的这些文件也跟虚拟机一样备份到PBS，方便后续重置了也能快速恢复。

 

# 备份模板文件
proxmox-backup-client backup --crypt-mode=none --backup-type host --backup-id lxc lxc.pxar:/var/lib/vz/template/cache --repository rock960@pbs@192.168.0.109:data --ns Root

proxmox-backup-client backup --crypt-mode=none --backup-type host --backup-id iso iso.pxar:/var/lib/vz/template/iso --repository rock960@pbs@192.168.0.109:data --ns Root

# 查看备份
proxmox-backup-client list --repository rock960@pbs@192.168.0.109:data --ns Root

# 查看某个备份里面的内容
proxmox-backup-client catalog dump host/lxc/2025-09-04T09:02:33Z --repository 'rock960@pbs@192.168.0.109:data' --ns Root


# 恢复模板文件
proxmox-backup-client restore host/lxc/2025-09-04T09:16:43Z lxc.pxar /var/lib/vz/template/cache --repository 'rock960@pbs@192.168.0.109:data' --ns Root --crypt-mode=none

proxmox-backup-client restore host/iso/2025-09-04T09:16:43Z iso.pxar /var/lib/vz/template/iso --repository 'rock960@pbs@192.168.0.109:data' --ns Root --crypt-mode=none
Copy

 

 

 

PVE Host无法下载工具

apt update 需要通过代理才能访问 Debian的软件源，

方法一：为 apt 创建永久代理配置 (强烈推荐)

这是最可靠的方法，设置一次后，apt 将始终通过代理工作，无需每次都手动设置。

使用 vim 创建一个配置文件：

vim /etc/apt/apt.conf.d/99proxy
Copy

在文件中添加以下两行：

// filepath: /etc/apt/apt.conf.d/99proxy
Acquire::http::Proxy "http://192.168.0.112:7890";
Acquire::https::Proxy "http://192.168.0.112:7890";
Copy

按 Ctrl+X，然后按 Y，最后按 Enter 保存并退出。

现在直接运行 apt update 即可。

方法二：在当前终端临时设置代理

如果您只想临时使用，请在您当前登录的 root 终端中，重新执行 export 命令：

export HTTP_PROXY="http://192.168.0.112:7890"
export HTTPS_PROXY="http://192.168.0.112:7890"
export http_proxy="http://192.168.0.112:7890"
export https_proxy="http://192.168.0.112:7890"
Copy

设置完毕后，在同一个终端窗口中，立即运行 apt update。

环境变量的细节注意：

HTTP vs HTTPS：Debian 的软件源可能同时使用 http 和 https。如果您只设置了 export http_proxy 而忘记设置 export https_proxy，那么在访问 https 源时就会失败。
大小写：规范是使用小写的 http_proxy，但有些程序也认大写的 HTTP_PROXY。最稳妥的做法是同时设置大小写版本。

 

PVE VM启动失败

建议首先检查VM disk image是否破损

查看分区信息

先确认磁盘里有哪些分区：

parted /dev/pve/vm-100-disk-1 print
Copy

或者：

fdisk -l /dev/pve/vm-100-disk-1
Copy

输入内容如下：

odel: Linux device-mapper (thin) (dm)
Disk /dev/dm-8: 644GB
Sector size (logical/physical): 512B/512B
Partition Table: gpt
Disk Flags:

Number  Start   End    Size   File system  Name                  Flags
 1      1049kB  538MB  537MB  fat32        EFI System Partition  boot, esp
 2      538MB   644GB  644GB  ext4
Copy
使用 kpartx 生成分区映射
kpartx -av /dev/pve/vm-100-disk-1
Copy

执行后会输出类似：

add map pve-vm--100--disk--1p1 (252:12): 0 1048576 linear 252:8 2048
add map pve-vm--100--disk--1p2 (252:13): 0 1257238528 linear 252:8 1050624
Copy
执行文件系统检查

对刚刚映射出来的 Linux 分区设备进行检查和修复。

fsck.ext4 -f /dev/mapper/pve-vm--100--disk--1p2
Copy

根据提示按 y 同意修复。

清理并重启虚拟机

删除分区映射：修复完成后，清理掉临时的设备映射。

kpartx -dv /dev/pve/vm-100-disk-1
Copy

启动虚拟机：返回 PVE 的 Web 管理界面，尝试启动虚拟机。

 

PVE Host使用Win10 Clash代理

确保 Windows 防火墙允许PVE 主机使用7890端口的代理。最简单的方法是为 Clash 应用或 7890 端口添加入站规则。

方法一：使用 PowerShell 命令 (推荐)

以 管理员身份 打开 PowerShell。

在开始菜单搜索 "PowerShell"，右键点击 "Windows PowerShell"，选择 "以管理员身份运行"。

复制并粘贴以下命令，然后按 Enter 键执行：

New-NetFirewallRule -DisplayName "Allow Clash LAN" -Direction Inbound -Protocol TCP -LocalPort 7890 -Action Allow
Copy

这条命令会创建一个名为 "Allow Clash LAN" 的新规则，允许所有来源的入站 TCP 连接访问本地的 7890 端口。

方法二：通过图形界面设置

打开高级防火墙设置

按 Win + R 键，输入 wf.msc，然后按 Enter。

创建新规则

在左侧窗格中，点击 “入站规则”。
在右侧的 “操作” 窗格中，点击 “新建规则...”。

规则向导

规则类型: 选择 “端口”，然后点击 “下一步”。
协议和端口:
选择 “TCP”。
选择 “特定本地端口”，并输入 7890。
点击 “下一步”。
操作: 选择 “允许连接”，然后点击 “下一步”。
配置文件: 保持默认的三个选项（域、专用、公用）都勾选，然后点击 “下一步”。
名称: 输入一个容易识别的名称，例如 Clash Port 7890，然后点击 “完成”。

完成以上任一方法后，Windows 防火墙就会允许 PVE 主机访问您 Win10 上的 Clash 代理端口了。

设置好后，可以在PVE host终端里执行需要代理的命令来验证代理是否Okay，例如 curl google.com 或 apt install ...

 

允许ping Win10

因为 Windows 10 防火墙 默认禁止来自局域网的 ICMP（ping）请求，所以 PVE 主机 ping Win10时，显示无法ping通，但 Win10 可以 ping PVE 主机。
 

解决方法

在 Win10 上允许 ICMP 请求：

打开“控制面板” → “系统和安全” → “Windows 防火墙” → “高级设置”。
左侧选择“入站规则”，右侧点击“新建规则”。
类型选择“自定义”，协议类型选择“ICMPv4”。
允许所有本地端口，目标 IP 选择“任何 IP”。
选择“允许连接”，应用于所有配置文件。
命名为“允许 ICMPv4 入站”，保存即可。

命令行快速开启（管理员权限）：

netsh advfirewall firewall add rule name="Allow ICMPv4-In" protocol=icmpv4:8,any dir=in action=allow
Copy

 

 