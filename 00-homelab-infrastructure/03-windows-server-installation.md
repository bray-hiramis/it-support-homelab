# Section 3: Windows Server 2022 Installation

[Go back to the previous section: VirtualBox Configuration](/00-homelab-infrastructure/02-virtualbox-configuration.md)

## Summary
In this section, I will be demonstrating how to install Windows Server 2022 in DC01 and FS01 machine.

## Prerequisite
Download the Windows server 2022 ISO from the Official Microsoft Website: https://www.microsoft.com/en-us/evalcenter/download-windows-server-2022

> [!NOTE]
> Save the ISO file to your preferred folder. For my case, I created a folder named **ISO**.

## Windows server installation

1. Start the DC01 machine from the VirtualBox.
   - 2 ways to start the virtual machine:
      - Double-click on the virtual machine or,
      - Select the Virtual Machine, click the start icon at the top
<img src="/_assets/00-homelab-setup/virtualmachine-osinstallation01.png">

2. In the opening screen, since we are installing a fresh Windows Server, leave the settings as default and click **Next**.
<img src="/_assets/00-homelab-setup/virtualmachine-osinstallation02.png">

3. Click **Install now**.
<img src="/_assets/00-homelab-setup/virtualmachine-osinstallation03.png">

4. For our demonstration, we will be using the *Windows Server 2022 Datacenter Evaluation (Desktop Experience)*, and click on **Next**.
<img src="/_assets/00-homelab-setup/virtualmachine-osinstallation04.png">

5. Accept the Microsoft License Terms, and click **Next**.
<img src="/_assets/00-homelab-setup/virtualmachine-osinstallation05.png">

6. Select *Custom: Install Microsoft Server Operating System only (Advanced)*
<img src="/_assets/00-homelab-setup/virtualmachine-osinstallation06.png">

7. Select the Drive we want to install the OS, and click **Next**.
<img src="/_assets/00-homelab-setup/virtualmachine-osinstallation07.png">

8. Once the installation is complete, the machine will automatically restart.
<img src="/_assets/00-homelab-setup/virtualmachine-osinstallation08.png">

9. In the initial Windows Server 2022 setup, set the password and click **Finish**.
   - For this demonstration, use the password below:
      - Password: *Welcome123*
<img src="/_assets/00-homelab-setup/virtualmachine-osinstallation09.png">

10. To access the login screen, press CTRL + ALT + DELETE
      - In virtualbox, click on *Input > Keyboard > Insert Ctrl-Alt-Del* or,
      - Host (Right CTRL key) + Del
   <img src="/_assets/00-homelab-setup/virtualmachine-osinstallation10.png">
   <img src="/_assets/00-homelab-setup/virtualmachine-osinstallation11.png">
   <img src="/_assets/00-homelab-setup/virtualmachine-osinstallation12.png">

> [!NOTE]
> In the next few sections, we will configure the IPv4 of this workstation and promote it to a Domain Controller.

> [!NOTE]
> We can follow the same steps to install the Windows Server 2022 to the **FS01** workstation.

[Go to the next section: Windows Client Installation](/00-homelab-infrastructure/04-windows-client-installation.md)