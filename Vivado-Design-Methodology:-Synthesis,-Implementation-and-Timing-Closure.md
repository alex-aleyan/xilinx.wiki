### Docs:
- **UG906** - [Design Analysis and (Timing) Closure Techniques](https://www.xilinx.com/support/documentation/sw_manuals/xilinx2019_1/ug906-vivado-design-analysis.pdf).
- **UG945** - [Using Constraints Tutorial](https://www.xilinx.com/support/documentation/sw_manuals/xilinx2019_1/ug945-vivado-using-constraints-tutorial.pdf)
 - **UG949** - [Vivado Design Methodology](https://www.xilinx.com/support/documentation/sw_manuals/xilinx2019_1/ug949-vivado-design-methodology.pdf)
### Notes :
- WNS = Worst Negative Slack ([ref](https://www.xilinx.com/support/answers/51455.html)).
- TNS = Total Negative Slack (sum of the negative slack paths).
- WHS = Worst Hold Slack.
- THS = Total Hold Slack (sum of the negative hold slack paths).

### Post-Synthesis
```xilinx::designutils::report_failfast``` \
**Flow Navigator -> Open Synthesized Design -> Report Clock Interactions** \
**Flow Navigator -> Open Synthesized Design -> Report Timing Summary**