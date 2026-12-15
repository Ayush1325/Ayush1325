# :wave: Hey There !! I'm Ayush Singh
- 😄 Pronouns: He/Him

I work on embedded Linux, Zephyr and Rust at [BeagleBoard.org](https://www.beagleboard.org), mostly upstream. Most of that work lives in other people's repositories, so here is where to find it.

## Upstream

- **[Rust](https://github.com/rust-lang/rust/commits?author=Ayush1325)**: author of the `std` port for UEFI targets (filesystem, process, TCP networking, stdio, time, environment). Started as GSoC 2022 with TianoCore, 100+ commits since.
- **[Zephyr](https://github.com/zephyrproject-rtos/zephyr/commits?author=Ayush1325)**: maintainer for BeagleBoard.org platforms, 175+ commits.
  - SoC and board support: TI AM6232/AM6254 and MSPM0; PocketBeagle 2, BeaglePlay M4, BeagleConnect Zepto.
  - Drivers: TI RTI watchdog, RPMsg UART, GPIO-controlled I2C switch, CC13xx I2C target mode.
  - RISC-V S-mode-only support and SMP with an external SBI (OpenSBI).
- **[Linux kernel](https://elixir.bootlin.com/linux/latest/source/drivers/greybus/gb-beagleplay.c)**: `gb-beagleplay`, a serdev driver that acts as Greybus AP for the BeaglePlay CC1352 co-processor. In mainline since 6.7.
- **[ArduinoCore-zephyr](https://github.com/zephyrproject-rtos/ArduinoCore-zephyr)** and **[MicroPython](https://github.com/micropython/micropython)**: SPI, interrupts, `tone`, `pulseIn` and `random` for the Arduino core; `machine.PWM` for MicroPython's Zephyr port; BeagleBoard.org board support in both.

## Projects I maintain

- **[bb-imager-rs](https://github.com/beagleboard/bb-imager-rs)**: the official BeagleBoard.org imaging utility, in Rust with GUI (iced) and CLI frontends. Flashes SD cards, CC1352P7 and MSPM0 bootloaders, and USB DFU devices on Windows, macOS and Linux.
- **[greybus-zephyr](https://github.com/beagleboard/greybus-zephyr)**: Greybus module for Zephyr, which exposes a device's GPIO, I2C, SPI, UART and PWM to a Linux host, including over TCP/IP with DNS-SD discovery.

## Elsewhere

- Google Summer of Code mentor for BeagleBoard.org and The Linux Foundation (Zephyr), 2025–2026.
- Writing at [programmershideaway.dev](https://programmershideaway.dev) and on the [BeagleBoard.org blog](https://www.beagleboard.org/blog).
