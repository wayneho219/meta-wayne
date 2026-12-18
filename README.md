# meta-wayne

My Yocto layer for the **STM32MP215F-DK** board (ST OpenSTLinux, Yocto *scarthgap*, Linux 6.6). It adds board-level changes on top of ST's BSP layers, without editing them, by appending device tree patches to the ST kernel recipe.

## What it adds

| Patch | Change to `stm32mp215f-dk.dts` | Used by |
|---|---|---|
| `0001-create-led-to-dts.patch` | Adds the two user LEDs to the `gpio-leds` node: **LD3 orange** (`gpioh 12`, label `orange:status`) and **LD4 green** (`gpiof 10`). Both start off. | [ledctl](https://github.com/wayneho219/ledctl) |
| `0002-…-SHT30-sensor-on-I2C1….patch` | Enables **I2C1** with a custom pinmux (SCL on `PG13` AF9, SDA on `PA2` AF10, open-drain) and declares an SHT30 sensor at address `0x44` (`compatible = "mylab,sht30"`). | [mysht30](https://github.com/wayneho219/mysht30) |

Both patches are applied by `recipes-kernel/linux/linux-stm32mp_6.6.bbappend`, which extends ST's `linux-stm32mp` recipe.

```
meta-wayne/
├── conf/layer.conf                              # priority 6, depends on core, scarthgap
└── recipes-kernel/linux/
    ├── linux-stm32mp_6.6.bbappend               # adds the patches to SRC_URI
    └── linux-stm32mp/
        ├── 0001-create-led-to-dts.patch
        └── 0002-feat-add-SHT30-sensor-on-I2C1-to-stm32mp215f-dk-dts.patch
```

## Usage

From an initialized OpenSTLinux build environment (`MACHINE=stm32mp21-disco`):

```sh
bitbake-layers add-layer /path/to/meta-wayne
bitbake virtual/kernel        # or the full image, e.g. st-image-weston
```

After flashing, the LEDs show up under `/sys/class/leds/`. The SHT30 node binds once the `mysht30` driver is loaded.

## Dependencies

- `openembedded-core` (`LAYERDEPENDS = "core"`)
- ST's BSP layer `meta-st-stm32mp`, which provides the `linux-stm32mp` kernel recipe this layer appends to

## License

MIT, see `COPYING.MIT`.
