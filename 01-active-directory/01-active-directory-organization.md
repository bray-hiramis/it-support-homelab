# Section 1: Active Directory Organization

## Summary
In this section, I will demonstrate how to create an AD Organization:
- OU structure
- User accounts
- Security groups
- Computer organization

The directory will serve as the foundation for future IT support and service desk troubleshooting scenarios.

## Active Directory Implementation

For this demonstration, we will be simulating a company organization. We will use the name *Northstar Solutions* as our fictional company.

<img src="/_assets/01-active-directory/northstar-org.png">

Since our initial setup for the Domain Name is *lab.internal*, we will stick to this name so we don't have to rebuild our Domain Controller.

**Company: Northstar Solutions
Domain: lab.internal
Domain Controller: DC01**

## Organizational Unit (OU) Structure and Implementation

1. We will start by creating our Parent OU. Start the DC01 machine from VirtualBox.
2. Once the machine is turned on, open the *Server Manager* application.
3. Click on Tools > Active Directory Users and Computers.
<img src="/_assets/01-active-directory/ou-01.png">

4. Right-click on the *lab.internal* forest > New > Organization Unit.
<img src="/_assets/01-active-directory/ou-02.png">

5. Name the new OU to *Northstar*, and click **OK**.
6. We will repeat the process of creating a new OU, but this time inside the *Northstar* OU.
<img src="/_assets/01-active-directory/ou-03.png">

7. Create three (3) sub-OUs inside the *Northstar* OU:
      - Users
      - Computers
      - Groups
      - Service Accounts (Optional for now...)
<img src="/_assets/01-active-directory/ou-04.png">

8. Each of the three (3) sub-OUs will have their own sub-OUs. We will start with the *Users* OU. Create the following sub-OUs for the *Users* OU:
      - Executive
      - Human Resources
      - Finance
      - Information Technology
      - Operations
<img src="/_assets/01-active-directory/ou-05.png">

9. Next, create the following sub-OUs for the *Computers* OU:
      - Servers
      - Administrator Workstations
      - Helpdesk Workstations
      - Client Workstations
<img src="/_assets/01-active-directory/ou-06.png">

10. Lastly, create the following sub-OUs for the *Groups* OU:
      - Department Groups
      - Role Groups
      - Resource Access Groups
<img src="/_assets/01-active-directory/ou-07.png">

### Move workstations to the Computers OU

In the previous Chapter, we confirm that all the Virtual Machines we created are now connected to the Domain.

I will demonstrate in this section the process of moving these machines to the *Computers* OU.

1. Start the DC01 machine from Virtual Box.
2. Once the machine is turned on, open the *Server Manager* application.
3. Click on Tools > Active Directory Users and Computers.
<img src="/_assets/01-active-directory/ou-01.png">

4. Expand the *lab.internal* forest > click on *Computers* container.
<img src="/_assets/01-active-directory/ou-08.png">

5. Let's move the ADM01 computer to the *Administrator Workstations OU* first. Right-click on the ADM01 > Move.
<img src="/_assets/01-active-directory/ou-09.png">

6. In the *Move* window, expand the *Northstar* OU > expand the *Computers* OU > and select *Administrator Workstations* OU > click **OK**.
<img src="/_assets/01-active-directory/ou-10.png">
<img src="/_assets/01-active-directory/ou-27.png">

7. Follow the **Step 5** and **Step 6** to move the remaining computers to their corresponding OUs below:
      - Move to *Northstar/Computers/Helpdesk Workstations*
         - HD01
      - Move to *Northstar/Computers/Servers*
         - FS01
      - Move to *Northstar/Computers/Client Workstations*
         - CLIENT01
         - CLIENT02
         - CLIENT03

## Create Active Directory Employee User Accounts

In this section, I will demonstrate how to create a User Account in Active Directory.

> [!NOTE]
> All the names mentioned in this demonstration are all fictional and only use for Educational Purposes.

