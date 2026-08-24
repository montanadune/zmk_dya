# Example zmk-config for DYA Controller

This repository contains example zmk-config for [DYA Controller](https://cormoran707.booth.pm/items/8019335) board.

DYA Controller is XIAO nRF52840 Plus breakout board for wireless split keyboard. It's available on [cormoran's booth](https://cormoran707.booth.pm/items/8019335).

You can also refer note's article: [無線分割キーボードのために設計した XAIO nRF52840 Plus ブレークアウトボードの解説](https://note.com/cormoran/n/n6ae60a1d7a8a)

## Shield: dya_controller_split

The shield provides the simplest device definition to supports split wired transport with single data line. (half-duplex uart)
The code is working with below cormoran's forks:

- [cormoran/zephyr#v3.5.0+zmk-fixes+nrf-half-duplex-uart](https://github.com/cormoran/zephyr/tree/v3.5.0%2Bzmk-fixes%2Bnrf-half-duplex-uart)
- [cormoran/zmk#v0.3-branch+nrf-half-duplex-uart](https://github.com/cormoran/zmk/tree/v0.3-branch%2Bnrf-half-duplex-uart)

If external power is supplied to 2nd XIAO and wired cable between breakout board is disconnected, they **automatically** switches to wireless transport. If the cable is connected again, the transport automatically backs to wired.

### Expected Circuit

```
┌────┐
│ PC │
└──┬─┘
   │
   │ USB
   ↓

╔══════════════════════════════════════════╗        ╔═════════════════════════════════════════╗
║      DYA Controller 1 (Central)          ║        ║      DYA Controller 2 (Peripheral)      ║
║  ┌────────────┐    ┌──────────────────┐  ║        ║  ┌──────────────────┐    ┌────────────┐ ║
║  │XIAO's USB-C│    │Breakout USB-C    │──╫────────╫──│Breakout USB-C    │    │XIAO's USB-C│ ║
║  │   (USB)    │    │  (UART/Power)    │  ║  USB   ║  │  (UART/Power)    │    │(unconnected│ ║
║  └────────────┘    └────────┬─────────┘  ║        ║  └────────┬─────────┘    └────────────┘ ║
║                             │            ║        ║           │                             ║
║                             │ 24pin FFC  ║        ║           │ 24pin FFC                   ║
║                             ↓            ║        ║           ↓                             ║
║                   ┌─────────────────┐    ║        ║  ┌─────────────────┐                    ║
║                   │ 24pin FFC       │    ║        ║  │ 24pin FFC       │                    ║
║                   │ expander        │    ║        ║  │ expander        │                    ║
║                   └────────┬────────┘    ║        ║  └────────┬────────┘                    ║
║                            │             ║        ║           │                             ║
║                            ↓             ║        ║           ↓                             ║
║                   ┌─────────────────┐    ║        ║  ┌─────────────────┐                    ║
║                   │ MX Switch       │    ║        ║  │ MX Switch       │                    ║
║                   │ (D2 & D10)      │    ║        ║  │ (D2 & D10)      │                    ║
║                   └─────────────────┘    ║        ║  └─────────────────┘                    ║
╚══════════════════════════════════════════╝        ╚═════════════════════════════════════════╝
```

1. DYA Controller and [24pin-ffc-expander](https://github.com/cormoran/dya2-keyboard/tree/main/hardware/dya-v2/24pin-ffc-expander). The MX socket on ffc-expander works as single switch.
2. Connect 1st DYA Controller and 2nd DYA Controller with USB-TypeC cable. Please use USB port on the breakout board (**not XAIO's one**).
3. Connect 1st DYA Controller and PC.

## Local Development

```bash
mkdir zmk-workspace
cd zmk-workspace
git clone <your zmk-config>
cd <your zmk-config>
west init -l . --mf config/west-workspace.yml # It downloads dependencies under zmk-workspace/
# Or
# west init -l config # It downloads dependencies to zmk-workspace/<your zmk-config>/dependencies
west update --narrow
west zmk-build

# Build with debug
west zmk-build -S zmk-usb-logging

# Build specific firmware with debug mode and flash
west zmk-build -a right -S zmk-usb-logging --flash
west zmk-build -a left -S zmk-usb-logging --flash
```

## Keymap

![Your keymap](./keymap-drawer/dya_controller_split.svg)

## IQS9151 trackpad (right controller)

The right controller is configured for the IQS9151 driver used by
`multi-touch-trackpad-generator`. The sample is configured for an 11 RX x 10 TX panel.
Update `rx-channel` and `tx-channel` in
`dya_controller_split_right.overlay` when using another generated panel size.

| Trackpad | DYA Controller |
| --- | --- |
| RDY | D5 |
| GND | D8 (driven low) |
| SCL | D9 |
| SDA | D10 |

Because D10 is used by I2C, the original single-switch input on the right
controller is moved to D4. The left controller keeps the original D10 input.
