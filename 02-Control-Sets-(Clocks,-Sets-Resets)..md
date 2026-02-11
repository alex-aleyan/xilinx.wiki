### Sources: 
- https://github.com/alex-aleyan/xilinx/wiki/Sources
- https://stitt-hub.com/crafting-clean-reset-logic/
- [Cummings: Synchronous Resets? Asynchronous Resets? I am so confused! How will I ever know which to use?](https://github.com/alex-aleyan/fpga/blob/master/text_books/CummingsSNUG2002SJ_Resets-Synchronous%20Resets-Asynchronous%20Resets-Iam%20so%20confused-How%20will%20I%20ever%20know%20which%20to%20use.pdf)
- [Cummings: Asynchronous & Synchronous Reset Design Techniques - Part Deux](https://github.com/alex-aleyan/fpga/blob/master/text_books/CummingsSNUG2003Boston_Resets.pdf)
### Resets
- System reset is required in order to put the logic into a known state.
- Most **Resets** are **active low** since the CMOS transistors can easier **sink the current** than to **source the current**.
- Most FPGAs provide elements with both **Synch Resets** (preferred) and **Async Resets**. Always check the device documentation for details.
- The Reset level (active high vs active low) is vendor specific to avoid utilizing extra logic from data path. Always check the device documentation for details.
- Try to minimize usage of control signals (**Set**, **Reset**, **Clear**) as much as possible.
- Minimum **Recover Time** (**RT**; a.k.a. **Reset Recovery Time**) is the **time between the de-assertion of the reset and the next triggering edge of the clock**.
- Violation of **RT** may leave a circuit in **metastable state** (the data did not have enough time to "settle"). Utilize double flops to drive the Async Reset on a flip flop (insert the double flop between the source of the reset signal and the Async Pin on the flop thus synchronizing it before it reaches the flop - see figure at 36:00 of Lecture 11).
- Tools are tuned for synchronous logic/resets.
- Async logic **used to be** popular due to lower power consumption (fewer voltage switching yields less power consumption; typically clock consumes 50% of the power on a chip).
    - **Async SET/RESET** (and **CLOCK**s) are always connected directly to the flip-flop control signals (and not via **datapath**/**LUT**s). In other words, both live on dedicated CLOCK, SET/RESET **rails** and do not utilize the **data-path** nor the **data-path resources**.
    - **Async logic** utilizes hand shaking which essentially consumes almost as much power as clocks.
    - **Async logic** is utilized seldomly but maybe implemented due to protocol requirements, to meet speed requirements, or solve special problems like implementing a frequency divider if low-skew buffer in unavailable. 
    - **Async Reset** - a reset independent of the clock.
    - The advantage of **Async Resets** is that **data-path** is guaranteed to be clean (no extra logic is utilized to implement an **Async Reset**; this comes straight from **Cummings papers** by the way).
- **Synch Reset** - a reset is considered synchronous if assertion and desertion are both synchronous with the clock.
    - **Synch Resets** are automatically timed and **don't require special timing constraints**.
    - **Synch Resets** don't require switches/settings to analyze timing.
    -**Synch SET/RESET** are connected directly to the flip-flop **control signals** in a **SLICE** when all flip-flops and the LUTs in the **SLICE** share the same **control sets**, but can be moved to the **data-path** when **Synchronous** SETs/RESETs are mixed with **Asynchronous** SETs/RESETs (Asynch SETs/RESETs are given priority).
- Some FPGA components (**BRAM**'s output registers) utilize **Synchronous Resets** only - thus using **Async Resets** in you code will prevent the tool from utilizing the **BRAM** thus worsening the **place&route effort**.
- Instead of using **Async Reset**, it has become a common technique to make at least the **de-assertion** of the Reset **synchronous to the clock** thus assuring that the reset is captured and maximum **Reset Recovery Time** is achieved:
    ```
    process(clk; rst_n) then
        if (rst_n = '0') then
            rff1 <= '0';
            rff2 <= '0';
        elsif ( rising_edge(clk) ) then -- notice we wait for the clock edge to deassert the rff1 and propogate to rff2
            rff1 <= '1';
            rff2 <= rff1 ;
        end if;
    end
    
    -- Another example
    process(clk, async_reset_in)
    begin
        -- Asynchronous assertion logic
        if async_reset_in = '1' then
            rst_meta <= '1';
            rst_sync <= '1';
        -- Synchronous deassertion logic (triggered by clock)
        elsif rising_edge(clk) then
            rst_meta <= '0';
            rst_sync <= rst_meta; -- Deasserts one cycle after rst_meta deasserts
        end if;
    end process;
    ```
- FPGAs have dedicated **reset trees** and most things are already taken care of for you. On older FPGAs, the reset trees were implemented in HDL to allow all modules to come out of a reset on the same clock cycle.
- Utilize Reset Synchronizer to controls the number of clock cycles to hold active the reset for:
    ```
    process (Async_Reset, Clock)
    begin
	if (Async_Reset = ‘1’) then
		Reset_reg <= (others => ‘1’);
		Reset <= ‘1’;
	elsif ( rising_edge(Clock) ) then
		Reset_reg <= Reset_reg(RESET_WIDTH-2 downto 0) & ‘0’;
		Reset     <= Reset_reg(RESET_WIDTH-1);
	end if;
    end process;
    ```
- When data is evaluated only when VALID signal is set, no need to implement resets (this strategy will yield reduced fan out):
    ```
    process(Clock)
    begin
        if (rising_edge(Clock)) then
            if (Reset = ‘1’) then -- BAD: Unnecessary Reset!!!
                Data_Out <= (others => ‘0’);
            else
                if (Data_Valid = ‘1’) then
                    Data_Out <= Data_In;
                end if;
            end if;
        end if;
    end process;

    process(Clock)
    begin
        if (rising_edge(Clock)) then
            if (Data_Valid = ‘1’) then -- Still must make sure that Data_valid is set LOW during reset.
                Data_Out <= Data_In;
            end if;
        end if;
    end process;
    ```
- Two philosophies for follower flip flops (shift registers):
    - Don't mix follower flip flops and reset-able flip flops under a single process (otherwise extra logic is utilized to reset the follower FFs). Separate them as shown below! (straight from cummings). In this case, better just reset all flipflops including the "follower" flipflops.
        ```
        // Splitting resettable and follower flops into two separate always blocks!
        // Such mix bag is an indication of congested design being optimized/patched here and there; bad practice but works.
        // Possibly no longer an issue with current tools and devices.
        // Resettable follower FF:
        always @(posedge clk) begin
            if (!rst_n) begin
                rff1 <= 1'b0;
                rff2 <= 1'b0;
            end else begin
                rff1 <= d;
                rff2 <= rff1 ;
            end
        end
        // Follower FF without Reset:
        always @(posedge clk) begin
            rff3 <= rff2 ;
            rff4 <= rff3 ;
        end
        ```
    - BETTER: Don't reset shift registers at all! Instead, hold the reset long enough for the reset values to propagate thru the shift registers. I like this one better since it would utilize less logic thus easing the optimization effort of the tool! Removing reset signal can save resources and improve timing tremendously. 

### Timing Violation Cases:
- ```async_default``` (original designer decided to create an async reset launched on pos clock edge and registered the reset on neg clock edge of the same clock).
  - Stretch and multi-cycle: stretch to let the RST propagate thru pipelines in the design (no need to provide the pipelines with their own resets).
  - Constraint to place the FF's close to each other.
  - multi-cycle it
  - separate clocks (and add FF synchronizers)
  - False Path it