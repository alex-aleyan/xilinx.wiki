### Sources:
- [DDR Memory Playlist](https://www.youtube.com/watch?v=w2bFzQTQ9aI&list=PLrAD71IQv85ewLkgXYLbfTtmmjUNylEvD)
- https://www.systemverilog.io/ddr4-basics
- https://www.youtube.com/watch?v=kCmu5k6jfXM&list=PLQgOKy0AlWh9SfysI81pNwQVxzq6ROiN6

### Terminology:
- CPU/Mother board level:
    - **Memory Channel**
    - **DIMMS**
- RAM Stick level:
    - **Memory Ranks**
- DDR4 IC level: 
    - **Bank Group**
    - **Bank Address**
    - **Row Address**
    - **Column Address**
    - **Data Bus/Strobe x2,x4,x8,x16**
- [Xilinx](https://www.xilinx.com/products/technology/memory.html#overview)
    - distributed RAM (0.6 ~ 103Mb)
    - Block RAM (0.8Mb ~ 174Mb)
    - UltraRAM (6.8Mb ~ 717Mb)
    - High Bandwidth Memory (4GB ~ 32GB)
    - [Hard interface for External DDR4 (2133~2666 Transactions per Second or Mb/s)](https://www.xilinx.com/products/technology/memory.html#externalMemory).
    - **CCIX** (**C**ache **C**oherent **I**nterconnect for **Acc**elerators) - allows multiple CPUs share a common memory space via **"hardware semaphorse"**:
        - https://www.youtube.com/watch?v=OUCf7twWzq0
        - https://www.synopsys.com/designware-ip/technical-bulletin/introduction-ccix-2017q3.html)
        - https://docs.xilinx.com/r/en-US/pg118-system-cache/CCIX-Example
