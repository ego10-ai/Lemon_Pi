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

## schematic 
Page 1 - core processing
---
![](https://image-pro.easyeda.com/pullimages/d86cda20322146ce99527ae6e49d0b45.webp)

page 2 - debugger
---
![](https://image-pro.easyeda.com/pullimages/8a81fdf09aae43fb83e3a816ae3e341d.webp)

page 3 - peripherals 
---
![](https://image-pro.easyeda.com/pullimages/af7ea8b59e6e40a9ae41d5d853c85660.webp)

## PCB design and sign 
![](https://image-pro.easyeda.com/pullimages/1ba306d7ca8f470b9959017ea2e4acfb.webp)

## BOM
| Designator                                                                  | Quantity | Comment          | Footprint                                | Manufacturer Part      | Manufacturer      |
|:----------------------------------------------------------------------------|---------:|:-----------------|:-----------------------------------------|:-----------------------|:------------------|
| Boot, Reset, SW1, SW2                                                       |        4 | B3U-1000P        | KEY-SMD_B3U-1000PM                       | B3U-1000P              | OMRON             |
| C1, C2                                                                      |        2 | 4.7uF            | C0402                                    | CL05A475MP5NRNC        | SAMSUNG           |
| C3, C4, C9, C10, C15, C16                                                   |        6 | 22pF             | C0603                                    | CL10C220JB8NNNC        | SAMSUNG           |
| C5, C6                                                                      |        2 | 10uF             | C0603                                    | CL10A106KP8NNNC        | SAMSUNG           |
| C7, C8, C32, C33                                                            |        4 | 100nF            | C0603                                    | CL10B104KB8NNNC        | SAMSUNG           |
| C11, C12, C13, C14, C17, C18, C34                                           |        7 | 1uF              | C0603                                    | CL10A105KB8NNNC        | SAMSUNG           |
| C37, C38                                                                    |        2 | 4.7uF            | C0603                                    | CL10A475KO8NNNC        | SAMSUNG           |
| C49, C50, C51, C52, C53, C54, C55, C56, C57, C58, C59, C60, C61, C62, C63, C64, C65, C66, C67 |       19 | 100nF            | C0402                                    | CL05B104KO5NNNC        | SAMSUNG           |
| D1                                                                          |        1 | TPD4S012DRYR     | SON-6_L1.5-W1.0-P0.50-BL                 | TPD4S012DRYR           | TI                |
| FPC1                                                                        |        1 | FPC-05F-24PH20   | FPC-SMD_24P-P0.50_FPC-05F-24PH20         | FPC-05F-24PH20         | XUNPU             |
| H1                                                                          |        1 | HDR-F_2.54_1x3P  | HDR-TH_3P-P2.54-V-F                      |                        |                   |
| J_LEFT, J_RIGHT                                                             |        2 | 2.54-1*20        | HDR-TH_20P-P2.54-V-M                     | 2.54-1*20              | ZHOURI            |
| L1                                                                          |        1 | 3.3uH            | IND-SMD_L2.0-W1.6_AOTA-B201610S3R3-101-T | AOTA-B201610S3R3-101-T | ABRACON           |
| LED1, LED2, LED3, LED4, LED5                                                |        5 | YLED0603R        | LED0603-FD                               | YLED0603R              | YONGYUTAI         |
| R1, R2                                                                      |        2 | 5.1kΩ            | R0402                                    | RC0402FR-075K1L        | YAGEO             |
| R3, R8, R9, R10, R11, R12, R13, R14                                         |        8 | 10kΩ             | R0603                                    | RC0603FR-0710KL        | YAGEO             |
| R4                                                                          |        1 | 12kΩ             | R0603                                    | RC0603FR-0712KL        | YAGEO             |
| R5, R6                                                                      |        2 | 27Ω              | R0603                                    | FRC0603F27R0TS         | FOJAN             |
| R7                                                                          |        1 | 120Ω             | R0603                                    | 0603WAF1200T5E         | UNI-ROYAL         |
| R15                                                                         |        1 | 33Ω              | R0603                                    | RC0603FR-0733RL        | YAGEO             |
| R16, R18, R19, R20, R21, R22                                                |        6 | 1kΩ              | R0603                                    | RC0603FR-071KL         | YAGEO             |
| SIM1                                                                        |        1 | 1040310811       | SIM-SMD_8P-1040310811                    | 1040310811             | MOLEX             |
| U1                                                                          |        1 | RP2350B          | QFN-80_L10.0-W10.0-P0.40-TL-EP3.4        | RP2350B                | Raspberry Pi      |
| U2                                                                          |        1 | W25Q128JVSIQ     | SOIC-8_L5.3-W5.3-P1.27-LS8.0-BL          | W25Q128JVSIQ           | Winbond           |
| U3                                                                          |        1 | APS1604M-3SQR-SN | SOIC-8_L4.9-W3.9-P1.27-LS6.0-BL          | APS1604M-3SQR-SN       | Apmemory          |
| U4                                                                          |        1 | RP2040           | QFN-56_L7.0-W7.0-P0.40-TL-EP4.0          | RP2040                 | Raspberry Pi      |
| U5                                                                          |        1 | USB2512B/M2      | UQFN-36_L6.0-W6.0-P0.50-BL-EP3.7         | USB2512B/M2            | MICROCHIP         |
| U6                                                                          |        1 | AP2112K-3.3TRG1  | SOT-25-5_L2.9-W1.6-P0.95-LS2.8-BL        | AP2112K-3.3TRG1        | DIODES            |
| U7                                                                          |        1 | B0505S-1WR3      | PWRM-SMD_BXXXXXT-1WR3                    | B0505XT-1WR3           | YLPTEC            |
| U8                                                                          |        1 | ADUM3160BRWZ     | WSOIC-16_L10.3-W7.5-P1.27-LS10.3-BL      | ADUM3160BRWZ           | ADI               |
| U10                                                                         |        1 | W25Q16JVUXIQ     | USON-8_L3.0-W2.0-P0.50-BL-EP             | W25Q16JVUXIQ           | Winbond           |
| U11                                                                         |        1 | 12MHz            | CRYSTAL-SMD_4P-L3.2-W2.5-BL              | ABM8-272-T3            | ABRACON           |
| U12                                                                         |        1 | TCAN334GDCNT     | SOT-23-8_L2.9-W1.6-P0.65-LS2.8-BR        | TCAN334GDCNT           | TI                |
| U13                                                                         |        1 | RaspberryPi RM2  | RM2                                      |                        |                   |
| U16                                                                         |        1 | AMS1117-1.5      | SOT-223-4_L6.5-W3.5-P2.30-LS7.0-BR       | AMS1117-1.5            | AMS               |
| USB1                                                                        |        1 | TYPE-C-16PIN     | USB-C-SMD_TYPE-C16PIN-SHOUHAN            | TYPE-C-16PIN           | JXTCONN           |
| X1                                                                          |        1 | 12MHz            | CRYSTAL-SMD_4P-L3.2-W2.5-BL              | X322512MSB4SI          | YXC               |
| X2                                                                          |        1 | 24MHz            | CRYSTAL-SMD_4P-L2.0-W1.6-BL-A            | XL7EL89CKI-111YLC-24M  | YXC               |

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
