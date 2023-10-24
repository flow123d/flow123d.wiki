# Integrated Profiler
Flow123d is instrumented by our own Profiler (see `src/system/sys_profiler`). It is enabled by default in all builds (release in particular).
The profiler's primary output is into a JSON file, which is automatically post-processed by a Python script into a summary table.
The output file could be set or turn-off by the --profiler_path and --no_profiler options.

# Intel's VTUNE 
One can build a VTUNE enabled image by the script `config/vtune_image/build-vtune.sh`. It builds `flow-dev-gnu-vtune:<IMAGE_TAG>` image.
The related container with specific environment variables and port forwarding could be started by 

```
bin/fterm vtune-gnu
```
Then run `bin/vtune_backend` script to start VTUNE server in the container. The URL is printed to stdout. Use it in a web browser on HOST
to access VTUNE gui. The browser on the HOST is just a frontend to the server running in the CONTAINER so use the paths specific to the container. It seems that the `build_tree` symlink is not accepted by the server so use rather full path to the flow123d binary, like
```
Application: /home/<usename>/workspace/flow123d/build_<branch>/bin/flow123d
```
You should specify the program arguments and working directory as well, e.g.
```
Application parameters:
01_soureces.yaml

Working directory:
/home/<username>/workspace/flow123d/tests/24_soulte_dg
```

 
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
