**skip u-boot, we are using vendor u-boot(2015) on emmc**

https://github.com/150balbes/u-boot/tree/vim2.01

use `khadas-vim2_defconfig`

flash it with:

```
dd if=u-boot.bin of=DEVICE_HERE bs=1 count=442 conv=fsync
dd if=u-boot.bin of=DEVICE_HERE bs=512 skip=1 seek=1 conv=fsync
```

Also from 150balbes