# Self-hosted Services | 知识星球

**URL:** https://wiki.abitacc.com/home/athand/self-hosted

**Path:** home/athand/self-hosted

---

Self-hosted Services
Wiki
Wiki.js Installation
MediaWiki Deployment
Outline Deployment
Xwiki Deployment
Documents
FileBrowser Installation
FileBrowser Quantum Deployment
Docmost Deployment
SFTPGo Deployment
Code Repos
gogs Installation
gitea Installation
gerrit Installation
Opengrok Deployment
code-server Deployment
DevOps
Concourse Deployment
Drone CICD
Woodpecker Deployment
Account Management
Openldap Deployment
Authelia Deployment
OAuth2.0 & ODIC
Proxy
caddy Deployment
clash Installation
Docker Hub Proxy Deployment
VPN Deloyment
Misc
homer Deployment
dockge Deployment
docker-mailserver Deployment
Logs Deployment
monitor Deployment
minIO Deployment
Hardware Configuration

目前共有四台物理设备，其中两台使用二手Intel CPU（i5 6500和i7 7700K）组装而成的NAS，另外两台设备是购买的成品SBC（UP2 board和ROCK960）。前者用于搭建PVE运行环境，后者用于安装PBS环境。

Device Name	Local IP Address	Domain Name
N1 NAS	192.168.0.108	https://n1.abitacc.com
N10 NAS	192.168.0.106	https://n10.abitacc.com
UP2 SBC	192.168.0.107	https://up2.abitacc.com
ROCK960c SBC	192.168.0.109	https://rock960c.abitacc.com

两台PVE环境里面部署了不同的虚拟机和容器，关于虚拟机和容器的配置信息如下：

N1 PVE：

OS Name	Local IP Address	Remote Access Port (ssh)
VM100 (Ubuntu 20.04)	192.168.0.120	6004
N1 PVE (Debian 12)	192.168.0.108	6003

N10 PVE：

OS Name	Local IP Address	Remote Access Port (ssh)
VM100 (Ubuntu 20.04)	192.168.0.110	6001
CT101 (Ubuntu 20.04)	192.168.0.111	NA
CT102 (Ubuntu 22.04)	192.168.0.112	NA
N1 PVE (Debian 12)	192.168.0.106	6002

远程访问端口的用法示例如下：

ssh -p 6001 <username>@<public IP>
scp -P 6001 filename <username>@<public IP>:/path/to/filename