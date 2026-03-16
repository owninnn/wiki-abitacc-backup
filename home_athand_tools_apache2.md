# Docker apache2部署 | 知识星球

**URL:** https://wiki.abitacc.com/home/athand/tools/apache2

**Path:** home/athand/tools/apache2

---

Docker apache2部署

 

docker pull ubuntu/apache2:2.4-22.04_beta
docker create --name=apache2 -e TZ=Asia/Shanghai --restart=unless-stopped -h apache2 -p 7080:80 -v /home/charleye/blogs:/var/www/html ubuntu/apache2:2.4-22.04_beta
docker start apache2

# 进入容器，查看配置
docker exec -it apache2 /bin/bash

# 查看日志
docker logs -f apache2
Copy

 

References
https://hub.docker.com/r/ubuntu/apache2