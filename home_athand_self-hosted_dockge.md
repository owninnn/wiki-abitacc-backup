# dockge部署 | 知识星球

**URL:** https://wiki.abitacc.com/home/athand/self-hosted/dockge

**Path:** home/athand/self-hosted/dockge

---

dockge Docker

 

docker pull louislam/dockge:latest

docker-compose up -d
Copy

 

编写compose.yaml文件：

services:
  dockge:
    container_name: dockge
    image: louislam/dockge:latest
    restart: unless-stopped
    ports:
      - 5001:5001
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
      - dockge_volume:/app/data

      # If you want to use private registries, you need to share the auth file with Dockge:
      # - /root/.docker/:/root/.docker

      # Stacks Directory
      # ⚠️ READ IT CAREFULLY. If you did it wrong, your data could end up writing into a WRONG PATH.
      # ⚠️ 1. FULL path only. No relative path (MUST)
      # ⚠️ 2. Left Stacks Path === Right Stacks Path (MUST)
      - /opt/stacks:/opt/stacks
    environment:
      # Tell Dockge where is your stacks directory
      - DOCKGE_STACKS_DIR=/opt/stacks

volumes:
  dockge_volume:
    name: dockgedata
Copy

 

 

References
https://hub.docker.com/r/louislam/dockge
Compose 模板文件