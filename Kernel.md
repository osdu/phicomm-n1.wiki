upstream:

to boot vanilla just need a patch like this and `defconfig`: https://lore.kernel.org/patchwork/patch/654154/

this is required by amlogic u-boot(2015), otherwise we should have able to directly boot some distros with latest kernel like archlinuxarm

community:

150balbes's forked repository based on mainline and apply patches from mainline amlogic developer for better support

Pre-built kernel in release is from [150balbes](https://github.com/150balbes), and it has mainline support now. 

The device tree file we use is `meson-gxl-s905d-p230.dtb`

you can find most important kernel config from config file like this:

```
cat config-4.18.0-aml-s9xxx | grep -E "MESON|AML"
```

so that is:

```
CONFIG_ARCH_MESON=y
CONFIG_DWMAC_MESON=y
CONFIG_MESON_GXL_PHY=y
CONFIG_SERIAL_MESON=y
CONFIG_SERIAL_MESON_CONSOLE=y
CONFIG_HW_RANDOM_MESON=m
CONFIG_I2C_MESON=y
CONFIG_SPI_MESON_SPICC=y
CONFIG_SPI_MESON_SPIFC=y
CONFIG_PINCTRL_MESON=y
CONFIG_PINCTRL_MESON_GXBB=y
CONFIG_PINCTRL_MESON_GXL=y
CONFIG_PINCTRL_MESON8_PMX=y
CONFIG_PINCTRL_MESON_AXG=y
CONFIG_PINCTRL_MESON_AXG_PMX=y
CONFIG_IR_MESON=m
CONFIG_VIDEO_AML_MESON_VDEC=y
CONFIG_VIDEO_MESON_AO_CEC=m
CONFIG_DRM_MESON=y
CONFIG_DRM_MESON_DW_HDMI=y
CONFIG_SND_SOC_MESON=y
CONFIG_SND_SOC_MESON_I2S=y
CONFIG_SND_SOC_MESON_SPDIF=y
CONFIG_MMC_MESON_GX=y
CONFIG_MMC_MESON_MX_SDIO=y
CONFIG_COMMON_CLK_AMLOGIC=y
CONFIG_COMMON_CLK_MESON_AO=y
CONFIG_COMMON_CLK_REGMAP_MESON=y
CONFIG_MESON_CANVAS=y
CONFIG_MESON_GX_SOCINFO=y
CONFIG_MESON_GX_PM_DOMAINS=y
CONFIG_MESON_MX_SOCINFO=y
CONFIG_MESON_SARADC=y
CONFIG_PWM_MESON=m
CONFIG_MESON_IRQ_GPIO=y
CONFIG_RESET_MESON=y
CONFIG_PHY_MESON8B_USB2=y
CONFIG_PHY_MESON_GXL_USB2=y
CONFIG_PHY_MESON_GXL_USB3=y
CONFIG_MESON_EFUSE=y
CONFIG_MESON_MX_EFUSE=y
CONFIG_MESON_SM=y
```