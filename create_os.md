Port other distros to N1 can be done like this pages describe: https://github.com/umiddelb/aarch64/wiki/Install-CentOS-7-on-your-favourite-ARMv8-ARM64-AArch64-board

We need two parts:

- kernel

- rootfs

Beside this we still need bootloader (u-boot)

- create a img file

- grab rootfs(for example create debian rootfs with debootstrap)

- add kernel

- install u-boot

- adjust fstab and u-boot config ( `/boot/uEnv.ini` ) according to your condition

- setup miscs, like add normal user, install software, setup timezone, install desktop if you need

For example, with pre-built kernel we can easily create a working Alpine linux img within 5 minutes.