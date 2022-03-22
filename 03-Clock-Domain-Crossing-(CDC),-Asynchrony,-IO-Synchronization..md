Source: Clock Domain Crossing (CDC) Design & Verification Techniques Using SystemVerilog.pdf

- Multi-bit CDC techniques:
- Multi-bit signal consolidation
- Consolidation
- Consolidation and an extra flip-flop
    - Multi-Cycle Path (MCP) formulation (settling the bus and adding enable signal)
        -  MCP formulation using a synchronized enable pulse
        - Closed-loop - MCP formulation with feedback
        - Closed-loop - MCP formulation with acknowledge feedback
- Multi-bit CDC signal passing using asynchronous FIFOS
- Multi-bit CDC signal passing using 1-deep / 2-register FIFO synchronizer

### Notes:
- Use clock manager when dividing the clocks. Do not do it via logic.
- The [ODDR output module](https://support.xilinx.com/s/question/0D52E00006hpcgDSAQ/why-oddr-for-forwarded-clock?language=en_US) has to be utilized when bringing FPGA's internal clocks to an external pin.
