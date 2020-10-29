##### Table of Contents
* [Study Plan](https://github.com/alex-aleyan/xilinx/wiki/ZedBoard:-Overview#study-plan---review-the-documents-below-in-the-next-order)
* [Links](https://github.com/alex-aleyan/xilinx/wiki/ZedBoard:-Overview#links)
* [Features](https://github.com/alex-aleyan/xilinx/wiki/ZedBoard:-Overview#features)
* [HPS vs FPGA](https://github.com/alex-aleyan/xilinx/wiki/ZedBoard:-Overview#hps-vs-fpga-peripherals)
* [Constraints](https://github.com/alex-aleyan/xilinx/wiki/ZedBoard:-Overview#constraints)
* [Pmod Modules](https://github.com/alex-aleyan/xilinx/wiki/ZedBoard:-Overview#pmod-modules)

### Study Plan - review the documents below in the next order:
1. glance thru these docs first:
    - [5066-PB-AES-Z7EV-7Z020-G-V3c (1)_0.pdf](https://github.com/alex-aleyan/xilinx/blob/master/zedboard/docs/5066-PB-AES-Z7EV-7Z020-G-V3c%20(1)_0.pdf)
    - [GS-AES-Z7EV-7Z020-G-V7-1.pdf](https://github.com/alex-aleyan/xilinx/blob/master/zedboard/docs/GS-AES-Z7EV-7Z020-G-V7-1.pdf)
    - [GSC-AES-Z7EV-7Z020-G-v1f-press-1.pdf](https://github.com/alex-aleyan/xilinx/blob/master/zedboard/docs/GSC-AES-Z7EV-7Z020-G-v1f-press-1.pdf) 
1. Start with this doc along with the schematic.
    - [ZedBoard_HW_UG_v2_2.pdf](https://github.com/alex-aleyan/xilinx/blob/master/zedboard/docs/ZedBoard_HW_UG_v2_2.pdf) (same as [zedboard_ug.pdf](https://github.com/alex-aleyan/xilinx/blob/master/zedboard/docs/zedboard_ug.pdf) + [zedboard_sch](https://github.com/alex-aleyan/xilinx/blob/master/zedboard/docs/zedboard_sch) ).
1. Start working on this tutorials along with reading (**4**): 
    - [The_Zyng_Book_Tutorials_Aug_15.pdf](https://github.com/alex-aleyan/xilinx/blob/master/zedboard/docs/The_Zyng_Book_Tutorials_Aug_15.pdf).
    - [ug1165-zynq-embedded-design-tutorial.pdf](https://github.com/alex-aleyan/xilinx/blob/master/zedboard/docs/ug1165-zynq-embedded-design-tutorial.pdf).
1. This book is long, so read it in parallel with (**3**):
    - [The_Zyng_Book_ebook_3.pdf](https://github.com/alex-aleyan/xilinx/blob/master/zedboard/docs/The_Zyng_Book_ebook_3.pdf) ([The_Zynq_Book_Tutorial_Sources_Aug_15.zip](https://github.com/alex-aleyan/xilinx/blob/master/zedboard/docs/The_Zynq_Book_Tutorial_Sources_Aug_15.zip)). 
1. Another good tutorial - https://www.beyond-circuits.com/wordpress/tutorial/
### Links:
- https://store.digilentinc.com/zedboard-zynq-7000-arm-fpga-soc-development-board/
- https://reference.digilentinc.com/reference/programmable-logic/zedboard/start?redirect=1
- http://www.zedboard.org/
- http://zedboard.org/support/documentation/1521
- http://www.zedboard.org/support/design/1521/11
- https://github.com/Digilent/digilent-xdc/
- http://www.zedboard.org/content/training-and-videos
- https://www.element14.com/community/community/designcenter/zedboardcommunity/zedboard-training?CMP=ZEDBOARD-COMMUNITY-MINIZED-TRAINING
- https://reference.digilentinc.com/learn/programmable-logic/tutorials/zedboard-getting-started-with-zynq/start
- https://reference.digilentinc.com/learn/programmable-logic/tutorials/start
### Features
- Zynq®-7000 All Programmable SoC [**Artix-7: XC7Z020-CLG484-1**](https://www.xilinx.com/support/documentation/selection-guides/zynq-7000-product-selection-guide.pdf)
  - ARM dual-core Cortex A9 MPCores Processing System (**PS**; HPS Hard Processor System)
  - 7 series **85K PL**s (Programmable Logic Cells ; FPGA).
- Configuration/Debug:
  - Pnbpard USB-JTAG interface.
  - Xilinx Platform Cable JTAG connector.
- Memory:
  - 512 MB DDR3
  - 256 Mb Quad-SPI Flash
  - 4 GB SD card
- Communication:
  - Onboard USB-JTAG Programming
  - 10/100/1000 Ethernet
  - USB OTG ([On The Go](https://en.wikipedia.org/wiki/USB_On-The-Go)) 2.0
  - USB-UART
- IO & Expansion Connectors:
  - FMC-LPC connector (68 single-ended, or 34 differential IOs)
  - Pmod™ 2x6 Compatible (Qt: 5), 
  - XADC
  - 8 user LEDs
  - 7 push buttons
  - 8 DIP Switches
  - PS & PL I/O expansion
- I2S Audio CODEC
- Multiple displays
  - HDMI 1080p60 with 16-bit, YCbCr, 4:2:2 mode color 
  - 8-bit VGA
  - 128 x 32 OLED)
- Clock
  - 33.33333 MHz Clock source for PS
  - 100 MHz oscillator for PL

### HPS vs FPGA Peripherals:
[[https://github.com/alex-aleyan/xilinx/blob/master/zedboard/figures/hps_fpga_block_diagram.PNG]]
[[https://github.com/alex-aleyan/xilinx/blob/master/zedboard/figures/hps_fpga_block_diagram_detailed.PNG]]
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

| Ref Designator | Description | Default Setting | Function |
| -------------- | ----------- | --------------- | -------- |
| JP1 | Microphone Input Bias | Open – No Electret Microphone | Short to enable Bias Voltage for Electret Microphone. Right Channel only |
| JP2 | Vbus 5V Enable | Open – 5V Disconnected | Short to enable 5V output to USB OTG Connector, J13, for either Host or OTG modes. |
| JP3 | USB Vbus Capacitor Setting | Open – Device Mode | Short for Host mode (>120uF). Open for Device or OTG modes (4.7uF). |
| JP4 | CFGBVS Select | Not Populated | Pre-configuration I/O standard type for the dedicated configuration bank 0. Vcco_0 is 3.3V, Connected to 3.3V through a 10K resistor. This jumper connects to GND and should NOT be used. |
| JP5 | PUDC Select | Not Populated | Active Low input enables internal pull-ups during configuration on all SelectIO pins. Connected to Vadj through 10K resistor. |
| JP6 | PS_MIO0 Pull-Down | Short | Install for SD Card boot on CES silicon. |
| JP7 | Boot_Mode[3]/MIO[2] | GND – Cascaded JTAG, 3.3 - Independent JTAG | JTAG Mode. GND cascades PS and PL JTAG chains. VCC makes JTAG chains independent. |
| JP10,JP9,JP8, | Boot_Mode[0]/MIO[5],Boot_Mode[2]/MIO[4],Boot_Mode[1]/MIO[3] | 000 - JTAG,<br> 100 – SD Card,<br> 110-SDcard | Boot Device Select See Zynq [Configuration Modes](add link here) |
| JP11 | Boot_Mode[4]/MIO[6] | GND – PLL Used | PLL Select. GND uses PS PLLs. VCC bypasses internal PS PLLs |
| JP12 | XADC Ferrite Bead Disable | Open | Short bypasses XADC-GND ferrite bead connection to board GND. |
| JP13 | JTAG PS-RST | Open | Short connects JTAG PROG-RST to PS Reset. |
| J18 | Vadj Select | 1.8V | Selects Vadj |

| Xilinx TRM | MIO[6]<br>Boot_Mode[4] | MIO[5]<br>Boot_Mode[0] | MIO[4]<br>Boot_Mode[2] | MIO[3]<br>Boot_Mode[1] | MIO[2]<br>Boot_Mode[3] |
| ---------- | ---------------------- | ---------------------- | ---------------------- | ---------------------- | ---------------------- |
Cascaded JTAG | | | | | 0 |
Independent JTAG | | | | | 1 |
JTAG | | 0 | 0 | 0 | |
Quad-SPI | | 1 | 0 | 0 | |
SD Card | | 1 | 1 | 0 | |
PLL Used | 0 | | | | |
PLL Bypassed | 1 | | | | |
MIO Bank 500 | | | | | 3.3V |
MIO Bank 501 | | | | | 1.8V |


| Bank | Voltage (default) |
| ---- | ----------------- |
| **PS-Side** |  |
| MIO Bank 0/500 | 3.3V |
| MIO Bank 1/501 | 1.8V |
| DDR | 1.5V |
| **PL-Side** |  |
| Bank 0 | 3.3V |
| Bank 13 | 3.3V |
| Bank 33 | 3.3V |
| Bank 34 | Vadj (2.5V) |
| Bank 35 | Vadj (2.5V) |


### Constraints:
- [zynq-pins-deep-dive](http://zedboard.org/content/zynq-pins-deep-dive)
- [ZedBoard_HW_UG_v2_2.pd](https://github.com/alex-aleyan/xilinx/blob/master/zedboard/docs/ZedBoard_HW_UG_v2_2.pdf)
#### Pin Cosntraints:
[zedboard_master_XDC_RevC_D_v3.xdc](https://github.com/alex-aleyan/xilinx/blob/master/zedboard/docs/zedboard_master_XDC_RevC_D_v3.xdc)
#### Clock Cosntraints:

### Pmod Modules
- CAN:
  - https://forum.digilentinc.com/topic/4899-using-canbus-on-the-zynq-7000-board/
  - http://zedboard.org/content/gpiocan-pins-zedboard
  - https://www.xilinx.com/support/answers/55133.html
  - [CAN Pmod Modules](https://reference.digilentinc.com/reference/pmod/pmodcan/start?_ga=2.192326253.636022365.1603979226-1778928329.1600451749)










