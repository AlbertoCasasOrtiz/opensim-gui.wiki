# Build Instructions - Windows

Note: Tested on Windows 10 and Windows 11.

1. Download the build script from [here](https://gist.github.com/AlbertoCasasOrtiz/f54a321faf2a4f2a04fb99e5d579a6f0).

2. Open Windows PowerShell as Administrator.

3. Navigate to the folder where the script is located using the command `chdir`.

4. Execute the script:

    `& 'opensim-windows-build-script.ps1'`

5. Wait until the building process has finished.

## Troubleshooting:

1. **Running scripts is disabled on the system:**

  * Error message:

    `&: File <path-to-script> cannot be loaded because running scripts is disabled on this system. For more information, see about_Execution_Policies at https://go.microsoft.com/fwlink/?LinkID=135170.`

  * Solution (more details on [this](https://stackoverflow.com/a/26955050/12928292) link):

      In PowerShell, as Administrator, you can allow execution of scripts with the following command

        Set-ExecutionPolicy Unrestricted -Scope CurrentUser

      Once you are done, you can set the policy back to default (Recommended):

        Set-ExecutionPpolicy Restricted -Scope CurrentUser
