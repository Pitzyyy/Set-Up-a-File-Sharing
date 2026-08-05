# Active Directory — File Sharing Setup
This homelab activity demonstrates how to set up secure file sharing in an Active Directory environment by configuring shared folders, permissions, and user access through Active Directory.

## Environment Used

- Windows Server 2022
- VMware Workstation
- Windows 10 Pro / Enterprise

## 1.  Set-Up-a-File-Sharing - MAPPED DRIVED

## Lab Walkthrough:


<p align="center">
Set the appropriate share permissions to control how users can access the shared folder over the network.
  <img src="./assets/images/GPO_Ui.png" alt="Create new user"
       style="width:80%;height:80%;display:block;margin:0 auto;" />
</p>
<p align="center">
Add a domain user or group to specify which Active Directory accounts are allowed to access the shared resource.
  <img src="./assets/images/GPO_Ui.png" alt="Create new user"
       style="width:80%;height:80%;display:block;margin:0 auto;" />
</p>

<p align="center">
Select the Domain Users group from the Active Directory domain to provide shared folder access to domain user accounts.
  <img src="./assets/images/GPO_Ui.png" alt="Create new user"
       style="width:80%;height:80%;display:block;margin:0 auto;" />
</p>

<p align="center">
Configure the appropriate permissions for the Domain Users group to control their level of access to the shared folder.
  <img src="./assets/images/GPO_Ui.png" alt="Create new user"
       style="width:80%;height:80%;display:block;margin:0 auto;" />
</p>

<p align="center">
On the client machine, use Map Network Drive to assign the shared folder to the S: drive and enter the network location of the shared resource.
  <img src="./assets/images/GPO_Ui.png" alt="Create new user"
       style="width:80%;height:80%;display:block;margin:0 auto;" />
</p>

<p align="center">
Enter the server and shared folder path using the UNC format, such as \\ServerName\SharedFolder, to establish the connection.
  <img src="./assets/images/GPO_Ui.png" alt="Create new user"
       style="width:80%;height:80%;display:block;margin:0 auto;" />
</p>

<p align="center">
Confirm that the S: drive appears in File Explorer and that the domain user can successfully access the shared folder from the client machine.
  <img src="./assets/images/GPO_Ui.png" alt="Create new user"
       style="width:80%;height:80%;display:block;margin:0 auto;" />
</p>
