# RVTM
| Task                   | Description                                                           | Testing |
|------------------------|-----------------------------------------------------------------------|---------|
| Redundant DHCP         | This test displays fault tolerance between the DHCP machines.         | [Test Page](https://github.com/natekreit/SYS-265-Final-Project-JAN/wiki/Milestone-2#redundant-dhcp) |
| Ansible Machines       | This test displays the ansible controller and nodes are configured.   | [Test Page](https://github.com/natekreit/SYS-265-Final-Project-JAN/wiki/Milestone-2#ansible-machines) |
| Domain Join Util       | This test displays Util on the domain.                                | [Test Page](https://github.com/natekreit/SYS-265-Final-Project-JAN/wiki/Milestone-2#domain-join-util) |
| Configured mgmt02      | This test displays the second management machines configuration.      | [Test Page](https://github.com/natekreit/SYS-265-Final-Project-JAN/wiki/Milestone-2#configured-mgmt02) |

# Tests
## Redundant DHCP
![image](https://github.com/user-attachments/assets/07730f31-0044-4810-91ff-d2b2a0759cf7)  
This test displays the primary DHCP machine being powered off and the secondary staying on. Then the IP configuration is released and renewed to refresh.

## Ansible Machines
![image](https://github.com/user-attachments/assets/5edeb87b-d349-4db9-b1eb-22fb100b8866)  
This screenshot displays our ansible controller pinging all desktops that were input into our inventory.txt file which is currently just the two ansible nodes, being dhcp01-jan and dhcp02-jab. This shows that both the ansible controller and nodes were both configured properly. 

## Domain Join Util
![image](https://github.com/user-attachments/assets/26a16ee9-4c0f-4d0e-b0ef-7216c1d4315f)  
The screenshot above displays the first sign in for the domain admin on the Util workstation. This proves it is domain joined.

## Configured mgmt02
![image](https://github.com/user-attachments/assets/f87a28c2-f9c3-44d0-b9ed-cc4f78dbfad4)
![image](https://github.com/user-attachments/assets/6750cefd-b5ba-4bf0-8179-f981d0b8e641)  
These screenshots above show that mgmt02 was properly configured through IP and domain and was able to have a passwordless SSH connection to both DHCP01-JAN and DCHP02-JAN which are both of our ansible nodes that we will be using. 

# Network Diagram
![image](https://github.com/user-attachments/assets/f5556243-2efc-4da6-aae8-30e12e4c3430)



# Issues
## Domain joining issues on Docker01 and revert
### Problem
When running the realm discover command to look for the domain, it didn't find it. In an attempt to fix it, the command "sudo ln -sf /run/systemd/resolve/resolv.conf /etc/resolv.conf" was run, and it broke the network configuration, which resulted in a revert to snapshot.
### Solution
After the revert was finished, the system was configured like done previously, this time though, NetworkManager, or nmtui, was installed and configured to work on docker01 which allowed for easy network configuration and domain joining.