1. Start the DC01 machine from Virtual Box.
2. Once the machine is turned on, open the *Server Manager* application.
3. Click on Tools > Active Directory Users and Computers.
<img src="/_assets/01-active-directory/ou-01.png">

4. We will create the users for the **Executive** OU first. Expand the *lab.internal* forest > expand the *Northstar* OU > expand the *Users* OU > right-click on the *Executive* OU > click **New** > User.
<img src="/_assets/01-active-directory/ou-11.png">

5. In the *New Object - User* window, type the name of our first employee:
      - First name: Olivia
      - Last name: Bennett
      - Full name: Olivia Bennett
      - User logon name: olivia.bennett
      - And click **Next**
<img src="/_assets/01-active-directory/ou-12.png">

6. Still in the *New Object - User* window:
      - Password: Welcome123
      - Confirm password: Welcome123
      - Check the *User must change password at the next logon*
      - Click **Next** > and click **Finish**
<img src="/_assets/01-active-directory/ou-13.png">

7. Repeat the **Step 4** to **Step 6** to create the second Executive User.
      - First name: Ethan
      - Last name: Carter
      - Full name: Ethan Carter
      - User logon name: ethan.carter
      - Password: Welcome123
      - Confirm password: Welcome123
      - Check the *User must change password at the next logon*
<img src="/_assets/01-active-directory/ou-14.png">

8. Next, let's create the users for **Human Resources** OU. Inside the *Northstar* OU > expand the *Users* OU > right-click on the *Human Resources* OU > click **New** > User.
9. Add the three (3) users below:

| First name | Last name | User logon name | Password | User must change password at the next logon |
| ---------- | --------- | --------------- | -------- | ------------------------------------------- |
| Sophiah | Martinez | sophiah.martinez | Welcome123 | YES |
| Liam | Anderson | liam.anderson | Welcome123 | YES |
| Ava | Thompson | ava.thompson | Welcome123 | YES |

<img src="/_assets/01-active-directory/ou-15.png">

10. Next, let's create the users for **Finance** OU. Add the three (3) users below:

| First name | Last name | User logon name | Password | User must change password at the next logon |
| ---------- | --------- | --------------- | -------- | ------------------------------------------- |
| Noah | Williams | noah.williams | Welcome123 | YES |
| Isabella | Garcia | isabella.garcia | Welcome123 | YES |
| Lucas | Robinson | lucas.robinson | Welcome123 | YES |

<img src="/_assets/01-active-directory/ou-26.png">

11. Next, let's create the users for **Information Technology** OU. Add the three (3) users below:

| First name | Last name | User logon name | Password | User must change password at the next logon |
| ---------- | --------- | --------------- | -------- | ------------------------------------------- |
| Daniel | Reyes | daniel.reyes | Welcome123 | YES |
| James | Wilson | james.wilson | Welcome123 | YES |
| Michael | Foster | michael.foster | Welcome123 | YES |

<img src="/_assets/01-active-directory/ou-16.png">

12. Next, let's create the users for **Operations** OU. Add the two (2) users below:

| First name | Last name | User logon name | Password | User must change password at the next logon |
| ---------- | --------- | --------------- | -------- | ------------------------------------------- |
| Charlotte | Davis | charlotte.davis | Welcome123 | YES |
| Benjamin | Clark | benjamin.clark | Welcome123 | YES |

<img src="/_assets/01-active-directory/ou-17.png">

13. Finally, we will add an Administrator account. This is going to be my personal account which has the main access to the Domain Controller. Add this user to the **Information Technology** OU.

| First name | Last name | User logon name | Password | User must change password at the next logon |
| ---------- | --------- | --------------- | -------- | ------------------------------------------- |
| Lab | Administrator | adm.labadmin | Welcome123 | YES |

<img src="/_assets/01-active-directory/ou-18.png">

**Total accounts:** 14 (13 employee accounts and 1 dedicated lab administrator account).

>[!IMPORTANT]
> Later, once we login using these accounts on their respective workstations, we are required to create a new password. For demonstration purposes, we will use this new password for all the accounts: **Pa55w.rdPa55w.rd**

