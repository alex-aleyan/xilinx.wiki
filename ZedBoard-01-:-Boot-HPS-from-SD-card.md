### USB-UART Setup
- Setting up USB-UART:
    - http://zedboard.org/sites/default/files/documentations/ZedBoard_HW_UG_v2_2.pdf
    - https://www.cypress.com/documentation/software-and-drivers/microsoft-certified-usb-uart-driver
    - https://community.cypress.com/docs/DOC-10856
- Setting up sdcard:
    - Download this zip file: [zedboard_oob_design.zip](https://github.com/alex-aleyan/xilinx/blob/master/zedboard/zedboard_oob_design.zip)
    - On windows, format your sdcard to FAT32
    - copy files from ```zedboard_oob_design.zip\ZedBoard_OOB_Design\sd_image``` to you **SDcard**.
- Talking to the board: 
    - **ATTENTION**: You might have to **disconnect the UART-USB cable** during the boot process and plug it in once **LD12-DONE** lights up.
    - Follow this instructions: https://github.com/alex-aleyan/xilinx/blob/master/zedboard/docs/GSC-AES-Z7EV-7Z020-G-v1f-press-1.pdf
    - Check the drivers:
        ```
        [root@localhost admin]# lsusb
        Bus 002 Device 003: ID 04b4:0008 Cypress Semiconductor Corp. 
        ```
    - Bring up the serial connection: ```sudo screen /det/ttyACM0 115200```