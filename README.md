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

### LED Status Indicator

This shield uses RGB LED transport status indicator from [zmk-feature-simple-rgb-status](https://github.com/cormoran/zmk-feature-simple-rgb-status) to show connection status:

| State                          | LED color      |
| ------------------------------ | -------------- |
| USB HID connected              | Blue           |
| BLE connected                  | Green          |
| BLE advertising / pairing mode | Red (blinking) |
| Disconnected                   | Red (solid)    |

**Important note about wired connection:**
When the central and peripheral are connected by wire (USB cable between breakout boards), the BLE connection between them stops. This means the **peripheral's LED will show red (disconnected)**, even though the peripheral is **still working correctly via the wired connection**. This is expected behavior - the LED shows BLE status, not wired transport status. The peripheral is functioning properly as long as the wire is connected.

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