### Update User Accounts's Job Title, Department, & Company

1. For this demonstration, we will use the account of *Olivia Bennett* located in *Executive* OU. Right-click on Olivia's name > click on *Properties*.
<img src="/_assets/01-active-directory/ou-30.png">

2. Go to *Organization* tab, and type the following information:
      - Job Title: Managing Director
      - Department: Executive
      - Company: Northstar Solutions
<img src="/_assets/01-active-directory/ou-31.png">

3. Click **Apply** > and click **OK**.

3. Repeat the same steps for the other User Accounts.

| Full Name | Job Title | Department | Company |
| --------- | --------- | ---------- | ------- |
| Ethan Carter | Operations Director | Executive | Northstar Solutions |
| Sophia Martinez | HR Manager | Human Resources | Northstar Solutions |
| Liam Anderson | HR Specialist | Human Resources | Northstar Solutions |
| Ava Thompson | Recruitment Specialist | Human Resources | Northstar Solutions |
| Noah Williams | Finance Manager | Finance | Northstar Solutions |
| Isabella Garcia | Accountant | Finance | Northstar Solutions |
| Lucas Robinson | Accounts Payable Specialist | Finance | Northstar Solutions |
| Daniel Reyes | IT Administrator | Information Technology | Northstar Solutions |
| James Wilson | Helpdesk Technician | Information Technology | Northstar Solutions |
| Michael Foster | IT Support Specialist | Information Technology | Northstar Solutions |
| Charlotte Davis | Operations Supervisor | Operations | Northstar Solutions |
| Benjamin Clark | Operations Associate | Operations | Northstar Solutions |

## Create Active Directory Groups

In this section, I will demonstrate how to create a Global Security Groups and Domain Local Security Groups.

### Global Security Groups

We will add the following Department groups below in the *Groups* OU and **add** the users on their appropriate department as a *Member of*:

| Group name | Members |
| ---------- | --------- |
| GG_DEPT_Executive | Olivia Bennett, Ethan Carter |
| GG_DEPT_HR | Sophia Martinez, Liam Anderson, Ava Thompson |
| GG_DEPT_Finance | Noah Williams, Isabella Garcia, Lucas Robinson |
| GG_DEPT_IT | Daniel Reyes, James Wilson, Michael Foster |
| GG_DEPT_Operations | Charlotte Davis, Benjamin Clark |
| GG_AllEmployees | All 13 employee accounts |

1. Start the DC01 machine from VirtualBox.
2. Once the machine is turned on, open the *Server Manager* application.
3. Click on Tools > Active Directory Users and Computers.
<img src="/_assets/01-active-directory/ou-01.png">

4. Expand the *lab.internal* forest > expand the *Northstar* OU > expand the *Groups* OU > right-click on the *Department Groups* OU > click **New** > Groups.
<img src="/_assets/01-active-directory/ou-19.png">

5. In the *New Object - Group* window, create the first Department: *GG_DEPT_Executive*
6. Set the *Group scope* to **Global**.
7. Set the *Group type* to **Security**.
<img src="/_assets/01-active-directory/ou-20.png">

8. Repeat the same steps for the remaining groups.
<img src="/_assets/01-active-directory/ou-21.png">

#### Add the Users to their appropriate Groups

1. In this demo, we will start adding the Users for *GG_DEPT_Executive* groups. Right-click *GG_DEPT_Executive* > click *Properties*
<img src="/_assets/01-active-directory/ou-22.png">

2. Click on the *Members* tab > click **Add**.
<img src="/_assets/01-active-directory/ou-23.png">

3. Type the name of the Users. Type it in this format:
      - Olivia Bennett; Ethan Carter
      - Click on **Check Names** to populate the user accounts.
      - Click **OK**
<img src="/_assets/01-active-directory/ou-24.png">

4. In the *GG_DEPT_Executive Properties* window, click **Apply** > and click **OK**.
<img src="/_assets/01-active-directory/ou-25.png">

