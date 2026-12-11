# Section 5: Initial Machine Configuration

[Go back to the previous section: Windows Client Installation](/00-homelab-infrastructure/04-windows-client-installation.md)

## Summary
In this section, I will demonstrate how to set up the IP addresses and DNS of all the machines. This documentation will show the process of navigating into the network settings of Windows server and Windows 11.

## Requirements
| VM Name | IP Address | Subnet Mask | Gateway | Preferred DNS |
| ------- | ---------- | ----------- | ------- | ------------- |
| DC01 | 10.10.10.10 | 255.255.255.0 | 10.10.10.1 | 1.1.1.1 or 8.8.8.8 |
| FS01 | 10.10.10.20 | 255.255.255.0 | 10.10.10.1 | 10.10.10.10 |
| ADM01 | 10.10.10.30 | 255.255.255.0 | 10.10.10.1 | 10.10.10.10 |
| HD01 | 10.10.10.40 | 255.255.255.0 | 10.10.10.1 | 10.10.10.10 |
| CLIENT01 | 10.10.10.50 | 255.255.255.0 | 10.10.10.1 | 10.10.10.10 |
| CLIENT02 | 10.10.10.60 | 255.255.255.0 | 10.10.10.1 | 10.10.10.10 |
| CLIENT03 | 10.10.10.70 | 255.255.255.0 | 10.10.10.1 | 10.10.10.10 |

## Configuration

### Domain Controller Name and IP address setup
1. For this demo, we will start with the DC01 machine. Start the DC01 machine from the VirtualBox.
2. In the Windows server desktop screen, right click on the Start icon.
<img src="/_assets/00-homelab-setup/ipsetup-01.png">

3. Click on *System*.
<img src="/_assets/00-homelab-setup/ipsetup-02.png">

4. In the About page, click on *Rename this PC*.
<img src="/_assets/00-homelab-setup/ipsetup-03.png">

5. Rename this PC to *DC01* (All uppercase letters), and click **Next**.
<img src="/_assets/00-homelab-setup/ipsetup-04.png">

6. Click **Restart Now** to apply the changes.
<img src="/_assets/00-homelab-setup/ipsetup-05.png">

7. Relogin to the Windows Server, and on the taskbar, right click on the Network Icon > click on *Open Network & Internet Settings*.
<img src="/_assets/00-homelab-setup/ipsetup-06.png">

8. Under Advanced network settings, click on *Change adapter options*.
<img src="/_assets/00-homelab-setup/ipsetup-07.png">

9. Since we are using 2 ethernet adapters when we initially setup our virtual machines, we need to identify which one should have the static IP address.
To confirm it, press **CTRL + R** and type **CMD**, and click **OK** or press ENTER.
<img src="/_assets/00-homelab-setup/ipsetup-08.png">

10. In the Command Prompt application, type ```ipconfig /all``` and press ENTER.
<img src="/_assets/00-homelab-setup/ipsetup-09.png">

11. We are looking for the Ethernet Adapter without a Default Gateway or with a alphanumeric character DNS server, which in this case it is the *Ethernet Adapter 2*
<img src="/_assets/00-homelab-setup/ipsetup-10.png">

12. Now that we now which adapter to select, go back to the *Change adapter options*. Now in Network Connections window, right click on the Ethernet 2 and click on *Properties*.
<img src="/_assets/00-homelab-setup/ipsetup-11.png">

13. In the properties window, double click on *Internet Protocol Version 4 (TCP/IPv4)* or click on *Properties*.
<img src="/_assets/00-homelab-setup/ipsetup-12.png">

14. In the Internet Protocol Version 4 (TCP/IPv4) properties, click on Use the following IP Address.
15. For DC01, use the IP address below:
      - IP Address: 10.10.10.10
      - Subnet Mask: 255.255.255.0
      - Default Gateway: 10.10.10.1
      - Preferred DNS server: 1.1.1.1
      - Alternate DNS server: 8.8.8.8
      - And click **OK**
<img src="/_assets/00-homelab-setup/ipsetup-13.png">

16. Close the Ethernet 2 Properties.
17. Close the Network Connection settings.
18. To confirm the new IP address, go back to **CMD** again, and type ```ipconfig /all```
<img src="/_assets/00-homelab-setup/ipsetup-14.png">

