```
    # Change dir to the "hls_command_line/lab/dct"
    cd dsp-hls-2023.2-rev1-lab_files/training/hls_command_line/lab/dct/

    # Set up the config file:
    vim hls_config.cfg 
    
    # Run C Simulation & 
    vitis-run --mode hls --csim --config hls_config.cfg --work_dir dct
    vitis -w ..
    
    # Synthesize the C
    v++ -c --mode hls --config hls_config.cfg --work_dir dct
    vitis -w ..
    
    # Run Cosimulation:
    vitis-run --mode hls --cosim   --config hls_config.cfg --work_dir dct

    # Package the IP
    vitis-run --mode hls --package --config hls_config.cfg --work_dir dct
    vitis -w ..

    # Run Implementation/Place/Route:
    vitis-run --mode hls --impl --config hls_config.cfg --work_dir dct
```