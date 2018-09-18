there are many way to get rootfs:

- debian/ubuntu

pull docker image or use `debootstrap`

```
debootstrap --no-check-gpg --arch="arm64" "$DEBIAN_BRANCH" mnt "$DEBIAN_MIRROR"
```

- centos

http://vault.centos.org/altarch/7.4.1708/isos/aarch64/CentOS-7-aarch64-rootfs-7.4.1708.tar.xz

- archlinux arm

use https://mirrors.tuna.tsinghua.edu.cn/archlinuxarm/os/ArchLinuxARM-aarch64-latest.tar.gz

or `arch-install-scripts`

```
pacstrap mnt base
```

- alpine

use `apk-tools-static` or `apk-tool`

```
apk.static -X ${ALPINE_MIRROR}/edge/main -U --allow-untrusted --root mnt --initdb add alpine-base
```

for alpine rootfs maybe still need manually setup rc-service

- opensuse

http://download.opensuse.org/ports/aarch64/distribution/leap/15.0/appliances/

http://download.opensuse.org/ports/aarch64/tumbleweed/images/

- LFS

build yourself