### SelectIO - UltraScale
- Note:
    - Although LVDS is generally considered a 2.5V I/O standard, it is supported in both the HR and HP I/O banks
- **High-performance (HP)** I/O banks, **high-range (HR)** I/O banks, and **high-density (HD)** I/O banks.
    - **HP I/O banks** - designed to meet the performance requirements of high-speed memory and other chip-to-chip interfaces with voltages up to 1.8V.
    - **HR I/O banks** - designed to support a wider range of I/O standards with voltages
up to 3.3V.
    - **HD I/O banks** - designed to support low-speed interfaces.
- See UltraScale Architecture and Product Overview (DS890) [Ref 3] documents the available number of each type of bank for all devices.
- **Kintex UltraScale** and **Virtex UltraScale** have:
    - **HP IO** banks (Chapter: 1, 2).
    - **HR IO** banks (Chapter: 1, 2).
    - **NOTE**: Any references to **M**obile **I**ndustry **P**rocessor **I**nterface (**MIPI**) **D-PHY** or **HD I/O** in these chapters (Ch1, Ch2) do **NOT** apply to these devices.
- **Zynq UltraScale+**, **Kintex UltraScale+**, and **Virtex UltraScale+** have:
    - **HP IO** banks (Ch: 1, 2 , 3).
    - **HD IO** banks (Ch: 1, 2 , 3).
- HP and HR IO Banks - supported features:
    <img src="https://github.com/alex-aleyan/xilinx/blob/master/VCU128/figures/io_000.PNG" width="600">
- HP and HR IO Banks - supported features:
- Each I/O bank contains 52 SelectIO interface pins.
- HR I/O mini-banks containing 26 SelectIO pins (with its own power supply and VREF pin)
- 
- 
- 
- 
- 
- 