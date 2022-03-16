### YouTube Channels:
- [Greg Stitt] (https://www.youtube.com/channel/UCxWas99LHAJj5Q_lky7D8eg)
- [Nandland](https://www.youtube.com/c/Nandland)
- [XilinxInc](https://www.youtube.com/user/XilinxInc)
- [cadencedesignsystems](https://www.youtube.com/c/cadencedesignsystems)


### Constraints:
- UG903 - Using Constraints
- [UG945 - Vivado Design Suite Tutorial: using constraints](https://www.xilinx.com/content/dam/xilinx/support/documentation/sw_manuals/xilinx2020_1/ug945-vivado-using-constraints-tutorial.pdf)

### Clock Domain Crossings:
- [Coding Style](https://github.com/alex-aleyan/hdl/blob/master/text_books/VHDL_Coding_Style.pdf)
- [Cummings](http://www.sunburst-design.com/papers/)
    - [Clock Domain Crossing (CDC) Design & Verification Techniques Using SystemVerilog](https://github.com/alex-aleyan/hdl/blob/master/text_books/CummingsSNUG2008Boston_CDC-%20Clock%20Domain%20Crossing%20Design%20and%20Verification%20Techniques%20Using%20SystemVerilog.pdf)
    - http://www.sunburst-design.com/papers/CummingsSNUG2002SJ_FIFO1.pdf
    - http://www.sunburst-design.com/papers/CummingsSNUG2002SJ_FIFO2.pdf
- http://www.verilab.com/files/sva_cdc_paper_dvcon2006.pdf
- “Clock Domain Crossing Demystified: The Second Generation Solution for CDC Verification,”
- http://en.wikipedia.org/wiki/Clock_Domain_Crossing_Verification - See references on this page!

### Resets:
- [Cummings](http://www.sunburst-design.com/papers/)
    - http://www.sunburst-design.com/papers/CummingsSNUG2002SJ_Resets.pdf
    - http://www.sunburst-design.com/papers/CummingsSNUG2003Boston_Resets.pdf
    - http://www.sunburst-design.com/papers/HunterSNUGSV_UVM_Resets_paper.pdf

### Vivado:
- Reports:
    - Post-Synthesis:
        - Report DRC (Design Rule Check).
        - Report Clock Interactions.
        - Report Timing Summary.
    - Post-Implementation:
        - report_utilization
            - report_utilization -slr
        - report_timing_summary
        - report_design_analysis
            - [xilinx youtube video](https://www.youtube.com/watch?v=Cm23RJWQX7E))
            - report_design_analysis -h 
            - UG835 - Vivado Design Suite Tcl Command Reference Guide.
            - UG904 - Vivado Implementation.
            - UG949 - UltraFast Design Methodology Guide.
        - report_fanout_nets
        - report_failfast

    