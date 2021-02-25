### Task:
- Project files: ```\\JOHN-WIN7-XPS\FPGA_Designs\vcu128```
- See \\PETYA-XPS-W7\FPGA_Designs\omx3200\omx3200_srcs\*idx files:
    - omx3200_ipfix_13p_top.txt
    - omx3200_ipfix_13p_proj.srcs.txt

### Content:
- [links](https://github.com/alex-aleyan/xilinx/wiki/Virtex-UltraScale--HBM-VCU128-ES1-FPGA-Evaluation-Kit#links)
- [docs](https://github.com/alex-aleyan/xilinx/wiki/Virtex-UltraScale--HBM-VCU128-ES1-FPGA-Evaluation-Kit#docs)
- [overview](https://github.com/alex-aleyan/xilinx/wiki/Virtex-UltraScale--HBM-VCU128-ES1-FPGA-Evaluation-Kit#overview)
- [clocks](https://github.com/alex-aleyan/xilinx/wiki/Virtex-UltraScale--HBM-VCU128-ES1-FPGA-Evaluation-Kit#clocks---setting-up-pins)
- [GTY trasceivers](https://github.com/alex-aleyan/xilinx/wiki/Virtex-UltraScale--HBM-VCU128-ES1-FPGA-Evaluation-Kit#gty-trasceivers)
- [QSFPs](https://github.com/alex-aleyan/xilinx/wiki/Virtex-UltraScale--HBM-VCU128-ES1-FPGA-Evaluation-Kit#zqsfp-28-gbs-module-connectors)
- [DDR4 Memory](https://github.com/alex-aleyan/xilinx/wiki/Virtex-UltraScale--HBM-VCU128-ES1-FPGA-Evaluation-Kit#ddr4-memory)
### Links:
- https://www.avnet.com/shop/us/products/xilinx/ek-u1-vcu128-g-3074457345641321670
- https://www.xilinx.com/products/boards-and-kits/vcu128-es1.html#overview
- https://www.mouser.com/new/xilinx/xilinx-virtex-ultrascale-vcu128-eval-kit
### [Docs](https://github.com/alex-aleyan/xilinx/tree/master/VCU128/docs)
- Start with [VCU128 Evaluation Board - User Guide](https://github.com/alex-aleyan/xilinx/blob/master/VCU128/docs/ug1302-vcu128-eval-bd.pdf)
- [Running the VCU128 Board Interface Test (BIT)]()
- UG571 UltraScale Architecture SelectIO Resources
- UG575 UltraScale and UltraScale+ FPGAs Packaging and Pinouts
### Overview:
- FPGA: **Virtex UltraScale+ xcvu37p-fsvh2892-2L-e** FPGA 
    - 96 GTY transceivers (24 Quads): 
        - FMCP HSPC connector (24 GTY transceivers).
        - 4x28Gb/s QSFP+ connectors (Qt: 8 GTY transceivers) 
        - PCIe 16-lane edge connector (Qt: 16 GTY transceivers)
        - unused (Qt: 48 GTY transceivers)
    - PCIe:
        - Gen1 (x1, x2, x4, x8, x16)
        - Gen2 (x1, x2, x4, x8, x16)
        - Gen3 (x1, x2, x4, x8, x16)
        - Dual Gen4 (x1, x2, x4, x8)
    - HBM (VU37P high bandwidth memory)
        - SSI stacked silicon interconnect technology which adds HBM die next to the FPGA die on the package substrate
- Zynq®-7000 SoC XC7Z010 based system controller
- memory:
    - DDR4: 4.5 GB DDR4 72-bit component memory interface (4.5 x [512 Mb x 16])
    - RLD-3: 288 MB 72-bit RLD3 component memory interface (2 x [1.125 Gb x 36])
    - QDR-IV: 144 Mb 36-bit dual-port QDR-IV component memory interface (1 x [4M x 36])
    - SPI Flash: 2 Gb Quad SPI flash configuration memory
- QSFP28 connectors: Sixteen (16) GTY transceivers are allocated for a 1x4 QSFP cage
- PCIe 16 lane interface.
- Ethernet PHY: Ethernet PHY SGMII interface with RJ-45 connector
- GPIO (general purpose IO)
- UART Interface: Dual USB-to-UART bridge with micro-B USB connector (shared FTDI FT4232HL)
- Clocks: 
    - SMA IF clock. 
    - QSFP clock.
    - Memory IF clock.
    - PCIe IF clock.
    - System Controller clock.
- 96 GTY transceivers (24 Quads): FMCP HSPC connector, 4x28Gb/s QSFP+ connectors, PCIe 16-lane edge connector
- I2C bus
- status LEDs
- USER IO
    - 1 push-button switch
    - 8 LEDs
- VITA 57.4 FMC+ HSPC connector (DP[0:23], LA[0:33])
- Power management with I2C voltage monitoring through Intersil power controllers and GUI.
- Configuration options:
    - **Quad SPI flash memory**.
    - **USB JTAG I/F** (FTDI FT4232HL).
    - Platform cable **USB II interface 2x7 2 mm keyed connector**.
### Clocks - setting up pins:
- Tips:
    - https://forums.xilinx.com/t5/Xilinx-Evaluation-Boards/VCU128-programmable-user-clock/td-p/960932
    - https://www.xilinx.com/support/documentation/sw_manuals/xilinx10/isehelp/pfp_p_drc.htm
    - Single-ended I/O standards:  LVCMOS, LVTTL, HSTL, SSTL, HSUL, POD.
    - Differential I/O standards: LVDS, Mini_LVDS, RSDS, PPDS, BLVDS, TMDS, SLVS, LVPECL, SUB_LVDS, and differential HSTL, POD, HSUL, and SSTL.
- Clock Sources:
    - Memory Interface Clocks
        - RLD3 clock:
            | Clock Name | Clock Ref. Dest | Schematic Net Name | FPGA (U1) Pin | Stnd | Clk Src Dev/U3.Pin# | Description |
            | ---------- | --------------- | ------------------ | ------------- | ---- | ------------------- | ----------- |
            | RLD3clock100MHz | U45 | RLD3_CLK_100MHZ_P  | F35 | LVDS |SI5328B/U87.34 | SiTime SiT9120AI 3.3V fixed frequency 100.000 MHz (RLD3_CLK_100MHZ_P/N) |
            | RLD3clock100MHz | U45 | RLD3_CLK_100MHZ_N  | F36 | LVDS |SI5328B/U87.34 | SiTime SiT9120AI 3.3V fixed frequency 100.000 MHz (RLD3_CLK_100MHZ_P/N) |
        - F35 and F36 pin available IOSTANDARDs:
        - F35 and F36 pin available IOSTANDARDs:
            - ANALOG_SE ([used with sys monitor](https://www.xilinx.com/support/documentation/user_guides/ug580-ultrascale-sysmon.pdf))
            - LVDCI (Low-Voltage, Digitally Controlled Impedance)
                - LVDCI_15
                - LVDCI_18
            - HSLVDCI (High Speed, Low-Voltage, Digitally Controlled Impedance)
                - HSLVDCI_15
                - HSLVDCI_18
            - HSTL (High-Speed Transceiver Logic)
                - HSTL_I
                - HSTL_I_12
                - HSTL_I_18
            - HSTL_I_DCI (High-Speed Transceiver Logic with Digitally Controlled Impedance)
                - HSTL_I_DCI
                - HSTL_I_DCI_12
                - HSTL_I_DCI_18
            - HSUL_12 (high speed unterminated logic)
                - HSUL_I_12 ???
                - HSUL_I_12_DCI
            - LVCMOS - Low voltage CMOS (LVCMOS)
                - LVCMOS12
                - LVCMOS15
                - LVCMOS18
            - POD12 and POD10 (Pseudo Open Drain (POD) standards POD12 and POD10; intended for DDR4, DDR4L, and LLDRAM3 applications)
                - POD10
                - POD10_DCI
                - POD12
                - POD12_DCI
            - SSTL: The stub-series terminated logic (SSTL) for 1.8V (SSTL18), 1.5V (SSTL15), and 1.35V (SSTL135) are I/O standards used for general-purpose memory buses
                - SSTL12
                - SSTL12_DCI
                - SSTL135
                - SSTL135_DCI
                - SSTL15
                - SSTL15_DCI
                - SSTL18_I
                - SSTL18_I_DCI
    - SMA GTY REFCLK clock and USER clock (FGPA U1 bank 67 VCCO = VCC1V8 = 1.8v):
        - SMA GTY REFCLK clock (to FPGA from 32k10k-400L5 connectors):
            | Clock Name                          | Clock Ref. Dest | Schematic Net Name | FPGA (U1) Pin | Clk Src Dev/U3.Pin# | Description                                                        |
            | ----------------------------------- | --------------- | ------------------ | ------------- | ------------------- | ------------------------------------------------------------------ |
            | FPGA U1 bank 67 GPIO user SMA clock | SMA J12 (P)     | SMA_REFCLK_INPUT_P |     AA40      | SMA J24.1           | Bank 131 series capacitor coupled SMA clock (SMA_REFCLK_INPUT_P/N) |
            | FPGA U1 bank 67 GPIO user SMA clock | SMA J13 (N)     | SMA_REFCLK_INPUT_N |     AA41      | SMA J26.1           | Bank 131 series capacitor coupled SMA clock (SMA_REFCLK_INPUT_P/N) |
            
        - USER clock (from FPGA drives 32k10k-400L5 connectors):
            | Clock Name                          | Clock Ref. Dest | Schematic Net Name | FPGA (U1) Pin | Clk Src Dev/U3.Pin# | Description                                                        |
            | ----------------------------------- | --------------- | ------------------ | ------------- | ------------------- | ------------------------------------------------------------------ |
            | QSFP GTY131 REFCLK1 SMA clock       | SMA J24 (P)     | SMA_CLK_OUTPUT_P   |     BK26      | SMA J12.1           | Bank 67 QBC direct connect GPIOSMA (SMA_CLK_OUTPUT_P/N)            |
            | QSFP GTY131 REFCLK1 SMA clock       | SMA J26 (N)     | SMA_CLK_OUTPUT_N   |     BL25      | SMA J13.1           | Bank 67 QBC direct connect GPIOSMA (SMA_CLK_OUTPUT_P/N)            |
    - QSFP Interface Clocks
    - QSFP1/2 recovery clocks:
        | Clock Name                          | Clock Ref. Dest | Schematic Net Name | FPGA (U1) Pin | Clk Src Dev/U3.Pin# | Description                                                        |
        | ----------------------------------- | --------------- | ------------------ | ------------- | ------------------- | ------------------------------------------------------------------ |
        | QSFP1/2 jitter attenuated clock     | SI5328B/U87.29  | SI5328_CLOCK1_P    |     R40       | SMA J12.1           | Silicon Labs Si5328B LVDS precision clock.                         |
        | QSFP1/2 jitter attenuated clock     | SI5328B/U87.28  | SI5328_CLOCK1_P    |     R41       | SMA J13.1           | Multiplier/jitter Attenuated Clock (SI5328_CLOCK1/2_P/N)           |

### GTY trasceivers:
- GTY transceivers in the XCVU37P are grouped into 4 channels (quads).
    - twelve GTY quads on the left side of the XCVU37P  device.
    - twelve GTY Quads on the right side of the XCVU37P  device.
- VCU128 board provides access to 14 of the 24 GTY Quads:
    - 4 GTY Quads are wired to **QSFP[1:4]** Module Connectors (**J42, J39, J35, J32**).
    - 6 GTY Quads are wired to **FMC+ HSPC** connector DP[0:23] (**J18**).
    - 4 GTY Quads are wired to the **PCIe** 16-lane edge connector (**P1**).
    - 10 GTY Quads are **NOT USED** (GTYs **130, 133, 228-235**)
the device.
- Note: reference clock for a Quad can be sourced from the Quad above or the Quad below the GTY Quad of interest.
- Right-side Quads (QSFP1, QSFP2, QSFP3, QSFP4, FMCP_HSPC[0:23])
    - Quad 135
        - MGTREFCLK0 – QSFP1_SI570_CLOCK_P/N
        - MGTREFCLK1 – NC (not connected)
        - 4 GTY transceivers allocated to QSFP1_TX/RX[1:4]_P/N
    - Quad 134
        - MGTREFCLK0 – QSFP2_SI570_CLOCK_P/N
        - MGTREFCLK1 – SI5328_CLOCK1_C_P/N
        - 4 GTY transceivers allocated to QSFP2_TX/RX[1:4]_P/N
    - Quad 132
        - MGTREFCLK0 – QSFP3_SI570_CLOCK_P/N
        - MGTREFCLK1 – SI5328_CLOCK2_C_P/N
        - 4 GTY transceivers allocated to QSFP3_TX/RX[1:4]_P/N
    - Quad 131
        - MGTREFCLK0 – QSFP4_SI570_CLOCK_P/N
        - MGTREFCLK1 – SMA_REFCLK_INPUT_P/N
        - 4 GTY transceivers allocated to QSFP4_TX/RX[1:4]_P/N
    - Quad 129
        - MGTREFCLK0 - FMCP_HSPC_GBTCLK5_M2C_P/N
        - NC (not connected)
        - 4 GTY transceivers allocated to FMCP_HSPC_DP[20:23]
    - Quad 128
        - MGTREFCLK0 - FMCP_HSPC_GBTCLK4_M2C_P/N
        - NC (not connected)
        - 4 GTY transceivers allocated to FMCP_HSPC_DP[16:19]
    - Quad 127
        - MGTREFCLK0 – FMCP_HSPC_GBTCLK3_M2C_P/N
        - NC (not connected)
        - 4 GTY transceivers allocated to FMCP_HSPC_DP[12:15]
    - Quad 126
        - MGTREFCLK0 – FMCP_HSPC_GBTCLK2_M2C_P/N
        - NC (not connected)
        - 4 GTY transceivers allocated to FMCP_HSPC_DP[8:11]
    - Quad 125
        - MGTREFCLK0 – FMCP_HSPC_GBTCLK1_M2C_P/N
        - NC (not connected)
        - 4 GTY transceivers allocated to FMCP_HSPC_DP[4:7]
    - Quad 124
        - MGTREFCLK0 – FMCP_HSPC_GBTCLK0_M2C_P/N
        - NC (not connected)
        - 4 GTY transceivers allocated to FMCP_HSPC_DP[0:3]
- [XCVU37P and XCVU47P Bank Diagrams](https://github.com/alex-aleyan/xilinx/blob/master/docs/ug572-ultrascale-clocking.pdf) \
    <img src="https://github.com/alex-aleyan/xilinx/blob/master/VCU128/figures/trx_002.PNG" width="600">
- Assignments: \
    <img src="https://github.com/alex-aleyan/xilinx/blob/master/VCU128/figures/trx_000.PNG" width="600">
    <img src="https://github.com/alex-aleyan/xilinx/blob/master/VCU128/figures/trx_001.PNG" width="600">
### zQSFP+ (28 Gb/s) Module Connectors:
- 4 QSFP28 small form-factor pluggable (28 Gb/s QSFP+) connectors:
    - QSFP1 J42 (Bank 135).
    - QSFP2 J39 (Bank 134).
    - QSFP3 J35 (Bank 132).
    - QSFP4 J32 (Bank 131).
    <img src="https://github.com/alex-aleyan/xilinx/blob/master/VCU128/figures/qsfp_000.PNG" width="1000">
### DDR4 Memory:
- References:
    - ddr4 explained: https://www.systemverilog.io/ddr4-basics
    - see this example: ```XTP531 - VCU128 MIG Tutorial (v1.1)``` @ https://www.xilinx.com/products/boards-and-kits/vcu128-es1.html#documentation
    - Interface Performance: see UltraScale+ FPGA Data Sheet: DC and AC Switching Characteristics (DS923)
    - see the “DDR3/DDR4 Design Guidelines” section of [UltraScale Architecture-Based FPGAs Memory IP LogiCORE IP Product Guide (PG150)](https://www.xilinx.com/support/documentation/ip_documentation/ultrascale_memory_ip/v1_4/pg150-ultrascale-memory-ip.pdf) for constraints guidelines of the memory component interfaces.
    - see the Micron MT40A512M16LY data sheet for more details on Micron DDR4
    - https://www.xilinx.com/products/intellectual-property/do-di-10gemac.html
- DDR4 brief review and terminology:
    - Signals:
        - ```DQ```: Data Bus and is the same width as Column bus.
        - ```DQs```: Data Strobe.
        - ```RAS```: Row Access Strobe.
        - ```CAS```: Column Access Strobe.
        - Address Bus is comprised of (from MSB down to LSB):
            - ```CS```: for Rank > 1 meaning more than 1 ICs are utilized to build up the memory.
            - ```BG```: Bank Group Address
            - ```BA```: Bank Address
            - ```Row Address``` (The Row specified by the Row Address is known as **Page** or **Bit Line**)
                - The width is standardized and may be comprised of **4, 8, or 16** bits.
            - ```Column Address```: selects the data on the page to be fetched onto DQ.
    - DRAM Sizing and Addressing is standardized by JEDEC spec (see DDR4 JEDEC spec JESD79-4B). This board has 512Mbx16:
        - It's an 8 Gb Addressing Table
        - Bank Address:
            - \# of Bank Groups: **2**
            - BG Address: **1 bit** (BG0)
            - Bank Addresses in a BG: **2 bits** (BA0~BA1)
            - Row Address: **16 bits** (A0-A15)
            - Column Address: **10 bits** (A0-A9)
            - Page Size = (2^Column Address) * width of DQ =  **2^10 * 16 = 16384 bits = 2KB**
            - Notice: **16 (DQ width) * 2^(1+2+16+10) = 8 Gb**
- IC:
    - Micron MT40A512M16LY-075E
    - 8 Gb (512 Mb x 16)
    - 1.2V 96-ball TFBGA
    - DDR4-2666
- 72-bit DDR4 component memory I/F (Board Pins: **U17-U19** top; **U73,U74** bottom)
- Only half of the **U19** 16-bits are used (4.5 x 16-bits = 72-bit wide interface).
- 5 (but actually only 4.5 of 5 ICs are utilized) x Micron MT40A256M16GE-075E
- 4.5 GB DDR4 component memory system is comprised of five 512 Mb x 16 DDR4 SDRAM
- located at U17-U19 (top) and U73-U74 (bottom).
- DDR4 memory interface bank VREF pins are not connected, but coupled with an **XDC's** ```set_property INTERNAL VREF``` constraint to invoke the **INTERNAL VREF** mode.
- 72-bit wide (4.5x16=72) DDR4 memory system is connected to XCVU37P U1 **HP** banks **64**, **65** and **66**.
<img src="https://github.com/alex-aleyan/xilinx/blob/master/VCU128/figures/ddr4_000.png" width="600">