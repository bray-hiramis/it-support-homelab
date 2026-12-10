# IT Support Homelab – Infrastructure Planning and Setup

---

## 1. Project Overview

### Objective
In this project, I will be demonstrating how to setup my personal homelab. I will be simulating a real world IT Company Infrastracture in a Virtualize Environment. By the end of this documentation, I will be able to demonstrate my skills in Virtualization and OS installation.

### Scope
The project will have the following components:
- 1 Domain Server Machine
- 1 File Server Machine
- 1 Administrator Machine
- 1 Helpdesk Machine
- and 3 Client Machines

Technologies:
- Hypervisor: Oracle VirtualBox
- Operating System: Windows Server 2022 and Windows 11 Enterprise <i>(Both are in Free Trial version)</i>

### Prerequisite
Aside from a capable machine, we also need the following software below:

- Oracle VirtualBox: https://www.oracle.com/virtualization/technologies/vm/downloads/virtualbox-downloads.html
- Windows Server 2022 ISO: https://www.microsoft.com/en-us/evalcenter/download-windows-server-2022
- Windows 11 Enterprise ISO: https://www.microsoft.com/en-us/evalcenter/evaluate-windows-11-enterprise

### My Lab Environment
| Component | Specification |
|-----------|---------------|
| Host Operating System | Linux Mint 22.2|
| Hypervisor | Oracle VirtualBox |
| Host Processor | Intel Core i3-1215U |
| Host RAM | 24GB |
| Host Storage | 1 TB m.2 SSD |

---

## 2. Infrastructure Planning

### Virtual Machine Inventory

| VM Name | Operating System | Role | RAM | CPU |
| ------- | ---------------- | ---- | --- | --- |
| DC01 | Windows Server 2022 | Domain Controller | 4GB | 2 cores |
| FS01 | Windows Server 2022 | File Server | 4GB | 2 cores |
| ADM01 | Windows 11 Enterprise | Administrator Workstation | 4GB | 2 cores |
| HD01 | Windows 11 Enterprise | Helpdesk Workstation | 3GB | 2 cores |
| CLIENT01 | Windows 11 Enterprise | Client Workstation | 3GB | 2 cores |
| CLIENT02 | Windows 11 Enterprise | Client Workstation | 3GB | 2 cores |
| CLIENT03 | Windows 11 Enterprise | Client Workstation | 3GB | 2 cores |

### Network Topology Diagram
<img src="/_assets/00-homelab-setup/Homelab Topology.png" alt="Network topology diagram of my personal homelab.">

### IP Address Planning

| VM Name | IP Address | Subnet Mask | Gateway | Preferred DNS |
| ------- | ---------- | ----------- | ------- | ------------- |
| DC01 | 10.10.10.10 | TBD | TBD | 1.1.1.1 or 8.8.8.8 |
| FS01 | 10.10.10.20 | TBD | TBD | 10.10.10.10 |
| ADM01 | 10.10.10.30 | TBD | TBD | 10.10.10.10 |
| HD01 | 10.10.10.40 | TBD | TBD | 10.10.10.10 |
| CLIENT01 | 10.10.10.50 | TBD | TBD | 10.10.10.10 |
| CLIENT02 | 10.10.10.60 | TBD | TBD | 10.10.10.10 |
| CLIENT03 | 10.10.10.70 | TBD | TBD | 10.10.10.10 |

> [!NOTE]
> These IP addresses are used as static IP for the first adapter. The second adapter used to connect to the internet will use the Host's Network ID and Gateway to dynamically generate the IP addresses for each instance.

---

## 3. Virtual Machine Creation

## Virtual Machine Configuration

### VM name: DC01
1. Open Oracle VirtualBox and click <strong>New</strong>.
<img src="/_assets/00-homelab-setup/virtualmachineconfig01.png" alt="Network topology diagram of my personal homelab.">

2. Set the VM Name to DC01.
3. Select the ISO Image.
4. Uncheck the <i>Proceed with Unattended Installation</i>
<img src="/_assets/00-homelab-setup/virtualmachineconfig02.png" alt="Network topology diagram of my personal homelab.">

5. Expand the <strong>Specify virtual hardware</strong>.
6. Set the Base Memory to 4096 MB.
7. Set the Number of CPUs to 2.
<img src="/_assets/00-homelab-setup/virtualmachineconfig03.png" alt="Network topology diagram of my personal homelab.">

8. Expand the <strong>Specify virtual hard disk</strong> and leave everything at default.
<img src="/_assets/00-homelab-setup/virtualmachineconfig04.png" alt="Network topology diagram of my personal homelab.">

9. Click Finish.

> [!NOTE]
> We can follow the same steps and configuration for the <strong>FS01 workstation</strong>.

### VM name: ADM01
1. Open Oracle VirtualBox and click <strong>New</strong>.
<img src="/_assets/00-homelab-setup/virtualmachineconfig01.png" alt="Network topology diagram of my personal homelab.">

2. Set the VM Name to ADM01.
3. Select the ISO Image.
4. Uncheck the <i>Proceed with Unattended Installation</i>
<img src="/_assets/00-homelab-setup/virtualmachineconfig05.png" alt="Network topology diagram of my personal homelab.">

5. Expand the <strong>Specify virtual hardware</strong>.
6. Set the Base Memory to 4096 MB.
7. Set the Number of CPUs to 2.
<img src="/_assets/00-homelab-setup/virtualmachineconfig03.png" alt="Network topology diagram of my personal homelab.">

8. Expand the <strong>Specify virtual hard disk</strong> and leave everything at default.
<img src="/_assets/00-homelab-setup/virtualmachineconfig06.png" alt="Network topology diagram of my personal homelab.">

9. Click Finish.

### VM Name: CLIENT01 - 03
1. Open Oracle VirtualBox and click <strong>New</strong>.
<img src="/_assets/00-homelab-setup/virtualmachineconfig01.png" alt="Network topology diagram of my personal homelab.">

2. Set the VM Name to CLIENT01.
3. Select the ISO Image.
4. Uncheck the <i>Proceed with Unattended Installation</i>
<img src="/_assets/00-homelab-setup/virtualmachineconfig07.png" alt="Network topology diagram of my personal homelab.">

5. Expand the <strong>Specify virtual hardware</strong>.
6. Set the Base Memory to 3096 MB.
7. Set the Number of CPUs to 2.
<img src="/_assets/00-homelab-setup/virtualmachineconfig08.png" alt="Network topology diagram of my personal homelab.">

8. Expand the <strong>Specify virtual hard disk</strong> and leave everything at default.
<img src="/_assets/00-homelab-setup/virtualmachineconfig09.png" alt="Network topology diagram of my personal homelab.">

9. Click Finish.

> [!NOTE]
> Repeat the same steps for <strong>CLIENT02 and CLIENT03 workstations</strong>.

> [!NOTE]
> We can follow the same steps and configuration for the <strong>HD01 workstation</strong>.