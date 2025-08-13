### Resources:
- Multicycle Path
    - https://www.youtube.com/watch?v=OE_fZakFoZM&list=PLrAD71IQv85d0kyUMK0I4xHVZKHQiY-Eq&index=17&t=321s
- Xilinx:
    - https://www.youtube.com/watch?v=L7drJ_-M-N8&list=PLrAD71IQv85d0kyUMK0I4xHVZKHQiY-Eq&index=19&t=85s
    - https://www.youtube.com/watch?v=zqGI7Vmrwr8
    - [UG903 - Vivado: Using Constraints](https://docs.amd.com/r/en-US/ug903-vivado-using-constraints)
    - [UG895 - Working with Constraints](https://docs.amd.com/r/en-US/ug895-vivado-system-level-design-entry/Working-with-Constraints)
    - [UG906 - Closure Techniques](https://docs.amd.com/r/en-US/ug906-vivado-design-analysis)
    - [UG938 - Closure Tutorial](https://docs.amd.com/r/en-US/ug938-vivado-design-analysis-closure-tutorial)
    - [UG949 - Design Constraints](https://docs.amd.com/r/en-US/ug949-vivado-design-methodology/Design-Constraints)
    - [UG1292 - Timing Closure Quick Reference Guide](https://docs.amd.com/v/u/en-US/ug1292-ultrafast-timing-closure-quick-reference)
    - [UG612 - Timing Closure User Guide (Older:2012)](https://docs.amd.com/v/u/en-US/ug612)
    - UG912 (for ASYNC_REG and such)
    - UG901 (RTL Attributes for synthesis/timing) See these sections:
        - Running Timing Analysis.
    - UG904 (Vivado Design Suite User Guide:Synthesis). See these sections:
        - Guiding Implementation with Design Constraints.
    - https://support.xilinx.com/s/article/44651?language=en_US
    - [UG903 Vivado Design Suite User Guide: Using Constraints](http://www.xilinx.com/support/documentation/sw_manuals/xilinx2014_4/ug903-vivado-using-constraints.pdf)
    - [ASIC - fixing setup/hold violation](https://www.youtube.com/watch?v=sV-Xl-Om_1s)
### Notes:
- Limit the nesting of the control constructs (if, else, for, when, case) to a depth greater than 5.
- When performing comparisons
    - Keep in mind the LUT input sizes and keep the sizes in mind when implementing comparisons.. 
- Counters:
    - Pay extra attention to counters when counting up and comparing to a particular value - counting down and comparing may yield better results.
    - Instead of incapsulating a counter and its comparison within your state machine, bring them out to a separate process/always block. Count and compare in this outside process and set the flag for the FSM once the counter reaches the desired value.
- FSMs
    - never use large bus width comparisons - do it outside the FSM and have the FSM check the logic output via a flag.
    - never infer multiplexors in the next state or the output logic - implement the MUXs outside the FSM.
    - must contain RESET state (driven by synchronous reset on the same clock domain as the FSM is on).
    - make sure to provide the default values for the FF to avoid latches and resultant undetermined behaviour.
- Floor planning (Device View)
    - Perform preliminary floor planning to allocate the primitive (DSP and such) appropriate close to the PINS these primitives will be getting the data from.
### [UG903 - Vivado: Using Constraints](https://docs.amd.com/r/en-US/ug903-vivado-using-constraints)
#### Recommended Constraints Sequence:
- Timing Assertions Section 
  - Primary clocks
  - Virtual clocks
  - Generated clocks # Clock Groups
  - Bus Skew constraints
  - Input and output delay constraints
- Timing Exceptions Section # False Paths
  - Max Delay / Min Delay # Multicycle Paths
  - Case Analysis # Disable Timing
- Physical Constraints Section
  - located anywhere in the file, preferably before or after the timing
constraints # or stored in a separate constraint file
#### **Timing Constraints Wizard** (``Tools->Timing->Constraints Wizard``):
- Clocks
  - Primary clocks (page 29).
  - Generated clocks (page 30).
  - Forwarded clocks (page 31).
  - External feedback delays (page 33).
- Input and output ports
  - Input delays (page 34).
    - Synchronous (Describes the nature of the clock-data relationship):
        - **System**: Use this setting when the data is launched and captured by different clock edges that are 1 period or ½ period apart
        - **Source**: Ese this setting when the data is launched and captured by the same clock edge.
    - Alignment (Describes the data transition alignment with respect to the active clock edge)
        - **Edge** (For System Synchronous):        Use this setting when the clock and data transition at the same time.
        - **Center** (For Source Synchronous):      Use this setting when the clock transitions in the middle of the data valid window.
        - **Edge Direct** (For Source Synchronous): Use this setting when the clock transitions at the beginning of the data valid window.
        - **Edge MMCM** (For Source Synchronous):   Use this setting when the clock transitions at the end of the data valid window.
    - Data Rate and Edge
        - **Single Rise**: Use this setting for cases where only the rising clock edges launch the data outside the FPGA.
        - **Single Fall**: Use this setting for cases where only the falling clock edges launch the data outside the FPGA.
        - **Dual**: Use this setting for cases where both rising and falling clock edges launch the data outside the FPGA
  - Output delays (page 37).
  - Combinatorial delays (page 40).
- Clock domain crossing
  - Physically exclusive clock groups
  - Logically exclusive clock groups with no interaction
  - Logically exclusive clock groups with interaction
  - Asynchronous clock domain crossings
- Constraints summary:
  - ``check_timing``
  - ``report_drc``
#### Non-Project Mode snippets:
- Reading XDC files (no such thing as Constraint Groups)
  ```
  read_verilog  [glob src/*.v] 
  read_xdc  wave_gen_timing.xdc
  read_xdc  wave_gen_pins.xdc
  synth_design  -top wave_gen -part xc7k325tffg900-2
  opt_design
  place_design 
  route_design
  ```
- Out-of-Context Constraints:
  ```
  read_xdc  -mode out_of_context constraints_ooc.xdc
  ```
- In Non-Project Mode, the constraints are read directly between any steps of the flow (NO NEED FOR USED_IN_SYNTHESIS/USED_IN_IMPLEMENTATION properties):
  ```
  read_verilog  [glob src/*.v]
  read_xdc  wave_gen_timing.xdc
  synth_design  -top wave_gen -part xc7k325tffg900-2
  read_xdc  wave_gen_pins.xdc
  opt_design 
  place_design 
  route_design
  ```
- Manually editting constraints:
    1. Create new constraints using the Vivado Design Suite.
    1. Run one of the following commands:
        ```
        write_xdc  -exclude_physical timing_constraints.xdc
        write_xdc  -type timing timing_constraints.xdc
        ```
    1. Manually edit **timing_constraints.xdc** to move the new constraints higher in the XDC file.
    1. Save the file.
    1. Run the following command:
        ```
        reset_timing
        ```
- Read the edited timing constraints file by typing:
```
read_xdc  timing_constraints.xdc
```
- Clock types:
  - **Master Clock** - the clock that reaches the clock pin.
  - **Primary Clock** (Page 29)
    - Needed for computing the timing slack for setup, hold, recovery, and removal checks that appear in the Recommended Constraints table.
  - **Generated Clock** (Page 30)
    - Created on the output of a sequential cell when the cell drives the clock pins of other sequential cells (directly or through an interconnect). In other words, when the output of a FF drives a clock input of another FF, we have created a **generated clock**, or we can say when bring a signal from data path to a clock rail - the **generated clock** situation is taking place and the **generated clock** constraints are required.
    - **Forwarded Clock** (Page 32)
  - **Virtual Clock** 
    - a clock not sourced from any netlist element:
    - used to specify input and output delays of the data path for the purpose of timing analysis only like a test.
    - created by using ``create_clock`` command, but without providing the object (port thru which the clock is fed into the design).
  - **Physically Exclusive Clocks** (Page 42)
    - Two or more clocks MUXed to a single physical path thus only one of many clocks will run on the path per MUX selection.
#### Multicycle Path
