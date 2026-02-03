### Sources:
- [DDR Memory Playlist](https://www.youtube.com/watch?v=w2bFzQTQ9aI&list=PLrAD71IQv85ewLkgXYLbfTtmmjUNylEvD)
- https://www.systemverilog.io/ddr4-basics
- https://www.youtube.com/watch?v=kCmu5k6jfXM&list=PLQgOKy0AlWh9SfysI81pNwQVxzq6ROiN6
- "UG954 ZC706 eval board" contains good notes on DDR memory @ page 18 DDR3 SODIMM Memory (PL) - [YouTube link](https://www.youtube.com/watch?v=yJjYSlNvXpk&list=PLUzCVTnytgRfGjBkaNbDF7KL_Z8nmUcvz&index=23)
- DMA - [Xilinx AXI DMA Product Guide](https://docs.xilinx.com/r/en-US/pg021_axi_dma/AXI-DMA-v7.1-LogiCORE-IP-Product-Guide)
- CLBs:
    - ug574-ultrascale-clb
    - ug573-ultrascale-memory-resources
- BRAM:
    - ug573-ultrascale-memory-resources
        - See Table 9-12 in "Block RAM Port Signals" section.
    - https://www.amd.com/en/products/adaptive-socs-and-fpgas/technologies/memory.html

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
        - 7-Series:
            - SLICEM only 25% of the total slices; 
            - 50 CLBs (Configurable Logic Block) per CR (clock region) where each CLB has 2 Slices - therefore total of 100 slices per CR with 25 SLICE-M and 75 SLICE-L).
            - 25 SLICEM * 4 LUTs per SLICEM * 64x1 (bits of storage per LUT) = 6,400 bit (6k roughly) of distributed ram storage per clock region.
        - Ultrascale:
            - 60 CLBs per CR (also 24 DSP slices and 12 BRAMs per CR; 52 I/Os per bank and 4 Gb xvrs that are pitch matched to the CRs).
            - CLB-M and CLB-L (what's the percentage distribution? Still 25M/75L?)
            - Can be configurable as:
                - ```Single-port       32 x (1 to 16)-bit RAM```
                - ```Single-port       64 x (1 to 8)-bit RAM```
                - ```Single-port      128 x (1 to 4)-bit RAM```
                - ```Single-port      256 x (1 to 2)-bit RAM```
                - ```Single-port      512 x 1-bit RAM```
                - ```Dual-port         32 x (1 to 8)-bit RAM```
                - ```Dual-port         64 x (1 to 4)-bit RAM```
                - ```Dual-port        128 x 2-bit RAM```
                - ```Dual-port        256 x 1-bit RAM```
                - ```Simple dual-port  32 x (1 to 14)-bit RAM```
                - ```Simple dual-port  64 x (1 to 7)-bit RAM```
                - ```Quad-port         32 x (1 to 4)-bit RAM```
                - ```Quad-port         64 x (1 to 2)-bit RAM```
                - ```Quad-port        128 x 1-bit RAM```
                - ```Octal-port        64 x 1-bit RAM```
    - Block RAM (0.8Mb ~ 174Mb; FIXME: add configurations as shown above for dRAM)
        - 36Kb single RAM, or two 18Kb RAMs, or one 18Kb RAM + one 18Kb FIFO.
    - UltraRAM (6.8Mb ~ 717Mb)
    - **H**igh **B**andwidth **M**emory (**HBM**; 4GB ~ 32GB)
    - [Hard interface for External DDR4 (2133~2666 Transactions per Second or Mb/s)](https://www.xilinx.com/products/technology/memory.html#externalMemory).


### Design Flow Recommendations by Xilinx (UG574)
CLB resources are inferred for generic design logic and do not require instantiation. HDL or high-level synthesis (HLS) is sufficient to achieve an efficient implementation. Recommended that these coding practices should be considered when targeting UltraScale architecture CLBs:
- CLB flip-flops have either a set or a reset. Do not use both set and reset on the same element.
- Flip-flops are abundant. Consider pipelining to improve performance.
- Control inputs are shared across multiple resources in a CLB. Minimize the number of unique control inputs required for a design. Control inputs include clock, clock enable, set/reset, and write enable.
- To efficiently implement shift registers in the LUTs, avoid resets on the shift registers.
- For small storage requirements, a 6-input LUT can be used as 64 x 1 memory.
- Standard arithmetic functions are effectively implemented using dedicated carry logic.
The recommended design flow:

Implement the design using preferred methodologies (HDL, HLS, IP, etc.).
- Evaluate utilization reports to determine resources used. Check to ensure that arithmetic logic, distributed RAM, and SRL are used, when helpful.
- Consider flip-flop usage.
- Pipeline for performance
- Use dedicated flip-flops at the outputs of dedicated resources (block RAM, DSP)
- Allow shift registers to use SRLs (avoid set/resets)
- Minimize the use of set/resets. The flip-flops are automatically initialized every time the device is powered up.