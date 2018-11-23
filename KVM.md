on ubuntu

```
sudo apt install -y qemu-kvm qemu-utils qemu-efi libvirt-daemon-system virt-manager
```

```
sudo gpasswd -a $(whoami) libvirt
newgrp libvirt
```

```
virt-manager
```

![](https://github.com/yangxuan8282/img_host/raw/master/2018-11-23-111954_1920x1080_scrot.png)