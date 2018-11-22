on ubuntu

```
apt install -y qemu-kvm qemu-utils qemu-efi libvirt-daemon-system virt-manager
```

```
gpasswd -a $(whoami) libvirt
newgrp libvirt
```

```
virt-manager
```