### Notes:
- Limit the nesting of the control constructs (if, else, for, when, case) to a depth greater than 5.
- When performing comparisons
    - Keep in mind the LUT input sizes. 
- Counters:
    - Pay extra attention to counters when counting up and comparing to a particular value - counting down and comparing may yield better results.
    - Instead of incapsulating a counter and its comparison within your state machine, bring them out to a separate process/always block. Count and compare in this outside process and set the flag for the FSM once the counter reaches the desired value.
