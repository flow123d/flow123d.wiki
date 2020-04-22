# Integrated Profiler
The code is instrumented to provide information about runtime of the main computational blocks.
The information is gathered over all running processes. 
 
# OProfile - statistical profiler
See [Using OProfile ...](https://blogs.gnome.org/bbiggs/2005/10/12/using-oprofile/).

## run 'operf' under privileged docker
    
    bin/fterm -p
    operf bin/flow123d ...

In order to obtain also callgraph information the code has to be compiled with the frame pointer,
with debugging information, but without static profiler (the '-p' option).

    set(FLOW_CC_FLAGS "-DFLOW123D_DEBUG -g -fno-omit-frame-pointer") 

## making reports

1. find CPU consuming binary (flow123d vs. libraries ...)
   (only items over 4%)
   ```
   opreport --long-filenames --threshold 4.0
   ```

2. get top hit code points (line number info, over 3%, select only particular file)
   ```
    opreport --symbols --debug-info --threshold 3.0 <long-filename>
   ```

3. get callers
   ```
   opreport --symbols --debug-info --callgraph --threshold 1.0 <long-filename>
   ```
