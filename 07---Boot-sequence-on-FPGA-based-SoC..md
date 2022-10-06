### Boot Sequence on FPGA based SoC:
```
      Power on
         || 
         \/ 
    FSBL (PS init)
         || 
         \/ 
    FSBL (program PL)
         || 
         \/ 
       U-BOOT 
         || 
         \/ 
     Linux KERNEL 
         || 
         \/ 
 Linux Root File System 
         || 
         \/ 
  Linux KERNEL Drivers 
         || 
         \/ 
 User Level Applications
```