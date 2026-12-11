# Section 2: VirtualBox Configuration

[Go back to the previous section: Lab Architecture](/00-homelab-infrastructure/01-lab-architecture.md)

## Summary

In this section, I will be demonstrating how to setup the Virtual Machines for my Homelab and the Networking used.

---

## Virtual Machine Configuration

### VM name: DC01
1. Open Oracle VirtualBox and click <strong>New</strong>.
<img src="/_assets/00-homelab-setup/virtualmachineconfig01.png">

2. Set the VM Name to DC01.
3. Select the ISO Image of Windows Server 2022.
4. Uncheck the <i>Proceed with Unattended Installation</i>
<img src="/_assets/00-homelab-setup/virtualmachineconfig02.png">

5. Expand the <strong>Specify virtual hardware</strong>.
6. Set the Base Memory to 4096 MB.
7. Set the Number of CPUs to 2.
<img src="/_assets/00-homelab-setup/virtualmachineconfig03.png">

8. Expand the <strong>Specify virtual hard disk</strong> and leave everything at default.
<img src="/_assets/00-homelab-setup/virtualmachineconfig04.png">

9. Click Finish.

> [!NOTE]
> We can follow the same steps and configuration for the <strong>FS01 workstation</strong>.

### VM name: ADM01
1. Open Oracle VirtualBox and click <strong>New</strong>.
<img src="/_assets/00-homelab-setup/virtualmachineconfig01.png">

2. Set the VM Name to ADM01.
3. Select the ISO Image for Windows 11 Enterprise.
4. Uncheck the <i>Proceed with Unattended Installation</i>
<img src="/_assets/00-homelab-setup/virtualmachineconfig05.png">

5. Expand the <strong>Specify virtual hardware</strong>.
6. Set the Base Memory to 4096 MB.
7. Set the Number of CPUs to 2.
<img src="/_assets/00-homelab-setup/virtualmachineconfig03.png">

8. Expand the <strong>Specify virtual hard disk</strong> and leave everything at default.
<img src="/_assets/00-homelab-setup/virtualmachineconfig06.png">

9. Click Finish.

### VM Name: CLIENT01 - 03
1. Open Oracle VirtualBox and click <strong>New</strong>.
<img src="/_assets/00-homelab-setup/virtualmachineconfig01.png">

2. Set the VM Name to CLIENT01.
3. Select the ISO Image.
4. Uncheck the <i>Proceed with Unattended Installation</i>
<img src="/_assets/00-homelab-setup/virtualmachineconfig07.png">

5. Expand the <strong>Specify virtual hardware</strong>.
6. Set the Base Memory to 4096 MB.
7. Set the Number of CPUs to 2.
<img src="/_assets/00-homelab-setup/virtualmachineconfig08.png">

8. Expand the <strong>Specify virtual hard disk</strong> and leave everything at default.
<img src="/_assets/00-homelab-setup/virtualmachineconfig09.png">

9. Click Finish.

> [!NOTE]
> Repeat the same steps for <strong>CLIENT02</strong> and <strong>CLIENT03 workstations</strong>.

> [!NOTE]
> We can follow the same steps and configuration for the <strong>HD01 workstation</strong>.

---

## Virtual Machine Network Adapter

1. Select to highlight the Virtual Machine (In this example, select DC01).
2. Click on Settings.
<img src="/_assets/00-homelab-setup/virtualmachine-network01.png">

3. Switch to Expert tab and click on Network.
<img src="/_assets/00-homelab-setup/virtualmachine-network02.png">

4. In Adapter 1 tab, set the <strong>Attached to</strong> to *Internal Network*.
5. Set the **Name** to *lab-net*.
<img src="/_assets/00-homelab-setup/virtualmachine-network03.png">

6. Switch to Adapter 2, click **Enable Network Adapter**, set the **Attached to** to *NAT*, and click **OK**
<img src="/_assets/00-homelab-setup/virtualmachine-network04.png">

> [!NOTE]
> Repeat the same steps to **FS01**, **ADM01**, **HD01**, and **CLIENT01-03** worskstations.

> [!IMPORTANT]
> The Adapter 1 will serve as our Internal Network in order for the FS01, ADM01, HD01, CLIENT01-03 workstations to connect/communicate with DC01 through DNS and Domain joining. The Adapter 2 is only used for internet connection.

[Go to the next section: Windows Server 2022 installation](/00-homelab-infrastructure/03-windows-server-installation.md)