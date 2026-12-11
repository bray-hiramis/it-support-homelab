# Section 4: Windows Client Installation

[Go back to the previous section: Windows Server 2022 installation](/00-homelab-infrastructure/03-windows-server-installation.md)

## Summary
In this section, I will demonstrate how to install Windows 11 Enterprise for the client workstations.

## Prerequisite

Download the Windows 11 Enterprise ISO from the Official Microsoft Website: https://www.microsoft.com/en-us/evalcenter/evaluate-windows-11-enterprise

## Windows 11 installation

1. In this demonstration, we will install the Windows 11 Enterprise in **ADM01** machine. Start the ADM01 machine from VirtualBox.

2. In the startup page, press any key on the keyboard to load/boot the Windows 11 ISO.
<img src="/_assets/00-homelab-setup/virtualmachine-osinstallation13.png">

3. In the Select language settings, leave it as default and click **Next**.
<img src="/_assets/00-homelab-setup/virtualmachine-osinstallation14.png">

4. In the Select keyboard settings, leave it as default and click **Next**.
<img src="/_assets/00-homelab-setup/virtualmachine-osinstallation15.png">

5. In the Select setup option, choose *Install Windows 11*, check the *I agree everything with be deleted...*, and click **Next**.
<img src="/_assets/00-homelab-setup/virtualmachine-osinstallation16.png">

6. Accept the license term.
<img src="/_assets/00-homelab-setup/virtualmachine-osinstallation17.png">

7. Select the disk where we want to install the Windows 11, and click **Next**.
<img src="/_assets/00-homelab-setup/virtualmachine-osinstallation18.png">

8. In the Ready to install page, click **Install**.
<img src="/_assets/00-homelab-setup/virtualmachine-osinstallation19.png">

9. The machine will restart automatically once the installation is complete.
<img src="/_assets/00-homelab-setup/virtualmachine-osinstallation20.png">
<img src="/_assets/00-homelab-setup/virtualmachine-osinstallation21.png">

10. In the Country selection page, for this demonstartion, we will select United States. And click **Yes**.
<img src="/_assets/00-homelab-setup/virtualmachine-osinstallation22.png">

11. In the Select keyboard page, use the default US keyboard, and click **Yes**.
<img src="/_assets/00-homelab-setup/virtualmachine-osinstallation23.png">

12. In this demo, we will not be needing to add an additional keyboard, click **Skip**.
13. The Windows 11 will look for an update and the machine will restart automatically.
14. In the Microsoft Sign in page, click on *Sign-in options*.
<img src="/_assets/00-homelab-setup/virtualmachine-osinstallation24.png">

15. In the Sign-in options, choose *Domain joined instead*.
<img src="/_assets/00-homelab-setup/virtualmachine-osinstallation25.png">

16. Set the name to *adm01*, and click **Next**
<img src="/_assets/00-homelab-setup/virtualmachine-osinstallation26.png">

17. Set the password and click **Next**.
      - Password: *Welcome123*
<img src="/_assets/00-homelab-setup/virtualmachine-osinstallation27.png">

18. Repeat the same password to confirm it, and click **Next**.
19. Add your three (3) Security Questions, and click **Next**.
      - For this demo, choose any questions and answer it with the word *test*.
<img src="/_assets/00-homelab-setup/virtualmachine-osinstallation28.png">

20. In the Choose privacy settings, click **Next** and **Accept**.
<img src="/_assets/00-homelab-setup/virtualmachine-osinstallation29.png">

21. Wait until the Windows update is complete. The machine will restart automatically.
<img src="/_assets/00-homelab-setup/virtualmachine-osinstallation30.png">
<img src="/_assets/00-homelab-setup/virtualmachine-osinstallation31.png">

22. Once installation and update is done, we can now login using the Local Account.
<img src="/_assets/00-homelab-setup/virtualmachine-osinstallation32.png">
<img src="/_assets/00-homelab-setup/virtualmachine-osinstallation33.png">

> [!NOTE]
> Repeat the same steps to install Windows 11 Enterprise for:
> - HD01
> - CLIENT01
> - CLIENT02
> - CLIENT03
>
> Ensure to name the local machine according to the Name of the Virtual Machine.

[Go to the next section: Initial Machine Configuration](/00-homelab-infrastructure/05-initial-machine-configuration.md)