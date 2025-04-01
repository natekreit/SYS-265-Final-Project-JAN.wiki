# RVTM
| Task                   | Description                                                           | Testing |
|------------------------|-----------------------------------------------------------------------|---------|
| Routing Works          | This test ensures that all systems are connected and can communicate. | [Test Page](https://github.com/natekreit/SYS-265-Final-Project-JAN/wiki/Milestone-1#routing-works) |
| Domain Users Created   | This test displays our domain users.                                  | [Test Page](https://github.com/natekreit/SYS-265-Final-Project-JAN/wiki/Milestone-1#domain-users-created) |
| Domain Joined wks01-02 | This test displays both workstations domain joined.                   | [Test Page](https://github.com/natekreit/SYS-265-Final-Project-JAN/wiki/Milestone-1#domain-joined-wks01-02) |
| Redundant AD DS        | This test displays fault tolerance between the AD DS machines.        | [Test Page](https://github.com/natekreit/SYS-265-Final-Project-JAN/wiki/Milestone-1#redundant-ad-ds) |

# Tests
## Routing Works

## Domain Users Created

## Domain Joined wks01-02

## Redundant AD DS


# Network Diagram
![image](https://github.com/user-attachments/assets/13920cfa-8646-43c0-a144-9f4d402ea2b3)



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