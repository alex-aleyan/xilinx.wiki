### Study Plan - review the documents below in the next order:
1. [5066-PB-AES-Z7EV-7Z020-G-V3c (1)_0.pdf](https://github.com/alex-aleyan/xilinx/blob/master/zedboard/docs/5066-PB-AES-Z7EV-7Z020-G-V3c%20(1)_0.pdf), [GS-AES-Z7EV-7Z020-G-V7-1.pdf](https://github.com/alex-aleyan/xilinx/blob/master/zedboard/docs/GS-AES-Z7EV-7Z020-G-V7-1.pdf) and [GSC-AES-Z7EV-7Z020-G-v1f-press-1.pdf](https://github.com/alex-aleyan/xilinx/blob/master/zedboard/docs/GSC-AES-Z7EV-7Z020-G-v1f-press-1.pdf) - glance thru these docs first
1. [ZedBoard_HW_UG_v2_2.pdf](https://github.com/alex-aleyan/xilinx/blob/master/zedboard/docs/ZedBoard_HW_UG_v2_2.pdf) (same as [zedboard_ug.pdf](https://github.com/alex-aleyan/xilinx/blob/master/zedboard/docs/zedboard_ug.pdf) + [zedboard_sch](https://github.com/alex-aleyan/xilinx/blob/master/zedboard/docs/zedboard_sch) - Start with this doc along with the schematic.
1. [The_Zyng_Book_Tutorials_Aug_15.pdf](https://github.com/alex-aleyan/xilinx/blob/master/zedboard/docs/The_Zyng_Book_Tutorials_Aug_15.pdf), [ug1165-zynq-embedded-design-tutorial.pdf](https://github.com/alex-aleyan/xilinx/blob/master/zedboard/docs/ug1165-zynq-embedded-design-tutorial.pdf) - Start working on this tutorials along with reading (**4**)
1. [The_Zyng_Book_ebook_3.pdf](https://github.com/alex-aleyan/xilinx/blob/master/zedboard/docs/The_Zyng_Book_ebook_3.pdf) ([The_Zynq_Book_Tutorial_Sources_Aug_15.zip](https://github.com/alex-aleyan/xilinx/blob/master/zedboard/docs/The_Zynq_Book_Tutorial_Sources_Aug_15.zip)) - long book so read it in parallel with (**3**).

### Features
- Zynq®-7000 All Programmable SoC **XC7Z020-CLG484-1**
  - ARM dual-core Cortex A9 MPCores Processing System
  - 7 series 85K Programmable Logic (PL) cells
- Memory:
  - 512 MB DDR3
  - 256 Mb Quad-SPI Flash
  - 4 GB SD card
- Communication
  - Onboard USB-JTAG Programming
  - 10/100/1000 Ethernet
  - USB OTG 2.0
  - USB-UART
- PS & PL I/O expansion
- (FMC, Pmod™ Compatible, XADC)
- Multiple displays (1080p HDMI, 8-bit VGA, 128 x 32 OLED)
- I2S Audio CODEC

### HPS vs FPGA Peripherals:
[[https://github.com/alex-aleyan/xilinx/blob/master/zedboard/figures/hps_fpga_block_diagram.PNG]]
- HPS:
  1. 512 MB DDR3
  1. Reset
  1. Clock
- HPS Multiplexed IS (MIO):
  1. QSPI Flash.
  1. SD Card.
  1. Gb Ethernet.
  1. USB **OTG**
  1. USB **UART**
  1. Pmod Compatible
  1. LED
  1. Switches
- FPGA:
  1. Pmod Compatible (4) 
  1. FMC (LPC)
  1. Audio CODEC
  1. HDMI Out
  1. VGA
  1. 128x32 OLED
  1. Clocl
  1. XADC
  1. LEDs
  1. Switches
  1. PROG SW
  1. DONE LED
  1. JTAG