5. Repeat the same steps to add the user accounts below to their corresponding Groups:
      - GG_DEPT_HR
         - Sophia Martinez; Liam Anderson; Ava Thompson
      - GG_DEPT_Finance
         - Noah Williams; Isabella Garcia; Lucas Robinson
      - GG_DEPT_IT
         - Daniel Reyes; James Wilson; Michael Foster
      - GG_DEPT_Operations
         - Charlotte Davis; Benjamin Clark
      - GG_AllEmployees
         - *Olivia Bennett; Ethan Carter; Sophia Martinez; Liam Anderson; Ava Thompson; Noah Williams; Isabella Garcia; Lucas Robinson; Daniel Reyes; James Wilson; Michael Foster; Charlotte Davis; Benjamin Clark*

### Role Groups

In this section, we will create a Role-based group specifically for the IT Department User accounts.

| Group name | Members | Purpose |
| ---------- | --------- | --------- |
| GG_ROLE_IT_Administrators | Daniel Reyes | IT administrative responsibilities |
| GG_ROLE_Helpdesk | James Wilson | Helpdesk support responsibilities |
| GG_ROLE_IT_Support | Michael Foster | IT support responsibilities |

1. Start the DC01 machine from Virtual Box.
2. Once the machine is turned on, open the *Server Manager* application.
3. Click on Tools > Active Directory Users and Computers.
<img src="/_assets/01-active-directory/ou-01.png">

4. Expand the *lab.internal* forest > expand the *Northstar* OU > expand the *Groups* OU > right-click on the *Role Groups* OU > click **New** > Groups.
<img src="/_assets/01-active-directory/ou-28.png">

5. Type the group name *GG_ROLE_IT_Administrators* > set the *Group scope* to *Global* > set the *Group type* to *Security* > click **OK**
<img src="/_assets/01-active-directory/ou-29.png">

6. Repeat the same steps to create the remaining groups.
      - GG_ROLE_Helpdesk
      - GG_ROLE_IT_Support

#### Add the members to the Role groups

1. In the *Role Groups* OU, right-click on *GG_ROLE_IT_Administrators* > click **Properties**.
2. Click on the *Members* tab > then click on **Add**.
3. In the *Enter the object names to select*, type *Daniel Reyes* > click on **Check names** 
4. Repeat the same steps to add the User accounts to their respective Role Groups:
      - GG_ROLE_Helpdesk
         - James Wilson
      - GG_ROLE_IT_Support
         - Michael Foster

### Domain Local Security Groups (Shared Folder Groups)

Domain Local groups are used to assign permissions to shared resources hosted on FS01 machine.

| Group name | Purpose |
| ---------- | --------- |
| DL_FS01_HR_Read | Read access to HR shared folder |
| DL_FS01_HR_Modify | Modify access to HR shared folder |
| DL_FS01_Finance_Read | Read access to Finance shared folder |
| DL_FS01_Finance_Modify | Modify access to Finance shared folder |
| DL_FS01_Operations_Read | Read access to Operations shared folder |
| DL_FS01_Operations_Modify | Modify access to Operations shared folder |
| DL_FS01_IT_Read | Read access to IT shared folder |
| DL_FS01_IT_Modify | Modify access to IT shared folder |
| DL_FS01_Company_Read | Read access to general company resources |

1. Start the DC01 machine from Virtual Box.
2. Once the machine is turned on, open the *Server Manager* application.
3. Click on Tools > Active Directory Users and Computers.
4. Expand the *lab.internal* forest > expand the *Northstar* OU > expand the *Groups* OU > right-click on the *Resource Access Groups* OU > click **New** > Groups.
5. Type the name of the group (e.g. *DL_FS01_HR_Read*) > set the *Group scope* to **Domain Local** > set the *Group type* to *Security* > click **OK**.
6. Repeat the steps to add all the remaining Domain Local Groups.

<img src="/_assets/01-active-directory/ou-32.png">

<!-- TODO: Global to Domain Local Membership -->