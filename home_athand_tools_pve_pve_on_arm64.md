# ARM64 PVE安装 | 知识星球

**URL:** https://wiki.abitacc.com/home/athand/tools/pve/pve_on_arm64

**Path:** home/athand/tools/pve/pve_on_arm64

---

在ARM64 SBC上安装部署PVE环境

硬件：ROCK960C

 

Minimal Debian rootfs

https://akhileshmoghe.github.io/_post/linux/debian_minimal_rootfs

 

 

安装arm64 debian 12

 

全局代理设置，在/etc/environment文件末尾添加如下内容：

http_proxy='http://10.0.2.2:7890'
https_proxy='http://10.0.2.2:7890'
Copy

 

 

wget https://ftp-master.debian.org/keys/archive-key-12.asc
sudo gpg --no-default-keyring --keyring /usr/share/keyrings/debian-archive-keyring.gpg --import archive-key-12.asc

#设置全局代理，不然下载deb包极慢
sudo debootstrap --arch=arm64 --foreign bookworm debian
Copy

 

 

 

 

 

 

 

 

 

安装PVE
在ARM处理器的计算机上安装Proxmox VE（PVE）
安装Arm版本的Proxmox VE
PBS(proxmox backup server)尝鲜记