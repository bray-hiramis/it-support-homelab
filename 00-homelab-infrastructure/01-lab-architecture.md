# Section 1: Lab Architecture

## Project Overview

### Objective
In this project, I will be demonstrating how to setup my personal homelab. I will be simulating a real world IT Company Infrastracture in a Virtualized Environment. By the end of this documentation, I will be able to demonstrate my skills in Virtualization, OS installation, Active Directory Domain Services Deployment, and DNS/Domain joining.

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

### My Machine
| Component | Specification |
|-----------|---------------|
| Host Operating System | Linux Mint 22.2|
| Hypervisor | Oracle VirtualBox |
| Host Processor | Intel Core i3-1215U |
| Host RAM | 24GB |
| Host Storage | 1 TB m.2 SSD |

---

## Infrastructure Planning

### Virtual Machine Inventory

| VM Name | Operating System | Role | RAM | CPU |
| ------- | ---------------- | ---- | --- | --- |
| DC01 | Windows Server 2022 | Domain Controller | 4GB | 2 cores |
| FS01 | Windows Server 2022 | File Server | 4GB | 2 cores |
| ADM01 | Windows 11 Enterprise | Administrator Workstation | 4GB | 2 cores |
| HD01 | Windows 11 Enterprise | Helpdesk Workstation | 4GB | 2 cores |
| CLIENT01 | Windows 11 Enterprise | Client Workstation | 4GB | 2 cores |
| CLIENT02 | Windows 11 Enterprise | Client Workstation | 4GB | 2 cores |
| CLIENT03 | Windows 11 Enterprise | Client Workstation | 4GB | 2 cores |

<img src="/_assets/00-homelab-setup/virtualmachineconfig10.png" alt="Network topology diagram of my personal homelab.">

### Network Topology Diagram
<img src="/_assets/00-homelab-setup/Homelab Topology.png" alt="Network topology diagram of my personal homelab.">

*Source: I used https://app.diagrams.net/ to create this diagram*

### IP Address Planning

| VM Name | IP Address | Subnet Mask | Gateway | Preferred DNS |
| ------- | ---------- | ----------- | ------- | ------------- |
| DC01 | 10.10.10.10 | 255.255.255.0 | 10.10.10.1 | 1.1.1.1 or 8.8.8.8 |
| FS01 | 10.10.10.20 | 255.255.255.0 | 10.10.10.1 | 10.10.10.10 |
| ADM01 | 10.10.10.30 | 255.255.255.0 | 10.10.10.1 | 10.10.10.10 |
| HD01 | 10.10.10.40 | 255.255.255.0 | 10.10.10.1 | 10.10.10.10 |
| CLIENT01 | 10.10.10.50 | 255.255.255.0 | 10.10.10.1 | 10.10.10.10 |
| CLIENT02 | 10.10.10.60 | 255.255.255.0 | 10.10.10.1 | 10.10.10.10 |
| CLIENT03 | 10.10.10.70 | 255.255.255.0 | 10.10.10.1 | 10.10.10.10 |

[Go to the next section: VirtualBox Configuration](/00-homelab-infrastructure/02-virtualbox-configuration.md)