# Gogs部署 | 知识星球

**URL:** https://wiki.abitacc.com/home/athand/self-hosted/gogs

**Path:** home/athand/self-hosted/gogs

---

MySQL Docker

 

docker pull mysql:latest

docker volume create gogsmysqldata

docker create --name=mysql -e MYSQL_ROOT_PASSWORD=12345678 -e MYSQL_DATABASE=gogs -e MYSQL_USER=gogs -e MYSQL_PASSWORD=gogs -p 3306:3306 -v gogsmysqldata:/var/lib/mysql --restart=unless-stopped -h mysql --network=wikinet mysql:latest
Copy

注意：

MYSQL_ROOT_PASSWORD： [mandatory]
specifies the password that will be set for the MySQL root superuser account
MYSQL_DATABASE
allows you to specify the name of a database to be created on image startup
MYSQL_USER, MYSQL_PASSWORD
create a new user
set that user's password
This user will be granted superuser permissions  for the database specified by the MYSQL_DATABASE variable.
Both variables are required for a user to be created.
mysql docker user guide
https://hub.docker.com/_/mysql

 

PostgreSQL Docker

由于wiki.js也使用postgres数据库，因此在开启docker时，通过版本进入区分，没必要两个不同web服务的数据库合并

docker pull m.daocloud.io/docker.io/library/postgres:latest
docker volume create gogsdata
docker create --name=gogsdb -e POSTGRES_DB=gogs -e POSTGRES_USER=gogs -e POSTGRES_PASSWORD=gogs -p 5400:5432 -v gogsdata:/var/lib/mysql --restart=unless-stopped -h gogsdb --network=wikinet postgres:latest
Copy

注意：

port：5400
gogs占用
port: 5432
wiki.js已占用
wikinet
在安装wiki.js时创建的网络接口
postgres docker user guide
https://hub.docker.com/_/postgres

 

上面MySQL和PostgreSQL两个数据库配置一个即可，没必要配置两个

Gogs

 

docker pull gogs/gogs:latest

mkdir -p /home/charleye/gogs
docker create --name=gogs -p 10022:22 -p 9000:3000 -v /home/charleye/gogs:/data -h gogs gogs/gogs:latest
or
docker volume create gogsdata
docker create --name=gogs -p 10022:22 -p 9000:3000 -v gogsdata:/data -h gogs gogs/gogs:latest

docker start gogs
Copy

打开浏览器，输入ip:9000进行首次配置

 

验证之前，先要到阿里云控制台的安全组里面把port给放开，不然访问不了

 

git clone ssh://git@git.abitacc:10022/charleye/test.git

git clone http://git.abitacc.com/charleye/test.git
Copy

执行上面两个命令验证gogs服务是否正常。

 

Note: 

It is important to map the SSH service from the container to the host （10022 → 22）
set the appropriate SSH Port and URI settings when setting up Gogs for the first time.
To access and clone Git repositories with the above configuration
you would use: git clone ssh://git@hostname:10022/username/myrepo.git for example.
上传公钥到gogs
gogs docker user guide
https://hub.docker.com/r/gogs/gogs
Docker-Ubuntu-Gogs关于使用SSH
https://www.itfanr.cc/2017/07/21/docker-ubuntu-gogs-ssh/