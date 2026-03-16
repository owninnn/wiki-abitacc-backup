# repo命令小记 | 知识星球

**URL:** https://wiki.abitacc.com/home/athand/tools/repo

**Path:** home/athand/tools/repo

---

repo

 

Laguna repo

使用局域网直接从gitea上抓取代码

repo init -u http://git.abitacc.com/abitacc/manifest.git -m localhost.xml -b main --no-clone-bundle --no-tags --no-repo-verify --config-name
repo sync --no-tags --no-clone-bundle
Copy

从公网直接从gitea上抓取代码

repo init -u http://git.abitacc.com/abitacc/manifest.git -m default.xml -b main --no-clone-bundle --no-tags --no-repo-verify --config-name
repo sync --no-tags --no-clone-bundle
Copy

 

避免fetch git-repo

repo init 命令在执行时，首先会下载或更新 repo 工具本身，其默认来源是 Google 的服务器 (gerrit.googlesource.com)。每次都从外部网络获取，会增加代理的流量消耗。参考如下方法，可以优化减少不必要的网络代理依赖：

在执行 repo init 时，使用 --repo-url 参数
比如：repo init -u http://git.abitacc.com/abitacc/manifest.git -m default.xml --repo-url=http://git.abitacc.com/abitacc/git-repo
设置环境变量使其永久生效
export REPO_URL='http://git.abitacc.com/abitacc/git-repo'
执行 source ~/.bashrc使其生效