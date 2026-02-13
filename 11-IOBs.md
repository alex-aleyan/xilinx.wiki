Sources:
- [UG571 - Ultrascale SelectIO](https://docs.amd.com/v/u/en-US/ug571-ultrascale-selectio)
- [UG974 - Ultrascale Libraries](https://docs.amd.com/r/en-US/ug974-vivado-ultrascale-libraries)
- [UG949 - Design Methodology](https://docs.amd.com/r/en-US/ug949-vivado-design-methodology)

### Typical scenarios:
- Serial with Diff paris
  - ```o_ser_data -> OBUFDS(IOSTANDARD=LVDS_25) => O_SER_P/O_SER_N```
  - Use these attributes to place FF into IOB Flops
     ```
     attribute IOB
     attribute IOB of o_ser : signal is "TRUE":
     
     obuf_out: OBUFDS
       generic map (IOSTANDARD => "LVDS_25")
       port map ( O  => o_ser_p,
                  OB => o_ser_n,
                  I  => o_ser );
    ```     