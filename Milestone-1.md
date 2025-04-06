# Recording
[Live Demo](https://drive.google.com/file/d/1mAgjdfCuHs85u9mIVoDTj9PrFanJkItf/view?usp=sharing)

# RVTM
| Task                   | Description                                                           | Testing |
|------------------------|-----------------------------------------------------------------------|---------|
| Routing Works          | This test ensures that all systems are connected and can communicate. | [Test Page](https://github.com/natekreit/SYS-265-Final-Project-JAN/wiki/Milestone-1#routing-works) |
| Domain Users Created   | This test displays our domain users.                                  | [Test Page](https://github.com/natekreit/SYS-265-Final-Project-JAN/wiki/Milestone-1#domain-users-created) |
| Domain Joined wks01-02 | This test displays both workstations domain joined.                   | [Test Page](https://github.com/natekreit/SYS-265-Final-Project-JAN/wiki/Milestone-1#domain-joined-wks01-02) |
| Redundant AD DS        | This test displays fault tolerance between the AD DS machines.        | [Test Page](https://github.com/natekreit/SYS-265-Final-Project-JAN/wiki/Milestone-1#redundant-ad-ds) |

# Tests
## Routing Works
![image](https://github.com/user-attachments/assets/ac56b98d-6d0c-4ace-b178-bf3fd7096184)  
The script above pings all the machines by hostname.  
![image](https://github.com/user-attachments/assets/3e3974b5-5ff4-4bb4-8c04-929b8b0c5ff4)  
The image above displays the output of the script on all machines.


## Domain Users Created
![{68F86FAE-E05A-4A69-B580-F4849D57852E}](https://github.com/user-attachments/assets/4e701e80-ac33-4284-88b7-a060304824c5) <br>
After adding ad01 to the server manager, right-click on ad01 and click active directory users and computers. right click on the users folder and add a new user.

## Domain Joined wks01 and wks02
### wks01
![image](https://github.com/user-attachments/assets/e45b1939-fd36-4a94-9aa9-f29e09d7818e)  
To view if wks01 is added to the domain open control panel > System and Security > System.

### wks02
![image](https://github.com/user-attachments/assets/c974ee4c-0839-4e76-92f1-30fbf2994833)  
To view if wks02 is added to the domain open control panel > System and Security > System.

### Setup
Add the workstations to DNS records. Change the workstations from workgroup to the domain. Restart workstations.


## Redundant AD DS
![image](https://github.com/user-attachments/assets/8be74813-9a55-4f3d-9241-c7134c869b0d)  
The screenshot above displays our redundant domain controller. This can be seen with the primary domain controller off and the secondary domain controller on. By using the "Resolve-DnsName [Hostname]" command you can see if the DNS service is working.


# Network Diagram
![image](https://github.com/user-attachments/assets/af2b118e-f55c-4b65-b6ab-e39dc7aebe9c)  
The diagram above is our setup after milestone 1.


# Issues
## Network Error
### Problem
WAN IP and Upstream Gateway IP.
### Solution
Switch the WAN and Upstream Gateway IP addresses.

## Kerberos Authentication Error
### Problem
The error occurred when trying to add the domain controller to the server manager.
### Solution
Originally, the local administrator was signed in on management where the server manager is, but by logging out and logging in as a domain admin, the domain controller can be added to the server manager. The error seemed to occur because of an authentication error caused by a local user trying to add the domain controller.

## DC1-2 redundancy
### Problem 1
AD02/DC2 can't be added to the domain.
### Solution 1
WAN, thats all I'm going to say... WAN.
### Problem 2
Redundancy was not working when the domain controller was turned off.
### Solution 2
Redundancy was working, the nslookup command does not look for the alternate DNS server. To prove redundancy we used the "Resolve-DnsName [Hostname]" command.