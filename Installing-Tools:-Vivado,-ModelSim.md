### Vivado, ISE, Simulators Compatibility: 
- Links
  - [Vivado Tools Compatibility](https://www.xilinx.com/support/answers/68324.html)
  - [ISE Tools Compatibility](https://www.xilinx.com/support/answers/18419.html)
  - [OS Compatibility](https://www.xilinx.com/support/answers/54242.html)

### Installing Vivado 2017.4 on RHEL6:
1. Download **Vivado HLx 2017.4: All OS installer Single-File Download (TAR/GZIP - 16.17 GB)**: [archive](https://www.xilinx.com/support/download.html)
1. Untar the tarball using ```tar -zxvf Xilinx_Vivado_SDK_2017.4_1216_1.tar.gz```
1. Launch the installation by going to the untarred directory and running this command:
    ```
    ./xsetup --agree 3rdPartyEULA,WebTalkTerms,XilinxEULA \
             --batch Install \
             --edition "Vivado HL WebPACK" \
             --location "/opt/tools/xilinx"
    ```
1. Append to the path in your **/etc/bashrc**: ```export PATH="$PATH:/opt/tools/xilinx/Vivado/2017.4/bin" ```