>[!IMPORTANT]
> Since we are also using the same Operating System for the **FS01** machine, we can follow the same steps to Rename this PC and access the Network Settings of **FS01**. However, we will be using a different IP address and DNS server. Please use the IP address below:
>
>- **IP Address: 10.10.10.20**
>- Subnet Mask: 255.255.255.0
>- Default Gateway: 10.10.10.1
>- **Preferred DNS server: 10.10.10.10**
>- Alternate DNS server: (Not required)


### Domain Members Name and IP address setup

1. For this demo, we will use the ADM01. Start the ADM01 from the VirtualBox.
2. Once login, right click on the Start icon and click on *System*.
<img src="/_assets/00-homelab-setup/ipsetup-15.png">
<img src="/_assets/00-homelab-setup/ipsetup-16.png">

3. Click on *Rename this PC*.
<img src="/_assets/00-homelab-setup/ipsetup-17.png">

4. Set the name of ADM01 (all uppercase letters), and click **Next**.
<img src="/_assets/00-homelab-setup/ipsetup-18.png">

5. Click on *Restart now* to apply the changes.
<img src="/_assets/00-homelab-setup/ipsetup-19.png">

6. Once the machine restarted, relogin to the local account, and this time we will use a shortcut code to open the Network Settings.
      - Press CTRL + R to open the Run window.
      - Type **ncpa.cpl**
      - Click **OK** or press ENTER.
<img src="/_assets/00-homelab-setup/ipsetup-20.png">

7. We can follow the **Step 11** of [Domain Controller Name and IP address setup](#domain-controller-name-and-ip-address-setup) to identify which ethernet adapter to update the IP address and DNS Server.
8. Once we identify which ethernet adapter to update, right click on the Ethernet Adapter and click on *Properties*.
<img src="/_assets/00-homelab-setup/ipsetup-21.png">

9. In the Ethernet Adapter Settings, click on *Internet Protocol Version 4 (TCP/IPv4)* or click on *Properties*.
<img src="/_assets/00-homelab-setup/ipsetup-22.png">

10. In the Internet Protocol Version 4 (TCP/IPv4) properties, click on *Use the following IP Address*.
11. For ADM01, use the IP address below:
      - **IP Address: 10.10.10.30**
      - Subnet Mask: 255.255.255.0
      - Default Gateway: 10.10.10.1
      - **Preferred DNS server: 10.10.10.10**
      - Alternate DNS server: (Not required)
      - And click **OK**
<img src="/_assets/00-homelab-setup/ipsetup-23.png">

12. Close all window and open **CMD** and type ```ipconfig /all``` to confirm the changes are successful.

> [!IMPORTANT]
> Repeat the same Rename this PC process for the **HD01**, **CLIENT01**, **CLIENT02**, **CLIENT03** and use the following IP address and DNS server accordingly for these machines.
> - **HD01**
>     - IP address: 10.10.10.40
>     - Subnet Mask: 255.255.255.0
>     - Default Gateway: 10.10.10.1
>     - Preferred DNS server: 10.10.10.10
>     - Alternate DNS server: (Not required)
> - **CLIENT01**
>     - IP address: 10.10.10.50
>     - Subnet Mask: 255.255.255.0
>     - Default Gateway: 10.10.10.1
>     - Preferred DNS server: 10.10.10.10
>     - Alternate DNS server: (Not required)
> - **CLIENT02**
>     - IP address: 10.10.10.60
>     - Subnet Mask: 255.255.255.0
>     - Default Gateway: 10.10.10.1
>     - Preferred DNS server: 10.10.10.10
>     - Alternate DNS server: (Not required)
> - **CLIENT03**
>     - IP address: 10.10.10.70
>     - Subnet Mask: 255.255.255.0
>     - Default Gateway: 10.10.10.1
>     - Preferred DNS server: 10.10.10.10
>     - Alternate DNS server: (Not required)

> [!NOTE]
> All the machines are **not** yet connected to the DC01 machine. Over the next few sections, we will deploy the AD DS for DC01 and join the rest of the machines to the Domain.

[Go to the next section: Deploy Active Directory and Domain Services](/00-homelab-infrastructure/06-deploy-active-directory-domain-services.md)