# MochuKeeb PMW3610 Driver — Dactyl

PMW3610 trackball driver used by the MochuKeeb Dactyl firmware.

This branch retains the `pixart,pmw3610` devicetree compatibility identifier
used by the Dactyl firmware. It is kept separate from `main`, which contains
MochuKeeb's extended driver for other keyboards.

## Installation

Add the MochuKeeb repository to the ZMK user config's `config/west.yml`:

```yaml
manifest:
  remotes:
    - name: zmkfirmware
      url-base: https://github.com/zmkfirmware
    - name: mochukeeb
      url-base: https://github.com/mochukeeb
  projects:
    - name: zmk
      remote: zmkfirmware
      revision: v0.3
      import: app/west.yml
    - name: zmk-pmw3610-driver
      remote: mochukeeb
      revision: dactyl
  self:
    path: config
```

The shield overlay must use:

```dts
trackball: trackball@0 {
    status = "okay";
    compatible = "pixart,pmw3610";
    reg = <0>;
    spi-max-frequency = <2000000>;
    irq-gpios = <&gpio0 6 (GPIO_ACTIVE_LOW | GPIO_PULL_UP)>;
    scroll-layers = <1>;
    snipe-layers = <2>;
    // automouse-layer = <3>;
};
```

The SPI and GPIO pins remain keyboard-specific and must be defined by the
shield overlay.

Enable the driver in the shield configuration:

```conf
CONFIG_SPI=y
CONFIG_INPUT=y
CONFIG_ZMK_MOUSE=y
CONFIG_PMW3610=y
```

## Upstream

The underlying driver is based on
[ufan's PMW3610 implementation](https://github.com/ufan/zmk/tree/support-trackpad).
