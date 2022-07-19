### References:
- youtube (search **multicycle, cdc, reports, clock constraints, constraints**):
    - [Messages, Reports and Log Files Overview](https://www.youtube.com/watch?v=Krvd6bOpYG4)
    - [Using the Vivado Timing Constraint Wizard](https://www.youtube.com/watch?v=UmQ0PUEaOuk)
    - [Analyzing Implementation Results - **Reports** + **Device View** + **Schematic**](https://www.youtube.com/watch?v=VwVyNUslYJo)
    
### Docs/Links:
- [Design Analysis and Timing Closure Hub](https://www.xilinx.com/support/documentation-navigation/design-hubs/dh0006-vivado-design-analysis-and-timing-closure-hub.html)
- [Xilinx Timing Closure Slides](https://www.xilinx.com/publications/prod_mktg/club_vivado/presentation-2015/paris/Xilinx-TimingClosure.pdf)
- **UG903** - [Using Constraints](https://www.xilinx.com/support/documentation/sw_manuals/xilinx2019_1/ug903-vivado-using-constraints.pdf)
- **UG906** - [Design Analysis and (Timing) Closure Techniques](https://www.xilinx.com/support/documentation/sw_manuals/xilinx2019_1/ug906-vivado-design-analysis.pdf).
- **UG945** - [Using Constraints Tutorial](https://www.xilinx.com/support/documentation/sw_manuals/xilinx2019_1/ug945-vivado-using-constraints-tutorial.pdf)
 - **UG949** - [Vivado Design Methodology](https://www.xilinx.com/support/documentation/sw_manuals/xilinx2019_1/ug949-vivado-design-methodology.pdf)
    - **UG1292** - [Ultrafast Timing Closure Quick Reference](https://www.xilinx.com/content/dam/xilinx/support/documentation/sw_manuals/xilinx2020_1/ug1292-ultrafast-timing-closure-quick-reference.pdf)
    - **UG903** - [Design Analysis Closure Tutorial](https://www.xilinx.com/content/dam/xilinx/support/documentation/sw_manuals/xilinx2020_1/ug938-vivado-design-analysis-closure-tutorial.pdf)

### Notes :
- **WNS** = **W**orst **N**egative **S**lack ([ref](https://www.xilinx.com/support/answers/51455.html)).
- **TNS** = **T**otal **N**egative **S**lack (sum of the negative slack paths).
- **WHS** = **W**orst **H**old **S**lack.
- **THS** = **T**otal **H**old **S**lack (sum of the negative hold slack paths).
- Keep in mind:
  - **At Synthesis** (after Synthesis run is complete, but before Implementation is run):
    - **Setup** violations: must be resolved thru timing constrains.
    - **Hold** violations: ignored and will be resolved by the tool during implementation thru introduction of delays into logic path.
  - **At Implementation** (after Implementation run is complete) 
    - **Hold** violation: should not occur at the completion of the implementation run.
    - **Setup** violations: ideally do not occur here; if occur, utilize logic optimization coding techniques in your design's code. 

### Vivado Reports:
- Reports:
    - Post-Synthesis:
        - **Report DRC** (Design Rule Check).
        - **Report Clock Interactions**.
        - **Report Timing Summary** (report_timing_summary).
    - Post-Implementation:
        - **Report DRC** (Design Rule Check).
        - **Report Clock Interactions** (Black - no path between clocks exist, Green - 2 clocks interact and constrained, Yellow - partial false path, Red - clocks interact and constraints are missing).
        - **Report Timing Summary** (Check Timing, Intra-Clock Paths, Inter-Clock Paths, Unconstrained Paths).
        - **report_design_analysis**
            - [xilinx youtube video](https://www.youtube.com/watch?v=Cm23RJWQX7E))
            - report_design_analysis -h 
            - UG835 - Vivado Design Suite Tcl Command Reference Guide.
            - UG904 - Vivado Implementation.
            - UG949 - UltraFast Design Methodology Guide.
        - **Report Utilization**
        - report_fanout_nets
        - report_failfast

### Post-Synthesis (see **At Synthesis** above):
- Perform
  - **Check VDS**
  - **Design Rule Check**: Flow Navigator -> Open Synthesized Design -> Report DRC
  - https://www.xilinx.com/video/hardware/running-design-rule-checks-drcs-in-vivado.html
- ```xilinx::designutils::report_failfast```
- **Report Clock Interactions**: Flow Navigator -> Open Synthesized Design -> Report Clock Interactions
  - Check ```Timed (unsafe)``` - indicates issues with constraints.
  - Check ```Partial False Path (unsafe)``` - indicates issues with constrains (CDC).
  - Resolve any negative **WNS** but ignore **WHS** (resolved during implementation by the tool by utilizing delay insertion).
- **Report Timing Summary**: Flow Navigator -> Open Synthesized Design -> Report Timing Summary
  - Should not report any ***Setup*** violations; only ***Hold*** and ***Pulse Width???*** are allows.
### Typical Implementation Strategies to explore:
- Default / High Performance synthesis strategies
- Performance_ExploreWithRemap
- Congestion_SSI_SpreadLogic_Low
- Congestion_SSI_SpreadLogic_High
### Show GENERIC values via tcl:
- ```join [get_cells -hierarchical -regexp .*OMX3200_10G_INPUT_TOP_. ] "\n"```
- 
    ```
    get_property C_PORT_ID [get_cells DUAL_QUAD_10G_INPUT_MODULE_1_I/A_QUAD_10G_INPUT_MODULE_I/GEN_10G_PORT_GROUP[1].OMX3200_10G_INPUT_TOP_I]
        3'b000
    ```
- FIXME:resume with trying to put it into a list: https://stackoverflow.com/questions/43665075/get-result-of-tcl-exec-command-into-array
    ```
    set output_list [get_cells -hierarchical -regexp *OMX3200_10G_INPUT_TOP_. ]
    foreach line $output_list { 
        puts "$line: [get_property C_PORT_ID [get_cells $line] ]" 
    }
    ```
### Post-Implementation:
- ```report_utilization -slr```
- ```open_run impl_4; phys_opt_design``` if WNS is small, it will do another round of physical optimization and report any improvements. Keep running it until it passes or it reports no additional improvements to timing.
  - Upon completion: ```report_timing_summary -name timing_summary_2```
  - ```write_dcp``` - help write_dcp
  - ```write_bistream```
- You must resolve Synthesis setup and Synthesis hold constrains prior launching Implementation.
- No hold violations should exist after implementation is run (resolved by tool via routing delay insertions).
- Resolve setup violations (See **At Implementation** above).
- ```Router failed to resolve global congestion``` Error and resolution:
  - Useful links:
    - https://forums.xilinx.com/t5/Implementation/ERROR-Route-35-368-Router-failed-to-resolve-global-congestion/td-p/1111036
    - https://forums.xilinx.com/t5/Design-and-Debug-Techniques-Blog/Improving-QoR-with-report-qor-suggestions-in-Vivado/ba-p/1033308
    - https://www.xilinx.com/support/documentation/sw_manuals/xilinx2019_2/ug949-vivado-design-methodology.pdf#page=258
    - https://www.xilinx.com/support/documentation/sw_manuals/xilinx2019_2/ug1292-ultrafast-timing-closure-quick-reference.pdf
  - ``report_design_analysis``, ``report_utilization``, ``report_high_fanout_nets`` & ``xilinx::designutils::report_failfast``