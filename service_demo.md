只是演示用途，域名是临时的，稍后用到的 docker-compose.yml 会放到这个仓库

主页面链接 (基本和这个页面一致)： http://git.armhf.tw/yangxuan8282/about

### Host

斐讯 N1 盒子，运行 CentOS 7

### 正在运行的服务

反向代理

- traefik: http://traefik.armhf.tw

git 管理应用

- gogs: http://git.armhf.tw      [![Website git.armhf.tw](https://img.shields.io/website-up-down-green-red/http/git.armhf.tw.svg)](http://git.armhf.tw/)

应该可以注册用户

云盘

- nextcloud: http://disk.armhf.tw       [![Website disk.armhf.tw](https://img.shields.io/website-up-down-green-red/http/disk.armhf.tw.svg)](http://disk.armhf.tw/)

- kodexplorer: http://file.armhf.tw       [![Website file.armhf.tw](https://img.shields.io/website-up-down-green-red/http/file.armhf.tw.svg)](http://file.armhf.tw/)

这个可以用 demo 用户登录，密码也是 demo

桌面

- pixel: http://vnc.armhf.tw       [![Website vnc.armhf.tw](https://img.shields.io/website-up-down-green-red/http/vnc.armhf.tw.svg)](http://vnc.armhf.tw/)

这个密码是 raspberry

### 更多可部署的服务

下面列的很多是我两年前建的镜像，可能版本比较旧了，可以去 dockerhub 找其它镜像

docker 管理

- portainer: https://hub.docker.com/r/portainer/portainer/

反向代理

- nginx-proxy: https://hub.docker.com/r/yangxuan8282/rpi-nginx-proxy/

网盘

- seafile: https://hub.docker.com/r/sunx/seafile

或我之前做的镜像，也是和上面基本一样的 Dockerfile，不过版本比较旧了 https://hub.docker.com/r/yangxuan8282/rpi-alpine-seafile

博客

- wordpress: https://hub.docker.com/r/arm64v8/wordpress/

- typecho: https://hub.docker.com/r/yangxuan8282/typecho/

- ghost: https://hub.docker.com/r/arm64v8/ghost/

- zblog: https://hub.docker.com/r/yangxuan8282/zblog/

文件同步

- btsync: https://hub.docker.com/r/yangxuan8282/rpi-resilio-sync/

git

- gitlab: https://hub.docker.com/r/yangxuan8282/rpi-gitlab/

笔记

- leanote: https://hub.docker.com/r/yangxuan8282/armhf-leanote/

虚拟桌面

- xfce4: https://hub.docker.com/r/yangxuan8282/alpine-xfce4-novnc/

下载

- aria2

- xware(迅雷)，这个去 dockerhub 找个 arm 的就行，记得今年年初试的时候还能用

其它还有很多服务可以部署，比如 minidlna 这种，配合远程下载可以方便放到电视上看，甚至 CI/CD 都可以，这里就不一一列举了 

更多可部署的服务参照这里：

https://github.com/vimagick/dockerfiles

或是参照我之前的这个仓库

https://github.com/yangxuan8282/docker-image

至于 base image 建议使用官方的：

https://hub.docker.com/r/arm32v6

https://hub.docker.com/r/arm32v7

https://hub.docker.com/r/arm64v8
