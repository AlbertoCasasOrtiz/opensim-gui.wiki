# Build Instructions - Windows

Note: Tested on Windows 10 and Windows 11.

1. Download the build script from [here](https://gist.github.com/AlbertoCasasOrtiz/f54a321faf2a4f2a04fb99e5d579a6f0).

2. Open Windows PowerShell as Administrator and execute the script as follows:

    `& 'opensim-windows-build-script.ps1'`

3. Wait until the building process has finished.

## Configuration:

1. **Casadi/Tropter**:

    * You can enable or disable Moco by setting the options `OPENSIM_WITH_CASADI` and `OPENSIM_WITH_TROPTER` to `on` or `off` in cmake. (You have to do this for both, opensim-core and opensim-core-dependencies).

2. **Build type**:

    * You can change the debug type by changing the --config value in cmake. The values allowed are:
        * Debug: debugger symbols; no optimizations (more than 10x slower). Library names end with _d.
        * Release: no debugger symbols; optimized.
        * RelWithDebInfo: debugger symbols; optimized. Bigger but not slower than Release; choose this if unsure.
        * MinSizeRel: minimum size; optimized.

    * Note: The same build type should be used for opensim-core and opensim-core-dependencies to avoid mysterious errors.

## Troubleshooting:

1. **Running scripts is disabled on the system:**

    * Error message:

      `&: File <path-to-script> cannot be loaded because running scripts is disabled on this system. For more information, see about_Execution_Policies at https://go.microsoft.com/fwlink/?LinkID=135170.`

    * Solution (more details on [this](https://stackoverflow.com/a/26955050/12928292) link):

        In PowerShell, as Administrator, you can allow execution of scripts with the following command

          Set-ExecutionPolicy Unrestricted -Scope CurrentUser

        Once you are done, you can set the policy back to default (Recommended):

          Set-ExecutionPpolicy Restricted -Scope CurrentUser
