Kernel(4.18):

Wi-Fi:

```
CONFIG_BRCMFMAC=m
CONFIG_BRCMFMAC_SDIO=y
```

maybe also need to add btsdio to blacklist

and for this platform ( s905d, a.k.a meson gxl)

```
CONFIG_MMC_MESON_GX=y
CONFIG_MMC_MESON_MX_SDIO=y
```

Bluetooth(not work):

```
CONFIG_BT_HCIUART=m
CONFIG_BT_HCIUART_3WIRE=y
CONFIG_BT_HCIUART_BCM=y
```

also need `BT_HCIUART_SERDEV`, `SERIAL_DEV_BUS`

device tree:

need something like this:

```
        aliases {
                serial0 = &uart_AO;
                serial1 = &uart_A;
                ethernet0 = &ethmac;
        };

...

/* This is connected to the Bluetooth module: */
&uart_A {
        status = "okay";
        pinctrl-0 = <&uart_a_pins>, <&uart_a_cts_rts_pins>;
        pinctrl-names = "default";

        bluetooth {
                compatible = "brcm,bcm43438-bt";
                shutdown-gpios = <&gpio GPIOX_17 GPIO_ACTIVE_HIGH>;
        };
};
```

from dmesg output, there are some progress:

```
[    7.563062] Bluetooth: Core ver 2.22
[    7.563146] Bluetooth: HCI device and connection manager initialized
[    7.563159] Bluetooth: HCI socket layer initialized
[    7.563164] Bluetooth: L2CAP socket layer initialized
[    7.563186] Bluetooth: SCO socket layer initialized
[    7.588697] Bluetooth: HCI UART driver ver 2.3
[    7.588704] Bluetooth: HCI UART protocol H4 registered
[    7.588706] Bluetooth: HCI UART protocol BCSP registered
[    7.588783] Bluetooth: HCI UART protocol LL registered
[    7.588787] Bluetooth: HCI UART protocol Three-wire (H5) registered
[    7.588986] Bluetooth: HCI UART protocol Broadcom registered
[    7.744592] Bluetooth: hci0: BCM: chip id 107
[    7.746419] Bluetooth: hci0: BCM: features 0x2f
[    7.769085] Bluetooth: hci0: BCM4345C0
[    7.769099] Bluetooth: hci0: BCM4345C0 (003.001.025) build 0000
[   13.559097] Bluetooth: hci0: BCM4345C0 (003.001.025) build 0252
```

and we need apply a patch: https://github.com/yangxuan8282/phicomm-n1/blob/master/kernel/alpine/APKBUILDs/linux-amlogic/bt-btbcm.patch

after grab firmware we can pair devices with bluetootctl(provided by bluez)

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