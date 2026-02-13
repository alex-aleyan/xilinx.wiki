### References:
- AXI:
    - [Mohammad S. Sadri YouTube channel](https://youtube.com/playlist?list=PLUzCVTnytgRfGjBkaNbDF7KL_Z8nmUcvz)
    - [Mohammad S. Sadri - microelectronic systems design research group](https://youtube.com/playlist?list=PL4D6H9w4Ihdp0YRExoQXfbVMRL1GgEPCm)
### Buses:
- UART
- I2C
- SPI
- PCIe
- System Buses
    - General Classification:
        - CPU Bus (Memory Mapped Bus)
        - Local Bus (Streaming or Memory Mapped Bus)
    - **Native**
    - **AXI** (ARM)
        - Referecnes:
            - [AXI GP vs AXI HP](https://support.xilinx.com/s/question/0D52E00006hpbg3SAA/axi-gp-vs-axi-hp-what-difference-in-performance?language=en_US)
        - Types:
            - Memory Mapped (Burst)
            - Memory Mapped Lite (No Burst)
            - Streaming
        - Topology:
            - **AXI Master**/Root
            - **AXI Slave**/Target/Leaf
            - **AXI Interconnect**/Arbitrator
    - **WishBone** (OpenCore IPs)
    - **IBM Core-Connect** (uncommon nowaday)
- **CCIX** (**C**ache **C**oherent **I**nterconnect for **Acc**elerators) - allows multiple CPUs share a common memory space via **"hardware semaphorse"**:
    - https://www.youtube.com/watch?v=OUCf7twWzq0
    - https://www.synopsys.com/designware-ip/technical-bulletin/introduction-ccix-2017q3.html)
    - https://docs.xilinx.com/r/en-US/pg118-system-cache/CCIX-Example
    - https://www.xilinx.com/support/documents/architecture-manuals/am016-versal-cpm-ccix.pdf

### AXI vs Native:
- https://forum.digilent.com/topic/26015-ram-or-fifo-with-axi-and-native-ports/
- https://adaptivesupport.amd.com/s/question/0D52E00006iI6CFSA0/axi4-vs-native-interface-to-ddr3-ram?language=en_US
- https://www.edaboard.com/threads/difference-between-native-interface-fifos-and-axi4-interface-fifos.306083/