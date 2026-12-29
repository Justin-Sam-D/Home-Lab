# IT Support and Administration Home Lab

This is my IT Infrastructure Project where I have designed and implemented a Home Lab Environment using Active Directory. This Project will highlight my proficiency in deploying and managing IT Systems using tools and skills learned.

This Project not only shows my technical expertise in IT infrastructure Management but also my commitment to excellence in IT service delivery and readiness to contribute to Organizational IT operations.

## Table of Contents
1. [HomeLab Creation](homelab-creation)

## HomeLab Creation

In the Setup for this Home Lab, I will be using Hyper-V to create a virtualized Environment. The Primary Components involved in this setup will be: 

**Two Servers**

   One Server(Windows Server 2022) will act as the Domain Controller(DC01) responsible for managing the Active Directory as well as Authentication and Authorization within the domain.

   The Second Server(Windows Server 2022) will be used for File Storage, Applications, and additional services required within the network.(SRV02)

**Two Client Machines**

   The two client machines(Windows 10) will simulate End User Workstations with-in the network. Each machine will join the domain controlled by the domain controller.


   **Organizational Units**

   To keep the domain well structured and organized, we will create Organizational units for each department to manage users, computers and other resources.

   1. IT- Contains IT Support, SysAdmins, and Network Engineers
   2. Finance- Contains Finance Managers
   3. Administration- Contains Management, and administrative staff
   4. Customer Service- Contains Customer Service Representatives
   5. Sales- Contains Sales Representatives
   6. HR- Contains HR Manager and related personnel

**Summary of Steps for Creation**
| Step | Description |
| --- | --- |
| 1 | **Configure Hyper-V** : Open Hyper-V Manager from the Start menu, select your host machine, and configure virtual switches by going to Virtual Switch Manager in the right-hand Actions menu. We are going to create a Internal virtual switch(Labnet), to keep our network isolated from the internet.<img width="975" height="578" alt="image" src="https://github.com/user-attachments/assets/19e057f0-a238-4f98-9a4d-48a1b0642f93" /> |
| 2 | **Create the Virtual Machines** |
| 2.1 | **Create the Domain Controller**: In Hyper-V Manager, click New > Virtual Machine, and follow the wizard to set up the VM with appropriate settings such as name, generation, memory, network, virtual hard disk and Operating System.<br><br> <img width="975" height="578" alt="image" src="https://github.com/user-attachments/assets/7f7dd55b-a588-4c2d-b9cd-aa0bc85750ce" /><br><br> After wards, I select Generation 2<br><br><img width="975" height="576" alt="image" src="https://github.com/user-attachments/assets/e60e0ace-c6c1-4eec-8e0f-b25088759b5f" /><br><br>The RAM I will be allocating to the virtual machine will be 4096 MB(4GB)<br><br><img width="975" height="579" alt="image" src="https://github.com/user-attachments/assets/61a7a195-714b-4e11-a59a-45c6dd2ae87d" /><br><br>Than I select the network adapter to which the virtual machine will connect which is the virtual switch we made earlier(Labnet).<br><br><img width="975" height="578" alt="image" src="https://github.com/user-attachments/assets/799b6f6b-d9cd-450d-9724-0c24550a3dac" /><br><br>Next i'll create the virtual hard disk with an allocated memory of 60 GB.<br><br><img width="975" height="578" alt="image" src="https://github.com/user-attachments/assets/cfc9b154-d94c-4325-97d5-83e42d78d0ef" /><br><br>Finally, I will select the option to install a Operating System from a bootable ISO, selecting where I placed the ISO File for Windows server 2022.<br><br><img width="975" height="580" alt="image" src="https://github.com/user-attachments/assets/eeacbe01-b4a1-4335-b045-b6a2622b334b" /><br><br>Once this is done the virtual machine is created. Now we just need to start it up and follow the installer. |
| 2.2 | **Create Second Server Virtual Machine**: For the Second Server Virtual Machine, we are going to follow all of the same steps as the first but the name will be different. We are going to name this Second machine SRV02.<br><br><img width="975" height="579" alt="image" src="https://github.com/user-attachments/assets/e2f39057-28bc-438f-abc1-19fe1d12f95e" /><br><br>Now both Virtual Machines are created.<br><br><img width="975" height="577" alt="image" src="https://github.com/user-attachments/assets/09f1398e-d3e4-49ae-ab28-470c4f2bfa5f" /> |
| 2.3 | **Creating the Client Virtual Machines:** We will be repeating the same process for these machines as the Two Server machines. The names for these 2 Machines will be CLI01 and CLI02.<br><br> The only difference will be the ISO for the Operating system. The client machines will be usings windows 10 as their OS. <br><br> <img width="975" height="579" alt="image" src="https://github.com/user-attachments/assets/1ef43a5b-9106-4b23-8587-5bc3ef2366fa" /> <br><br> <img width="975" height="579" alt="image" src="https://github.com/user-attachments/assets/19786b3d-8292-4bad-ba3a-389f37f99bb4" /> <br><br> Once both Client machines are created we will be left with 4 New machines. 2 Servers and 2 Clients. <br><br> <img width="975" height="579" alt="image" src="https://github.com/user-attachments/assets/8bf0078d-417e-4500-bd74-1493a1f4f521" />|
| 3 | Install Operating Systems on Virtual Machines |
| 3.1 | **Installing Windows Server on DC01 and SRV02**: Start the DC01 and connect to it. Follow the installation prompts to install Windows Server. Once installed configure with appropriate settings(server name, IP address).<br><br> After clicking Install, ill need to select the version of Windows Server that I want. There are two versions to select from each with desktop experience and a server core version. I will be selecting the standard version with a Desktop experience.<br><br> Next I will select the Hard Drive(Partition) in which the OS will be installed.<br><br> After Selecting the Hard Drive, the installer will start the install. Installation time varies.<br><br> Once the Installation completes you will be prompted to create a password for the Administrator user, who will have full control.<br><br> Now I can log in with the credentials I provided recently.<br><br> Once logged in, the server manager will open. This will allow managing roles and features, changing the name or IP address, managing storage, etc.<br><br> Navigating to the Local Server section on the left hand side, I will change the Name and IP address. <br.<br. The Name will be a changed to DC01.<br><br> The static IP for DC01 will be 192.168.50.10 and the subnet mask will be 255.255.255.0. I will not need a default gateway due to this lab not needing any connection to the internet. The preferred DNS will be 127.0.0.1<br>br> For the changes to apply, it is necessary for the computer to be restarted.<br><br> I will proceed to do the same installation with the other server machine(SV02) which will have an IP address of 192.168.50.11, same subnet mask and the preferred DNS will be the IP of DC01 192.168.50.10. This is to ensure that the server machine is able to find the domain.
