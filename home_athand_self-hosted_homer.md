# homer部署 | 知识星球

**URL:** https://wiki.abitacc.com/home/athand/self-hosted/homer

**Path:** home/athand/self-hosted/homer

---

homer Docker

 

docker pull b4bz/homer:latest
Copy

 

compose.yaml:

services:
  homer:
    container_name: homer
    image: b4bz/homer:latest
    restart: unless-stopped
    hostname: homer
    ports:
      - 5002:8080
    volumes:
      - $PWD/config:/www/assets
    networks:
      - default
    environment:
      - INIT_ASSETS=1
networks:
  default:
    external: true
    name: shared_default
Copy

修改$PWD/config/config.yaml文件，完成自己主页的配置。

References
https://hub.docker.com/r/b4bz/homer