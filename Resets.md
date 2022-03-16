### Resets

### Notes:
- Tools are tuned for synchronous logic/resets.
- Asynchronous logic **used to be** popular due to lower power consumption (fewer voltage switching yields less power consumption; typically clock consumes 50% of the power on a chip).
- **A**sync logic utilizes hand shaking which essentially consumes almost as much power as clocks.
- Async is utilized seldomly but maybe implemented due to protocol requirements, to meet speed requirements, or solve sepcial problems like implementing a frequency divider if low-skew buffer in unavailable. 
- Async Reset is independent of the clock.
- Most reset signals are active low since the CMOS transistors can easier sink the current than to source the current.
- Most FPGAs provide elements with both Synch Resets (preferred) and Async Resets. 
- It's always a good idea to use as fewer control signals (Reset, Set, Clear) as possible.
- 
- 
- 
- 
- 
- 
- 
- 
- 
- 
- 
- 
- 