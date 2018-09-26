Kernel:

Wi-Fi:

```
CONFIG_BRCMFMAC=m
CONFIG_BRCMFMAC_SDIO=y
```

and for this platform ( s905d, a.k.a meson gxl)

```
CONFIG_MMC_MESON_GX=y
CONFIG_MMC_MESON_MX_SDIO=y
```

Bluetooth:

```
CONFIG_BT_HCIUART=m
CONFIG_BT_HCIUART_3WIRE=y
CONFIG_BT_HCIUART_BCM=y
```

Drivers/Firmware:

It use same Wi-Fi/Bluetooth firmware as Raspberry Pi 3B+,

Wi-Fi:

(second one maybe not need)

https://github.com/RPi-Distro/firmware-nonfree/raw/master/brcm/brcmfmac43455-sdio.bin

https://github.com/RPi-Distro/firmware-nonfree/raw/master/brcm/brcmfmac43455-sdio.clm_blob

https://github.com/RPi-Distro/firmware-nonfree/raw/master/brcm/brcmfmac43455-sdio.txt

Bluetooth:

https://github.com/RPi-Distro/bluez-firmware/raw/master/broadcom/BCM4345C0.hcd 

both wifi/bt firmware should place at `/lib/firmware/brcm`