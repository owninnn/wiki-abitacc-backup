# monitor部署 | 知识星球

**URL:** https://wiki.abitacc.com/home/athand/self-hosted/monitor

**Path:** home/athand/self-hosted/monitor

---

Servers Monitor部署
beszel Docker
services:
  beszel:
    container_name: beszel
    image: henrygd/beszel:latest
    restart: unless-stopped
    hostname: beszel
    networks:
      - default
    ports:
      - 10000:8090
    volumes:
      - beszel_vol:/beszel_data
networks:
  default:
    name: shared_default
    external: true
volumes:
  beszel_vol:
    name: beszel_data
Copy

第一次访问，需要注册一个管理账户

需要在每个被监控的主机里面安装beszel-agent， 这样beszel web才能实时看到主机的性能指标

 

配置OIDC 认证

参考链接：

https://beszel.dev/zh/guide/oauth
https://www.authelia.com/integration/openid-connect/clients/beszel/

注意：需要在docker compose.yaml里面设置BESZEL_HUB_USER_CREATION环境变量，允许 OAuth2 / OIDC 自动创建用户。不然使用OIDC无法登录

 

uptime-kuma Docker
services:
  uptime-kuma:
    container_name: uptime-kuma
    image: louislam/uptime-kuma:latest
    restart: unless-stopped
    hostname: uptime-kuma
    ports:
      - 10010:3001
    volumes:
      - uptime-kuma:/app/data
networks:
  default:
    name: shared_default
    external: true
volumes:
  uptime-kuma:
    name: uptime_kuma_data
Copy

这个主要监控各个服务是否能够正常访问，以及TLS证书什么时候过期

 

 

References
https://beszel.dev/zh/guide/what-is-beszel