# Section 6: Deploy Active Directory Domain Services

[Go back to the previous section: Initial Machine Configuration](/00-homelab-infrastructure/05-initial-machine-configuration.md)

## Summary
In this section, I will demonstrate how to deploy AD DS to the Domain Controller machine.

## AD DS Deployment

1. Start the DC01 machine from VirtualBox.
2. Login with the local account.
3. Once login, the *Server Manager* application will automatically open.
<img src="/_assets/00-homelab-setup/adds-01.png">

4. Click on *Manage*.
5. Click on *Add Roles and Features* to open the *Add Roles and Features Wizard*.
<img src="/_assets/00-homelab-setup/adds-02.png">

6. In the *Before you begin* page, click **Next**.
7. In the *Select installation type* page, select **Role based or feature based installation** and click **Next**.
8. In the *Select destination server* page, select **Select a server from the server pool** > click on DC01 inside the *Server Pool* > and click **Next**.
9. In the *Select server roles* page, click on **Active Directory Domain Services**
10. On the pop-up window, click **Add Features** and click **Next**.
<img src="/_assets/00-homelab-setup/adds-03.png">
<img src="/_assets/00-homelab-setup/adds-04.png">

11. In the *Select features*, click **Next**.
12. In the *Active Directory Domain Services* page, click **Next**.
13. In the *Confirm installation selections* page, click **Install**.
<img src="/_assets/00-homelab-setup/adds-05.png">

14. Once installed, click on **Promote this Server to a Domain Controller** to open the *Active Directory Domain Services Configuration Wizard*.
<img src="/_assets/00-homelab-setup/adds-06.png">

15. In the *Deployment Configuration* page, select **Add a new forest** and type the *Root domain name*. For this demo, we will name it **lab.internal**. Click **Next**.
<img src="/_assets/00-homelab-setup/adds-07.png">

16. In the *Domain Controller Options* page, type the password.
      - For this demonstration, we will use an easy password: *Welcome123*, and click **Next**.
      - It is worth noting that in a real world setup, we must comply to the company's policy for creating a strong password.

17. In the *DNS Options* page, click **Next**.
18. In the *Additional Options* page, click **Next**.
19. In the *Paths* page, click **Next**.
20. In the *Review Options* page, click **Next**.
21. In the *Prerequisites Check* page, click **Install**.
<img src="/_assets/00-homelab-setup/adds-08.png">

22. Once installed, the machine will automatically restart.
<img src="/_assets/00-homelab-setup/adds-09.png">

23. We can verify that the ADDS installation is a success when we see the Netbios Name next to the Administrator name *e.g. LAB\Administrator*
<img src="/_assets/00-homelab-setup/adds-10.png">

> [!NOTE]
> Now that we have a Domain Controller, the next step is to connect all the machines to the Domain using the Domain Name settings. Other topics on how to use and manage ADDS will be cover on a different chapter. For now, this section and the remaining section after this will focus on domain joining.

[Go to the next section: Join Member Machine to the Domain](/00-homelab-infrastructure/07-join-member-machine-to-domain.md)