# Build Instructions - Linux

Note: Tested on Ubuntu 18.04. These instructions should work for other distributions with some modifications (e.g., package manager, package names, etc).

## Build Instructions:

1. Download the build script from [here](https://gist.github.com/AlbertoCasasOrtiz/6e4dce4cb8448e4989e33dae741df948).

2. Open terminal and execute the script as follows:

    `./opensim-linux-build-script.sh`

3. Wait until the building process has finished.

## Troubleshooting:

1. **Permission denied:**

    * **Error message**:

          bash: ./opensim-linux-build-script.sh: Permission denied

    * **Solution**: Grant execution permission to the script:

          chmod 777 opensim-linux-build-script.sh

2. **Failed to load libraries when starting opensim after build:**

    * **Error message**:

          Error: While executing opensim once installed: Failed to load one or more dynamic libraries for OpenSim.
          java.langUnsatisfiedLinkError: /opt/opensim-gui/sdk/lib/libosimJavaJNI.so: libadolc.so.2: cannot open shared object file: No such file or directory.

    * **Solution**:

      Add the following two lines to the beginning of the file: `/opt/opensim-gui/bin/opensim`.

          export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/home/<user>/opensim-workspace/opensim-core-dependencies/adol-c/lib64
          export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/home/<user>/opensim-workspace/opensim-core-dependencies/ipopt/lib