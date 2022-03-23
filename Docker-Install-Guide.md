# Docker Install Guide
## System requirements
Your Windows machine must meet the following requirements to successfully install Docker Desktop:

### 1.- Hyper-V backend and Windows containers
* Windows 11 64-bit: Pro version 21H2 or higher, or Enterprise or Education version 21H2 or higher.
* Windows 10 64-bit: Pro 2004 (build 19041) or higher, or Enterprise or Education 1909 (build 18363) or higher.
* Hyper-V and Containers Windows features must be enabled.

The following hardware prerequisites are required to successfully run Client Hyper-V on Windows 10:
* 64 bit processor with Second Level Address Translation (SLAT)
* 4GB system RAM

### 2.- WSL 2 backend
* Windows 11 64-bit: Home or Pro version 21H2 or higher, or Enterprise or Education version 21H2 or higher.
* Enable the WSL 2 feature on Windows. For detailed instructions, refer to the Microsoft documentation. (For more information: https://docs.microsoft.com/en-us/windows/wsl/install)

The following hardware prerequisites are required to successfully run WSL 2 on Windows 10 or Windows 11:

* 64-bit processor with Second Level Address Translation (SLAT)
* 4GB system RAM
* BIOS-level hardware virtualization support must be enabled in the BIOS settings (For more information: https://docs.docker.com/desktop/windows/troubleshoot/#virtualization-must-be-enabled).
* Download and install the Linux kernel update package (available in: https://docs.microsoft.com/es-es/windows/wsl/install-manual#step-4---download-the-linux-kernel-update-package)

## Install Docker Desktop on Windows
1. Download instaler form: https://hub.docker.com/editions/community/docker-ce-desktop-windows/ an run the instaler

1. When prompted, ensure the Enable Hyper-V Windows Features or the Install required Windows components for WSL 2 option is selected on the Configuration page.

1. Follow the instructions on the installation wizard to authorize the installer and proceed with the install.

1. When the installation is successful, click Close to complete the installation process.

1. If your admin account is different to your user account, you must add the user to the docker-users group. Run Computer Management as an administrator and navigate to Local Users and Groups > Groups > docker-users. Right-click to add the user to the group. Log out and log back in for the changes to take effect.