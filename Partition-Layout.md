 
Sample partition layout on a 16G usb devices:

```

Device     Boot  Start      End  Sectors  Size Id Type
/dev/sda1         2048   264191   262144  128M  c W95 FAT32 (LBA)
/dev/sda2       264192 31116287 30852096 14.7G 83 Linux
```

this is just my choices

there are four method to tell the OS where the rootfs is 

- label the partition ( like ROOTFS )

- UUID

- PARTUUID

- device name ( like /dev/sda2 )

to make the system boot and mount partition correct, you need edit `/etc/fstab` and your u-boot config file ( for example `/boot/uEnv.ini`)
