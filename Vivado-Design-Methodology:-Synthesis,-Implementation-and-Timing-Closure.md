### Docs/Links:
- **UG906** - [Design Analysis and (Timing) Closure Techniques](https://www.xilinx.com/support/documentation/sw_manuals/xilinx2019_1/ug906-vivado-design-analysis.pdf).
- **UG945** - [Using Constraints Tutorial](https://www.xilinx.com/support/documentation/sw_manuals/xilinx2019_1/ug945-vivado-using-constraints-tutorial.pdf)
 - **UG949** - [Vivado Design Methodology](https://www.xilinx.com/support/documentation/sw_manuals/xilinx2019_1/ug949-vivado-design-methodology.pdf)
- [Xilinx Timing Closure Slides](https://www.xilinx.com/publications/prod_mktg/club_vivado/presentation-2015/paris/Xilinx-TimingClosure.pdf)
### Notes :
- **WNS** = **W**orst **N**egative **S**lack ([ref](https://www.xilinx.com/support/answers/51455.html)).
- **TNS** = **T**otal **N**egative **S**lack (sum of the negative slack paths).
- **WHS** = **W**orst **H**old **S**lack.
- **THS** = **T**otal **H**old **S**lack (sum of the negative hold slack paths).

### Post-Synthesis
```xilinx::designutils::report_failfast``` \
**Flow Navigator -> Open Synthesized Design -> Report Clock Interactions** \
**Flow Navigator -> Open Synthesized Design -> Report Timing Summary**