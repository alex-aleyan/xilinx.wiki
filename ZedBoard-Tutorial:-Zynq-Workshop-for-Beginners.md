## Table of Contents
- [Standalone UART to PS (HPS)](https://github.com/alex-aleyan/xilinx/wiki/ZedBoard-Tutorial:-Zynq-Workshop-for-Beginners#standalone-uart-to-ps-hps)


## Standalone UART to PS (HPS):
### References:
- [Zynq Geek: Zedboard - SDK HelloWorld Example](http://zedboard.org/content/zedboard-sdk-helloworld-example)
- [Zynq_ZedBoard_Vivado_Workshop_ver1.0.pdf](http://www.zedboard.org/sites/default/files/design/Zynq_ZedBoard_Vivado_Workshop_ver1.0.pdf.zip)

### Setting up your environment:
- Forget about windows. For some reason, Xilinx SDK has been struggling to find my hardware in Windows. Instead, do everything on CentOS. In VirtualBox settings for your guest OS: 
    - Enable USB Controller as USB 3.0 9xHCI) Controller
    - Hijack **2012 Cypress Semiconductor Cypress-USB2UART-Ver1.0g**
    - Hijack **Digilent USB Device[0900]**
- When booting, make sure the ZedBoard PROG(J17) and UART (J14) cables are plugged in to your PC.
- ISSUE: When running Vivado, make sure to launch with as sudo and the board powered up and conneccted - otherwise the programmer does not see the board (FIXME: figure out why)
- Check if cable drivers are installed and install the drivers if not ([source](https://forum.digilentinc.com/topic/4559-centos-vivado-xilinx-jtag-cable/)):
    - ```lsusb | grep future```
    - ```sudo <PATH_TO_VIVADO_INSTALLATION>/Vivado/<VERSION>/data/xicom/cable_drivers/lin64/install_script/install_drivers/install_drivers```
## Exercise 1 - Getting something (anything!) working
- Listing all board configurations ```regsub -all {\s+} [ get_board_parts ] \n```
- PS on FPGA.
    - FIXME: provide two method:
        - via automated script (```vivado -mode batch -source do_build.tcl```).
        - via manual procedure.
    - **Flow Navigator->Open Implemented Design** (Gotta open Implemented Design before Exporting Hardware).
    - **File->Export-> Export Hardware**
        - ```write_hwdef -force  -file /opt/usr/admin/gitrepos/xilinx/zedboard/devel/projects/Zynq_ZedBoard_Vivado_Workshop/exerise_01/build_201007_131528/zedboard_base_proj.sdk/zedboard_top.hdf```
- SDK Part
    - **File->Launch SDK**
    - **File->New->Board Support Package**
    - **File->New->Application Project**
    - **SK Terminal -> + -> /dev/ttyACM0**
    - **Xilinx -> Program FPGA**
    - **Run -> Run As -> Launch On Hardware**
    - Load software
## Exercise 2
Same as Exercise01 but replace the content of helloworld.c with:
``` 
#include <stdio.h>
#include "platform.h"

#include "xgpiops.h"
#include "xparameters.h"

int main()
{
    // typedef struct {
    // 	   u16 DeviceId;		/**< Unique ID of device */
    // 	   u32 BaseAddr;		/**< Register base address */
    // } XGpioPs_Config;

    XGpioPs_Config * xgpio_config_p ;

    // typedef struct {
    // 	   XGpioPs_Config  GpioConfig;	 /**< Device configuration */
    // 	   u32             IsReady;		 /**< Device is initialized and ready */
    // 	   XGpioPs_Handler Handler;	     /**< Status handlers for all banks */
    // 	   void            *CallBackRef; /**< Callback ref for bank handlers */
    // 	   u32             Platform;	 /**< Platform data */
    // 	   u32             MaxPinNum;	 /**< Max pins in the GPIO device */
    // 	   u8              MaxBanks;	 /**< Max banks in a GPIO device */
    //     u32             PmcGpio;      /**< Flag for accessing PS GPIO for versal*/
    // } XGpioPs;

    XGpioPs xgpiops_p ;

    int status, led = 0;

    init_platform();

    printf("Hello World\n\r");

    xgpio_config_p = XGpioPs_LookupConfig(XPAR_PS7_GPIO_0_DEVICE_ID);

    //status = XGpioPs_CfgInitialize(&xgpiops_p, xgpio_config_p, xgpio_config_p->BaseAddr);
    status = XGpioPs_CfgInitialize(&xgpiops_p, xgpio_config_p, (*xgpio_config_p).BaseAddr);

    XGpioPs_SetDirectionPin( &xgpiops_p, 7, 1) ;

    while(1){
            for (int count=0; count < 20000000; count++){}
            XGpioPs_WritePin( &xgpiops_p, 7, 0 );
            for (int count=0; count < 20000000; count++){}
            XGpioPs_WritePin( &xgpiops_p, 7, 1 );
            printf("Hello World\n\r");
    }
    //cleanup_platform();
    return 0;
}
```
## Exercise 3
- Start with exercise 2
- 

## Exercise 4
- ISSUE: In **AXI QUAD SPI** instance, uncheck the **Enable STARTUP Primitive**: [Link addressing the issue with SCLK](https://forums.xilinx.com/t5/Processor-System-Design-and-AXI/AXI-SPI-output-ports/td-p/826560)
- Script from block design:
```
update_compile_order -fileset sources_1
open_bd_design {/opt/usr/admin/gitrepos/xilinx/zedboard/devel/projects/Zynq_ZedBoard_Vivado_Workshop/exerise_04/build_201118_092207/zedboard_ex01.srcs/sources_1/bd/design_1/design_1.bd}
startgroup
endgroup
startgroup
set_property -dict [list CONFIG.PCW_USE_FABRIC_INTERRUPT {1} CONFIG.PCW_IRQ_F2P_INTR {1}] [get_bd_cells processing_system7_0]
endgroup
startgroup
create_bd_cell -type ip -vlnv xilinx.com:ip:axi_gpio:2.0 axi_gpio_0
endgroup
set_property location {2.5 764 -51} [get_bd_cells axi_gpio_0]
set_property location {2.5 983 239} [get_bd_cells axi_gpio_0]
startgroup
create_bd_cell -type ip -vlnv xilinx.com:ip:axi_quad_spi:3.2 axi_quad_spi_0
endgroup
set_property location {2 978 339} [get_bd_cells axi_quad_spi_0]
set_property location {2 973 181} [get_bd_cells axi_gpio_0]
set_property location {2 1042 374} [get_bd_cells axi_quad_spi_0]
set_property location {2 1028 376} [get_bd_cells axi_quad_spi_0]
set_property location {2 1063 378} [get_bd_cells axi_quad_spi_0]
set_property location {2 965 188} [get_bd_cells axi_gpio_0]
set_property -dict [list CONFIG.C_GPIO_WIDTH {16} CONFIG.C_INTERRUPT_PRESENT {0}] [get_bd_cells axi_gpio_0]
INFO: [Ipptcl 7-1463] No Compatible Board Interface found. Board Tab not created in customize GUI
set_property -dict [list CONFIG.C_USE_STARTUP {0} CONFIG.C_USE_STARTUP_INT {0}] [get_bd_cells axi_quad_spi_0]
startgroup
apply_bd_automation -rule xilinx.com:bd_rule:axi4 -config { Clk_master {/processing_system7_0/FCLK_CLK0 (100 MHz)} Clk_slave {Auto} Clk_xbar {Auto} Master {/processing_system7_0/M_AXI_GP0} Slave {/axi_gpio_0/S_AXI} intc_ip {New AXI Interconnect} master_apm {0}}  [get_bd_intf_pins axi_gpio_0/S_AXI]
INFO: [Ipptcl 7-1463] No Compatible Board Interface found. Board Tab not created in customize GUI
Slave segment </axi_gpio_0/S_AXI/Reg> is being mapped into address space </processing_system7_0/Data> at <0x4120_0000 [ 64K ]>
apply_bd_automation -rule xilinx.com:bd_rule:axi4 -config { Clk_master {/processing_system7_0/FCLK_CLK0 (100 MHz)} Clk_slave {Auto} Clk_xbar {Auto} Master {/processing_system7_0/M_AXI_GP0} Slave {/axi_quad_spi_0/AXI_LITE} intc_ip {New AXI Interconnect} master_apm {0}}  [get_bd_intf_pins axi_quad_spi_0/AXI_LITE]
Slave segment </axi_quad_spi_0/AXI_LITE/Reg> is being mapped into address space </processing_system7_0/Data> at <0x41E0_0000 [ 64K ]>
endgroup
connect_bd_net [get_bd_pins axi_quad_spi_0/ext_spi_clk] [get_bd_pins processing_system7_0/FCLK_CLK0]
set_property location {3.5 1568 608} [get_bd_cells axi_quad_spi_0]
set_property location {4 1551 220} [get_bd_cells axi_gpio_0]
set_property location {3 1027 540} [get_bd_cells ps7_0_axi_periph]
set_property location {2 679 528} [get_bd_cells rst_ps7_0_100M]
set_property location {2 594 490} [get_bd_cells rst_ps7_0_100M]
connect_bd_net [get_bd_pins axi_quad_spi_0/ip2intc_irpt] [get_bd_pins processing_system7_0/IRQ_F2P]
set_property location {3 1048 250} [get_bd_cells ps7_0_axi_periph]
set_property location {3 1041 402} [get_bd_cells ps7_0_axi_periph]
set_property location {2 680 663} [get_bd_cells rst_ps7_0_100M]
set_property location {2 656 430} [get_bd_cells rst_ps7_0_100M]
make_wrapper -files [get_files /opt/usr/admin/gitrepos/xilinx/zedboard/devel/projects/Zynq_ZedBoard_Vivado_Workshop/exerise_04/build_201118_092207/zedboard_ex01.srcs/sources_1/bd/design_1/design_1.bd] -top
startgroup
apply_bd_automation -rule xilinx.com:bd_rule:board -config { Board_Interface {btns_5bits} Manual_Source {Auto}}  [get_bd_intf_pins axi_gpio_0/GPIO]
apply_bd_automation -rule xilinx.com:bd_rule:board -config { Manual_Source {Auto}}  [get_bd_intf_pins axi_quad_spi_0/SPI_0]
endgroup
```

## Exercise 9 - Talking to external components
- Links:
  - https://www.digikey.com/en/products/detail/maxim-integrated/MAX31723PMB1/3758887
  - https://datasheets.maximintegrated.com/en/ds/MAX31723PMB1.pdf
  - https://pdfserv.maximintegrated.com/en/an/