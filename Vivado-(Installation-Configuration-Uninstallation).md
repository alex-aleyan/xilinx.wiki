### Vivado, ISE, Simulators Compatibility: 
- Links
  - [Vivado Tools Compatibility](https://www.xilinx.com/support/answers/68324.html)
  - [ISE Tools Compatibility](https://www.xilinx.com/support/answers/18419.html)
  - [OS Compatibility](https://www.xilinx.com/support/answers/54242.html)

### Installing Vivado 2017.4 on RHEL6:
1. Download **Vivado HLx 2017.4: All OS installer Single-File Download (TAR/GZIP - 16.17 GB)**: [archive](https://www.xilinx.com/support/download.html)
1. Untar the tarball using ```tar -zxvf Xilinx_Vivado_SDK_2017.4_1216_1.tar.gz```
1. DO NOT TRY TO LAUNCH FROM SHARED DIRECTORY OF THE VIRTUAL MACHINE - COPY TO THE GUEST OS
1. Run the config scripts first in <UNTAR DIR>/Xilinx_Vivado_SDK_2017.4_1216_1/bin/setupEnv.sh
1. Launch the installation by going to the untarred directory and running this command:
    ```
    ./xsetup --agree 3rdPartyEULA,WebTalkTerms,XilinxEULA \
             --batch Install \
             --edition "Vivado HL WebPACK" \
             --location "/opt/tools/xilinx"
    ```
1. Append to the path in your **/etc/bashrc**: 
    ```
    export PATH="$PATH:/opt/tools/xilinx/Vivado/2017.4/bin"
    ```
### Environment Variables:
* Links:
    * [Link1](https://www.xilinx.com/support/answers/11630.html)
    * [Link2](https://www.xilinx.com/support/answers/66722.html)
    * [Link3](https://www.xilinx.com/support/answers/2493.html)
    * [Link4](https://www.xilinx.com/support/answers/60154.html)
    * [Link5](https://forums.xilinx.com/t5/Welcome-Join/Vivado-version-environment-variable-not-set-in-2016-4/td-p/742715)
```
export PATH="$PATH:/opt/usr/tools/xilinx/Xilinx_Vivado_SDK_2019.1/Vivado/2019.1/bin/"
export XILINX_PATH="/opt/usr/tools/xilinx/Xilinx_Vivado_SDK_2019.1"
export XILINXD_LICENSE_FILE="2100@<ip>"
export LM_LICENSE_FILE="27009@<ip>"
```
### Un-installation Procedure:
1. Sources:
    1. [Link1](https://askubuntu.com/questions/1108238/uninstalling-vivado-from-ubuntu-18-0)
    1. [Link2](https://forums.xilinx.com/t5/Welcome-Join/Uninstalling-Vivado/td-p/774025)
1. \<INSTALL_DIR\>/Xilinx_Vivado_SDK_2017.4_1216_1/.xinstall/xsetup -b uninstall 