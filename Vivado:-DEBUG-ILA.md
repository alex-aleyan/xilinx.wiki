- https://www.xilinx.com/support/documentation/sw_manuals/xilinx2019_1/ug936-vivado-tutorial-programming-debugging.pdf
- https://www.so-logic.net/documents/knowledge/tutorial/Basic_EDK_Tutorial/converted_EDK/Basic_EDK_Tutorial5.html
- http://web.mit.edu/6.111/www/f2017/handouts/labs/ila.html
- https://www.element14.com/community/community/design-challenges/pathtoprogrammable/blog/2018/12/20/debugging-by-means-of-logic-analyzer-in-vivado
- https://www.xilinx.com/support/documentation/ip_documentation/ila/v6_2/pg172-ila.pdf

### Procedure:
- Create **debug.xdc** file - it will be used to save generated debug constraints.
- Add ```mark_debug``` **attributes** to your code. Example:
  ```
  attribute MARK_DEBUG : string;
  signal reg_a std_logic_vector(15 downto 0)
  attribute mark_debug of reg_a: signal is "true";
  ```
- Run **Synthesis->Run Synthesis**
- Run **Synthesis->Setup Debug** -> **NEXT>** -> **NEXT>** -> **FINISH**
- Run **Run Implementation** which should prompt you to save generated debug constrains into your **debug.xdc** file.
- Run **PROGRAM AND DEBUG->Generate Bitstream** - very important to save the debug constraints upon pop-up!
- Run **Open Hardware Manager**
    - Open Target
    - Auto Detect
    - Program device -> select bit file -> Hit Program

### XMD:
- https://support.xilinx.com/s/question/0D52E00006iHrE6SAK/what-is-xmd?language=en_US
    - https://www.xilinx.com/htmldocs/xilinx12_1/est_rm.pdf
- https://support.xilinx.com/s/question/0D52E00006iI5X0SAK/xmd-changed-to-xsct-?language=en_US
    - https://www.xilinx.com/htmldocs/xilinx2018_1/SDK_Doc/xsct/use_cases/xsdb_standalone_app_debug.html
- Example:
    ```
    XMD% connect arm hw  
    XMD% dow ./temp/zynq/zynq.sdk/fsbl/bebug/fsbl.elf
    XMD% run
    XMD% stop
    XMD% dow ./temp/zynq/zynq.sdk/hello/bebug/hello.elf
    XMD% run
    ```