The sqlops-widgets extension can currently be installed/upgraded with the following methods

## Install/Upgrade Wizard

The best way to install these widgets is with the provided script. 

1. Close SQL Operations Studio if it is already open

1. Download the latest version from the project [releases](https://github.com/Matticusau/sqlops-widgets/releases)

1. Extract the downloaded archive file to a temporary location (e.g. C:\install)

1. Open PowerShell and run `.\Install.ps1`

    The installer will prompt you to install each widget package. Use the `-force` parameter to avoid the prompt.

    ![install-prompts](https://github.com/Matticusau/sqlops-widgets/blob/master/docs/images/install-prompts.png)

    If you have any existing packages you will be prompted to upgrade them if a new version is provided. Use the `-force` parameter to avoid the prompt, or use `-OverwriteExisting` to re-install existing packages.

    ![install-upgradeprompt](https://github.com/Matticusau/sqlops-widgets/blob/master/docs/images/install-upgradeprompt.png)

    Use the `$VerbosePreference` to control the verbose information output during install

    ![install-verbose](https://github.com/Matticusau/sqlops-widgets/blob/master/docs/images/install-verbose.png)

1. Once the install wizard has completed, follow the instructions below for configuring/enabling the widget.

## Manual Install/Upgrade

To manually install these widgets into your SQL Operations Studio extensions folder follow these steps.

1. Close SQL Operations Studio if it is already open

1. Download the latest version from the project [releases](https://github.com/Matticusau/sqlops-widgets/releases)

1. Extract the downloaded archive file to a temporary location

1. Copy the various insights packs to your SQL Operations Studio extensions folder. The following example uses PowerShell to copy the files, simply replace the path with the path to you extracted to.

    ```PowerShell
    Set-Location -Path .\PathToExtractedFiles
    Copy-Item -Path * -Destination ~/.sqlops/extensions -Force -Recurse
    ```