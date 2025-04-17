# RVTM
| Task                    | Description                                                           | Testing |
|-------------------------|-----------------------------------------------------------------------|---------|
| Docker Service Deployed | This test displays usage of docker services.                          | [Test Page](https://github.com/natekreit/SYS-265-Final-Project-JAN/wiki/Milestone-3#docker-service-deployed) |
| Ansible Services        | This test displays usage of ansible services.                         | [Test Page](https://github.com/natekreit/SYS-265-Final-Project-JAN/wiki/Milestone-3#ansible-services) |
| Ansible Users           | This test displays the usage of our ansible users.                    | [Test Page](https://github.com/natekreit/SYS-265-Final-Project-JAN/wiki/Milestone-3#ansible-users) |
| Group Policy            | This test displays our group policies.                                | [Test Page](https://github.com/natekreit/SYS-265-Final-Project-JAN/wiki/Milestone-3#group-policy) |

# Tests
## Docker Service Deployed
![{CD6C1A2F-ED11-49E4-B44B-F1605133C1F7}](https://github.com/user-attachments/assets/b8eae502-9197-4c5e-9d88-a4bae3c49fd7)

## Ansible Services

## Ansible Users
![image](https://github.com/user-attachments/assets/5197c25e-5a35-40b4-bdb5-75d98eca3886)
This screenshot above shows our first user creation playbook we created where it is creating sudo users for our Linux boxes. 
![image](https://github.com/user-attachments/assets/66016c47-09bd-49f7-b074-79369eaecc8a)
We can see in the image above our management2 machine running our linux_user.yml file which ends up running successfully which properly creates a user on both DHCP0 and DHCP02 named ansible. 
![image](https://github.com/user-attachments/assets/5716b0b1-8928-471e-bb2c-18a77e7d89c1)
![image](https://github.com/user-attachments/assets/baecdf7f-c7f9-4197-a6e1-3fada5b81fc3)
These Images above show proof that a user named ansible has been properly created on each DHCP01 and DHCP02. 

## Group Policy
### Remote Desktop
![image](https://github.com/user-attachments/assets/01d74c40-3360-4e37-abb9-295d1ce51eac)  
This displays that wks01 is able to remote desktop to wks02.

### DFS


### Corporate wallpaper
![image](https://github.com/user-attachments/assets/0abdc503-3e0d-4296-9232-af8021c0625e)  
Above shows that the desktop wallpaper setting is enabled.  
![image](https://github.com/user-attachments/assets/e2ba41e1-1a0a-4019-8ee4-a7613b641585)  
You can see the wallpaper file being shared in the screenshot above.

# Network Diagram
![image](https://github.com/user-attachments/assets/781bcd46-607a-44b9-b5ad-fda5290db15d)


# Issues