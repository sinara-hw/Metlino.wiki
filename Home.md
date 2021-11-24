# Metlino uTCA MCH

![Metlino assembled on top of the N.A.T. MCH](img/Metlino_with_MCH.png)

Documentation is [here](https://sayma-metlino-documentation.readthedocs.io/en/latest/metlino/index.html).

Metlino is an extension for N.A.T. MicroTCA carrier hub (MCH) optimized for use with [Sinara hardware](https://sinara-hw.github.io/). Together with MCH, it serves as the crate master, controlling uTCA peripherals, such as the [Sayma AWG](https://github.com/sinara-hw/meta/wiki/Sayma), [RFSOC-AMC](https://github.com/sinara-hw/RFSOC-AMC/wiki) or [Shuttler](https://github.com/sinara-hw/Shuttler/wiki), in real-time by sending ARTIQ DRTIO commands over the crate backplane (MCH Fabric D). It can also control additional ARTIQ peripherals via the SFP and VHDCI connectors on the front panel.

Metlino can be used either as the ARTIQ master or as an ARTIQ DRTIO slave connected to the master via DRTIO. In master mode, it receives commands from the host PC via ethernet, wherein slave mode, it receives commands from the ARTIQ master via DRTIO link.

Metlino provides 64 LVDS IOs, accessible through 2 VHDCI connectors, as well as 1 FMC LPC. The VHDCIs are compatible with the [VHDCI carrier](https://github.com/sinara-hw/VHDCI_Carrier/wiki) and [Eurocard extension modules](https://github.com/sinara-hw/meta/wiki/EEM) and can be used to drive such EEM like [Sampler](https://github.com/sinara-hw/Sampler/wiki), [Urukul](https://github.com/sinara-hw/Urukul/wiki) or [DIO BNC](https://github.com/sinara-hw/DIO_BNC/wiki).

PDF with schematics for the latest release is available [here](https://github.com/sinara-hw/Metlino/releases/latest/download/Metlino.PDF).

## Specification
* Kintex UltraScale KU040 FPGA (XCKU040-1FFVA1156C) speed grade -1, motivation for this design choice is [here](https://github.com/m-labs/sinara/wiki/artiq_hardware#recommendation)
* 2 GB DDR3L SDRAM (4x 4Gb)
* 2x 32 MB flash memory for FPGA configuration
* JTAG and UART (both to MMC and FPGA) available via onboard microUSB connector (FT4232H Multipurpose UART/MPSSE IC)
* Si5324-based clocking system with hardware support for [DDMTD White Rabbit implementation](https://www.ohwr.org/project/wr-low-jitter/uploads/62c4f265c806154bef2a067600d3e15e/DDMTD_report_final.pdf)
* Ethernet connectivity to BaseBoard using either FPGA MGT or Marvel 88E1512 RGMII phy
* LPC1776-based management platform for communication with BaseBoard, monitoring and configuration
* Connectors:
  - 3 SPF, all routed to FPGA MGT
  - 2 VHDCIs providing low-latency digital outputs, and control of [EEMs](https://github.com/sinara-hw/meta/wiki/EEM)
  - 1 FMC LPC with up to 5 DP
  - front panel SMA clock output
  - front panel SMA reference / clock input
  - rear MCX clock input

## Transceiver usage

* MCH Fabric D: 12 TX/RX pairs (MGT 224-225)
* SFP: 3 TX/RX pairs (MGT228/0-2)
* FMC DP: 4/5 TX/RX pairs (MGT 227, MGT 228/3) *see note below*
* Ethernet: 1 TX/RX pair (MGT 228/3) *see note below*

*FMC DP4 is mutually exclusive with MGT-based Ethernet. If DP4 is to be routed to MGT, RGMII PHY based Ethernet must be used.*

## MCH Stack

The standard MicroTCA backplane has a many-to-one topology with a MicroTCA Carrier Hub (MCH) that sits at the center. The MCH connects to the backplane via four edge-connect sockets (tongues). Metlino occupies MCH tongues 3 & 4. To assemble Metlino on top of the NAT [NAT-MCH-Base12-GbE](http://www.nateurope.com/products/NAT-MCH.html) a simple separating board filling tongue slot 2 is required. All three boards assembled have a single panel (in production) and act as a single device.

## Clocking

To be described