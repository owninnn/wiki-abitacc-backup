# Docker Hub镜像代理部署 | 知识星球

**URL:** https://wiki.abitacc.com/home/athand/self-hosted/docker_proxy

**Path:** home/athand/self-hosted/docker_proxy

---

Docker Hub镜像代理部署

 

hammal部署
git clone https://github.com/ImSingee/hammal.git
cd hammal/
npm install --verbose --registry=https://registry.npmmirror.com
cp wrangler.toml.sample wrangler.toml
vim wrangler.toml
Copy

账号ID从Cloudflare页面的右侧可以获取

修改wrangler.toml文件，添加账号ID

接着要登录授权，不然后面的命令都失败

验证account ID是否有效

 

创建缓存 kv

将输出的id要添加到wrangler.toml中，注意：只需要填写kv id，不要修改HAMMAL_CACHE变量名称

 

以上显示部署成功

然后回到Cloudflare Workers界面去添加自定义域名

这里面添加我们后面在阿里云里面注册的域名：xxxx.top

阿里云域名配置

首先在阿里云里面购买并注册一个域名：xxxx.top等待审核通过

然后在Cloudflare DNS里面查看DNS地址，在阿里云的域名配置界面需要提前知道

 

等上面信息获取到后，阿里云里面修改这个域名解析用的DNS

修改完成后，估计要等半小时左右，这个新DNS地址才会生效

 

 

Docker代理配置
# 创建或修改 /etc/docker/daemon.json：
sudo mkdir -p /etc/docker
sudo tee /etc/docker/daemon.json <<-'EOF'
{
    "registry-mirrors": [
        "https://xxxx.top"

    ]
}
EOF
sudo systemctl daemon-reload
sudo systemctl restart docker

# 验证加速docker hub下载
docker pull concourse/concourse:latest
Copy

 

Nodejs更新
curl -fsSL https://deb.nodesource.com/setup_18.x -o nodesource_setup.sh
sudo -E bash nodesource_setup.sh
sudo apt-get install -y nodejs
node -v

# 加速下载
npm install --verbose --registry=https://registry.npmmirror.com
Copy

 

参考：https://github.com/nodesource/distributions

References
Docker Hub 镜像加速器
https://gist.github.com/y0ngb1n/7e8f16af3242c7815e7ca2f0833d3ea6
目前还剩一个https://docker.m.daocloud.io没被屏蔽
但docker hub有些images不在它的白名单中，因此也不能够pull docker images
利用 Cloudflare Workers 自建 Docker Hub 镜像
https://github.com/ImSingee/hammal
https://singee.atlassian.net/wiki/spaces/MAIN/pages/5079084/Cloudflare+Workers+Docker