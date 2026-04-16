# Lemon Pi

![hardware](render.png)

The Lemon Pi is a custom hardware development board built around RP2350B for general use case,hardware auditing, automotive testing, and computer vision projects. 

It combines a powerful dual-core processor, a dedicated camera interface, and a built-in hardware debugger. Most importantly, it features complete physical isolation between the board and your computer, protecting your laptop from dangerous voltage spikes when connecting to vehicle networks or industrial hardware.


## Description

This repository contains the design files for the Lemon Pi, a custom board based on the Raspberry Pi platform. The project includes PCB schematics and layout designed using EasyEDA.

## Why This Exists

Hardware development usually involves a messy desk full of external debuggers, separate power supplies, and fragile wiring. Furthermore, testing on a car's CAN bus is risky; a voltage spike can travel through a standard USB cable and destroy your computer's motherboard.

The Lemon Pi solves this by putting everything on one board. You plug in a single USB cable to get power, a serial console, and bare-metal debugging, all safely behind a hardware firewall.

## Hardware Specifications

* **Main Processor:** Raspberry Pi RP2350B (Cortex-M33 / RISC-V)
* **Built-in Debugger:** Dedicated Raspberry Pi RP2040 acting as an onboard programmer (Picoprobe)
* **Memory:** 16MB Flash for firmware, plus an 8MB PSRAM buffer for video frames
* **Hardware Protection:** Fully isolated USB Type-C port using ADuM3160 and B0505S chips
* **Automotive:** 1x CAN-FD interface with a 3-pin terminal block and selectable 120-ohm termination
* **Wireless:** Wi-Fi 4 and Bluetooth 5.2 built-in via the RM2 module (SPI interface)
* **Vision:** 24-pin DVP camera port, pre-wired for the OV5640 image sensor with dedicated clean power
* **Expansion:** 40 breadboard-friendly pins, including 8 analog inputs (ADCs)

## System Architecture

The board is physically divided into two sections to maintain safety:

1. **The Clean Side (Host):** This side connects to your computer. It holds the USB Type-C port, the USB hub controller, and the RP2040 debugger. 
2. **The Dirty Side (Vehicle/Sensors):** This side holds the main RP2350B processor, the memory, the camera port, and the CAN bus transceiver. 

These two sides are separated by an isolation gap on the circuit board. Power and data cross this gap magnetically, meaning there is no direct copper connection between your computer and the external sensors.

## Development Workflow

The Lemon Pi is designed to give you a plug-and-play development experience. 

Because the RP2040 is wired directly to the RP2350B's programming and reset pins, you do not need to press any physical buttons to upload code. When you trigger an upload from your computer, the onboard debugger automatically halts the main processor, flashes the new firmware, and restarts it.


## Warning

While this board features robust isolation, working with vehicle systems and high-voltage electronics is inherently dangerous. Always double-check your terminal block connections before plugging the board into an active vehicle network.

## Files

- `ProPrj_lemon PI_2026-04-17.epro`: EasyEDA project file containing the schematic and PCB layout

## Getting Started

1. Connect a USB Type-C cable to the board.
2. Your computer will recognize two devices: a standard USB Serial port (for your console output) and a CMSIS-DAP debugger interface.
3. Configure your development environment (like VS Code or OpenOCD) to use the standard Raspberry Pi debug probe settings.
4. Compile and flash your code directly to the RP2350B.

To work with this project:

1. Download and install [EasyEDA](https://easyeda.com/)
2. Open the `.epro` file in EasyEDA
3. Review or modify the schematic and PCB as needed

## Manufacturing

The PCB can be manufactured using standard PCB fabrication services that support EasyEDA exports.

## Contributing

Feel free to submit issues and pull requests for improvements.

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.