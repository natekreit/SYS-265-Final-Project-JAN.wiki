Welcome to the SYS-265-Final-Project-JAN wiki!  
Members of this project:  
[Jeffrey Hill](https://github.com/jeffreyhill8), 
[Alexander Reinsburrow](https://github.com/SlushierPuma7), 
[Nathan Kreit](https://github.com/natekreit)

# Milestones
* [Milestone 1](https://github.com/natekreit/SYS-265-Final-Project-JAN/wiki/Milestone-1)
* [Milestone 2](https://github.com/natekreit/SYS-265-Final-Project-JAN/wiki/Milestone-2)
* [Milestone 3](https://github.com/natekreit/SYS-265-Final-Project-JAN/wiki/Milestone-3)


# Network Documentation
| Connection      | IP address   | OS Version        | Usage                       | Local Users          | Domain Users  | Details |
|-----------------|--------------|-------------------|-----------------------------|----------------------|---------------|---------|
| WAN             | 10.0.17.50   | PFSense           |                             |                      |               |
| WAN Upstream    | 10.0.17.2    | PFSense           |                             |                      |               |
| fw01-jan  LAN   | 172.16.1.2   | PFSense           | Connection from LAN to WAN  | Admin                |               | [Link](https://github.com/natekreit/SYS-265-Final-Project-JAN/wiki/Machine-Configurations#fw01-jan) |
| wks01-jan       | 172.16.1.100 | Windows 10        | Workstation                 | jan-loc,             |               | [Link](https://github.com/natekreit/SYS-265-Final-Project-JAN/wiki/Machine-Configurations#wks01-jan) |
| wks02-jan       | 172.16.1.101 | Windows 10        | Workstation                 | jan-loc,             |               | [Link](https://github.com/natekreit/SYS-265-Final-Project-JAN/wiki/Machine-Configurations#wks02-jan) |
| ad01-jan        | 172.16.1.12  | Server 2019 Core  | Domain Controller           | Administrator        | jan-adm, jan  | [Link](https://github.com/natekreit/SYS-265-Final-Project-JAN/wiki/Machine-Configurations#ad01-jan) |
| ad02-jan        | 172.16.1.13  | Server 2019 Core  | Domain Controller           | Administrator        |               | [Link](https://github.com/natekreit/SYS-265-Final-Project-JAN/wiki/Machine-Configurations#ad02-jan) |
| mgmt01-jan      | 172.16.1.14  | Server 2019 GUI   | Active Directory Controller | jan-loc              |               | [Link](https://github.com/natekreit/SYS-265-Final-Project-JAN/wiki/Machine-Configurations#mgmt01-jan) |
| mgmt02-jan      | 172.16.1.16  | Ubuntu            | Controls ansible hosts      | jan, deployer        |               | [Link](https://github.com/natekreit/SYS-265-Final-Project-JAN/wiki/Machine-Configurations#mgmt02-jan) |
| docker01-jan    | 172.16.1.5   | Ubuntu            | Hosting Docker              | jan-loc              |               | [Link](https://github.com/natekreit/SYS-265-Final-Project-JAN/wiki/Machine-Configurations#docker01-jan) |
| dfs01-jan       | 172.17.1.102 | Server 2019 Core  | File System                 | Administrator        |               | [Link](https://github.com/natekreit/SYS-265-Final-Project-JAN/wiki/Machine-Configurations#dfs01-jan) |
| dfs02-jan       | 172.16.1.103 | Server 2019 Core  | File System                 | Administrator        |               | [Link](https://github.com/natekreit/SYS-265-Final-Project-JAN/wiki/Machine-Configurations#dhcp02-jan) |
| util01-jan      | 172.16.1.15  | Rocky 8           | Testing                     | root,                |               | [Link](https://github.com/natekreit/SYS-265-Final-Project-JAN/wiki/Machine-Configurations#util01-jan) |
| dhcp01-jan      | 172.16.1.10  | Rocky 8           | Dynamic Host Config Proto   | root, deployer       |               | [Link](https://github.com/natekreit/SYS-265-Final-Project-JAN/wiki/Machine-Configurations#dhcp01-jan)
| dhcp02-jan      | 172.16.1.11  | Rocky 8           | DHCP redundancy             | root, deployer       |               | [Link](https://github.com/natekreit/SYS-265-Final-Project-JAN/wiki/Machine-Configurations#dfs02-jan)


# RVTM
| Task                    | Description                                                           | Testing |
|-------------------------|-----------------------------------------------------------------------|---------|
| Routing Works          | This test ensures that all systems are connected and can communicate. | [Test Page](https://github.com/natekreit/SYS-265-Final-Project-JAN/wiki/Milestone-1#routing-works) |
| Domain Users Created   | This test displays our domain users.                                  | [Test Page](https://github.com/natekreit/SYS-265-Final-Project-JAN/wiki/Milestone-1#domain-users-created) |
| Domain Joined wks01-02 | This test displays both workstations domain joined.                   | [Test Page](https://github.com/natekreit/SYS-265-Final-Project-JAN/wiki/Milestone-1#domain-joined-wks01-02) |
| Redundant AD DS        | This test displays fault tolerance between the AD DS machines.        | [Test Page](https://github.com/natekreit/SYS-265-Final-Project-JAN/wiki/Milestone-1#redundant-ad-ds) |
| Redundant DHCP         | This test displays fault tolerance between the DHCP machines.         | [Test Page](https://github.com/natekreit/SYS-265-Final-Project-JAN/wiki/Milestone-2#redundant-dhcp) |
| Ansible Machines       | This test displays the ansible controller and nodes are configured.   | [Test Page](https://github.com/natekreit/SYS-265-Final-Project-JAN/wiki/Milestone-2#ansible-machines) |
| Domain Join Util       | This test displays Util on the domain.                                | [Test Page](https://github.com/natekreit/SYS-265-Final-Project-JAN/wiki/Milestone-2#domain-join-util) |
| Configured mgmt02      | This test displays the second management machines configuration.      | [Test Page](https://github.com/natekreit/SYS-265-Final-Project-JAN/wiki/Milestone-2#configured-mgmt02) |
| Docker Service Deployed | This test displays usage of docker services.                          | [Test Page](https://github.com/natekreit/SYS-265-Final-Project-JAN/wiki/Milestone-3#docker-service-deployed) |
| Ansible Services        | This test displays usage of ansible services.                         | [Test Page](https://github.com/natekreit/SYS-265-Final-Project-JAN/wiki/Milestone-3#ansible-services) |
| Ansible Users           | This test displays the usage of our ansible users.                    | [Test Page](https://github.com/natekreit/SYS-265-Final-Project-JAN/wiki/Milestone-3#ansible-users) |
| Group Policy            | This test displays our group policies.                                | [Test Page](https://github.com/natekreit/SYS-265-Final-Project-JAN/wiki/Milestone-3#group-policy) |


# Network Diagrams
## Finished Product
![image](https://github.com/user-attachments/assets/0cffe472-a8fa-43a3-bf96-946e30ffca67)

## Progression
* [Network Diagram 1](https://github.com/natekreit/SYS-265-Final-Project-JAN/wiki/Milestone-1#network-diagram)
* [Network Diagram 2](https://github.com/natekreit/SYS-265-Final-Project-JAN/wiki/Milestone-2#network-diagram)
* [Network Diagram 3](https://github.com/natekreit/SYS-265-Final-Project-JAN/wiki/Milestone-3#network-diagram)