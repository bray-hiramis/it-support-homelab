# Section 7: Join Member Machine to the Domain

[Go back to the previous section: Deploy Active Directory Domain Services](/00-homelab-infrastructure/06-deploy-active-directory-domain-services.md)

## Summary
In this section, I will be demonstrating how to join a member machine to the Domain Controller/Server.

## Setup

### VM Name: FS01
1. Start FS01 machine from VirtualBox.
2. Login using the Local Account.
3. In the *taskbar*, right-click on the *Start* button and click on *System*.
4. In the About settings, scroll down and click on *Rename this PC (Advanced)*.
<img src="/_assets/00-homelab-setup/joinad-01.png">

5. In the *System Properties*, under *Computer Name* tab, click on **Change**.
6. In the *Computer Name/Domain Changes*, under *Member of*, click on **Domain**.
7. Type the domain name of DC01: *lab.internal*, and click **OK**
<img src="/_assets/00-homelab-setup/joinad-02.png">

8. In the *Windows Security* pop-up window, login using the DC01 domain username and password:
      - Username: Administrator
      - Password: Welcome123
      - Click **OK**
<img src="/_assets/00-homelab-setup/joinad-03.png">


9. A *Welcome* dialog box will show, click **OK**
10. It will remind to restart the machine, click **OK** and **Close**.
11. Then the Restart notification will show, click **Restart Now**.
12. Once the machine restarted, login again using the Local Account.
13. Open **CMD** and type ```ping 10.10.10.10```.
14. If successful, the Domain Controller will reply.
<img src="/_assets/00-homelab-setup/joinad-04.png">

### VM Name: ADM01

1. Start ADM01 machine from VirtualBox.
2. Login using the Local Account.
3. In the *taskbar*, right-click on the *Start* button and click on *System*.
4. In the About settings, scroll down and click on *Domain or workgroup*.
<img src="/_assets/00-homelab-setup/joinad-05.png">

5. In the *System Properties*, under *Computer Name* tab, click on **Change**.
6. In the *Computer Name/Domain Changes*, under *Member of*, click on **Domain**.
7. Type the domain name of DC01: *lab.internal*, and click **OK**
<img src="/_assets/00-homelab-setup/joinad-06.png">

8. In the *Windows Security* pop-up window, login using the DC01 domain username and password:
      - Username: Administrator
      - Password: Welcome123
      - Click **OK**
<img src="/_assets/00-homelab-setup/joinad-07.png">

9. A *Welcome* dialog box will show, click **OK**
10. It will remind to restart the machine, click **OK** and **Close**.
11. Then the Restart notification will show, click **Restart Now**.
12. Once the machine restarted, login again using the Local Account.
13. Open **CMD** and type ```ping 10.10.10.10```.
14. If successful, the Domain Controller will reply.
<img src="/_assets/00-homelab-setup/joinad-08.png">

> [!NOTE]
> We can follow the same steps we did for the ADM01 machine for HD01, CLIENT01, CLIENT02, and CLIENT03 machine to join them in the Domain.

## Final Setup

Once we added all the machines into our Domain Controller, we can check it through the *Active Directory Users and Computers* or in *Active Directory Administrative Center*.

<!-- Temporary Image. To be replaced soon... -->
<img src="/_assets/00-homelab-setup/joinad-09.png">

[Go back to the beginning of the section: Lab Architecture](/00-homelab-infrastructure/01-lab-architecture.md)