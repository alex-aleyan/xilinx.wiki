Welcome to the xilinx wiki!

### Links:
https://store.digilentinc.com/zedboard-zynq-7000-arm-fpga-soc-development-board/ \
https://reference.digilentinc.com/reference/programmable-logic/zedboard/start?redirect=1 \
http://zedboard.org/product/zedboard \
https://www.arm.com/resources/education/education-kits \
http://www.zynqbook.com/?_ga=2.3610928.1238336875.1589467975-1278097476.1586913541 \
https://www.xilinx.com/products/silicon-devices/soc/zynq-7000.html?_ga=2.3610928.1238336875.1589467975-1278097476.1586913541


### installing Vivado 2017.4 on Linux:
1. Download **Vivado HLx 2017.4: All OS installer Single-File Download (TAR/GZIP - 16.17 GB)**: [archive](https://www.xilinx.com/support/download.html)
1. Untar the tarball using ```tar -zxvf Xilinx_Vivado_SDK_2017.4_1216_1.tar.gz```
1. Launch the installation by going to the untarred directory and running this command:
    ```
    ./xsetup --agree 3rdPartyEULA,WebTalkTerms,XilinxEULA 
             --batch Install 
             --edition "Vivado HL WebPACK"
             --location "/opt/tools/xilinx"
    ```


