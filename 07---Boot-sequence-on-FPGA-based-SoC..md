### References:
- [Linux Boot Process](https://github.com/alex-aleyan/linux_wiki/wiki/boot-process-FIXME-(clean-up-and-see-FIXMEs))
- [Booting ZYNQ](https://youtu.be/rn6sNLCiNO4)
- Look into System V literature.
### Overview:
- Booting options:
    - over JTAG (slow)
    - from an SD Card (faster that JTAG)
    - over a network (PXE; fastest)
- Boot Sequence on FPGA based SoC - Load Boot Loader, U_Boot, KERNEL, ROOT File System, Device Tree:
```
      Power on
         || 
         \/ 
        FSBL 
 (PS init; ps7_init)
         || 
         \/ 
        FSBL 
(program PL; bit stream)
         || 
         \/ 
       U-BOOT 
     (System V)
         || 
         \/ 
     Linux KERNEL 
    (Kernel Image)
         || 
         \/ 
 Linux Root File System
(Root File System Image)
         || 
         \/ 
  Linux KERNEL Drivers 
         || 
         \/ 
 User Level Applications
```
* FSBL - First Stage Boot Loader.