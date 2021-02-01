### Overview:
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
- Each I/O bank contains 52 SelectIO interface pins.
- UltraScale new features:
    - HR I/O mini-banks containing 26 SelectIO pins (with its own **power supply** and **VREF** pin)
    - pseudo-open-drain logic standards (POD).
    - Series output termination control is available in HP I/O banks (improves signal integrity and eases board design).
    - **Internal VREF** level scan (**HP I/O** banks only). One dedicated **external VREF** pin per bank.
    - **Pre-emphasis** (reduces inter-symbol interference and minimizes the effects of transmission line losses) is available for the **DDR4 standard** in **HP I/O** banks and the **LVDS TX standard** in **HP/HR I/O** banks.
    - **Linear equalization** on **VREF-based receivers** (in **HP I/O** banks) and **differential receivers** (**HP/HR I/O** banks) is available to overcome high-frequency losses through the transmission channel.
    - **Receiver offset cancellation** is available for some I/O standards to compensate for process variations (**HP I/O** banks only).
    - **Digitally controlled impedance (DCI)** is only available in **HP I/O** banks. **DCI** uses only one reference resistor per bank, 240Ω to **GND** on the **VRP** pin. The values of the **driver** or **input termination** are determined by the **OUTPUT_IMPEDANCE** and **On-Die Termination (ODT)** attributes, respectively.
    - **VCCAUX_IO** only supports a nominal voltage level of **1.8V**.
    - A **SLEW** value of **MEDIUM** is supported in **HP I/O** banks
    - The **DCITERMDISABLE port** can control both **DCI** and **non-DCI on-die input termination** features in **HP I/O** banks
    - Where applicable, asserting **IBUFDISABLE** causes the input to the interconnect logic to be a **0**. This is different from the resulting 1 after asserting **IBUFDISABLE** in 7 series devices.
    - The **bit slice** is effectively a **physical layer (PHY) block** that replaces and enhances the functionality of the **Component mode primitives**. This **PHY block** gives tighter control over timing and provides new features enabling higher data rate reception in UltraScale devices.
    - **MIPI D-PHY** transmitter and receiver functions are supported in the **HP I/O**s specific to the **Virtex UltraScale+**, **Kintex UltraScale+**, and **Zynq UltraScale+** devices.
- HD IO Banks and HP IO Banks contain configurable SelectIO interface receivers/drivers with these features:
    - programmable control of **output strength** and **output slew rate**.
    - **digitally controlled impedance (DCI)** (on-chip termination).
    - ability to internally generate a reference voltage (**INTERNAL_VREF**).
- Typical Single-ended IO standards:
    - LVCMOS.
    - LVTTL.
    - HSTL.
    - SSTL.
    - HSUL.
    - POD.
- Typical Differential I/O standards:
    - LVDS
    - Mini_LVDS
    - RSDS 
    - PPDS
    - BLVDS
    - TMDS
    - SLVS
    - LVPECL 
    - SUB_LVDS,
    - differential HSTL, 
    - differential  POD, 
    - differential  HSUL,
    - differential  SSTL.

### SelectIO Interface
- IO Bank Rules:
    - Each IO bank contains **52 SelectIO pins** (with exception of HR IO mini-banks consisting of 26 IOBs):
        - **48** capable of single-ended and differential IO standards.
        - **4** are single-ended only IOBs (including multipurpose VRP pin).
            - Note: when not used as a **VRP** pin, the **multipurpose VRP** pin in each bank can only be used with **single-ended I/O standards**.
        - Note: when not configured:
            - **I/O drivers** are **3-stated**
            - **I/O receivers** are weakly pulled-down.
        - References: 
            - **UltraScale Architecture and Product Overview (DS890)**
            - **UltraScale and UltraScale+ FPGAs Packaging and Pinouts Product Specification (UG575)**
            - **Zynq UltraScale+ Device Packaging and Pinouts Product Specification User Guide (UG1075)**
- **Vcco** (Collector-to-Collector Output Voltage): 
    - primary power supply of the I/O circuitry.
    - All VCCO pins for a given **HP I/O bank** must be connected to the same external voltage supply on the board; thus, all pins sharing the same VCCO level.
    - If the voltage supplied to **VCCO** exceeds the **HR IO** Bank's requirements, the device enters **over-voltage protection mode**.
- **Vref** (Input Reference Voltage):
    - Single-ended IO stadrads with differential input buffer require Vref voltage to be provded to an IO Bank.
    - Can be either:
        - supplied to IO Bank via a dedicated **Vref pin**.
        - **Internally Generated Vref** by either:
            - enabled via **INTERFNAL_VREF** constraint.
            - **Vref Scan** for **HP IO** Banks (VREF pin must be connected to GND with a 500Ω or 1KΩ resistor).
- **Vccaux** (global auxiliary supply rail voltage) - used to:
    - provide power to the interconnect logic.
    - provide power to **input buffer** circuits for some IO standards:
        - **single-ended IO** standards operating at **1.8V**.
        - **2.5V** standards on **HR IO** Banks.
        - **differential input buffer circuit** for most **differential** and **Vref IO** Standards.
- **Vccaux_io** (global auxiliary IO supply rail voltage):
    - provides power to the I/O circuitry (should be powered by 1.8V).
- **Vccint_io** (internal supply for IO Banks).




- Supply Voltages for the SelectIO Pins:
<img src="https://github.com/alex-aleyan/xilinx/blob/master/VCU128/figures/io_001.PNG" width="600">