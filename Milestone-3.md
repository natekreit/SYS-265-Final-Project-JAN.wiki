# RVTM
| Task                    | Description                                                           | Testing |
|-------------------------|-----------------------------------------------------------------------|---------|
| Docker Service Deployed | This test displays usage of docker services.                          | [Test Page](https://github.com/natekreit/SYS-265-Final-Project-JAN/wiki/Milestone-3#docker-service-deployed) |
| Ansible Services        | This test displays usage of ansible services.                         | [Test Page](https://github.com/natekreit/SYS-265-Final-Project-JAN/wiki/Milestone-3#ansible-services) |
| Ansible Users           | This test displays the usage of our ansible users.                    | [Test Page](https://github.com/natekreit/SYS-265-Final-Project-JAN/wiki/Milestone-3#ansible-users) |
| Group Policy            | This test displays our group policies.                                | [Test Page](https://github.com/natekreit/SYS-265-Final-Project-JAN/wiki/Milestone-3#group-policy) |

# Tests
## Docker Service Deployed
![image](https://github.com/user-attachments/assets/95e2bdbd-ac61-4675-a2a7-7fc1761e536e)
The screenshot above shows the successful running of Docker services by accessing the Nextcloud app that is running on Docker.

## Ansible Services
![image](https://github.com/user-attachments/assets/9075f4dc-d703-4eaa-88ec-14a9e04824a4) \
The screenshot above shows my apt_services.yml playbook which is an ansible playbook that once run using apt install in order to install firefox onto our docker machine. \
![image](https://github.com/user-attachments/assets/143bcf77-2a6f-4732-9276-08999121f7ca) \
This screenshot above shows our apt_services.yml playbook successfully running and installing firefox onto our docker machine. \
![image](https://github.com/user-attachments/assets/5b0e1e0d-4811-4748-821c-5fc9407d19a5) \
This screenshot shows proof that firefox did indeed get added onto Docker 

![image](https://github.com/user-attachments/assets/1bd97337-fda9-404f-b14e-7f92e6debea0) \
The screenshot above shows my yum_services.yml playbook which is an ansible playbook that once run using yum install in order to install firefox onto our util machine. \
![image](https://github.com/user-attachments/assets/de6cf1a8-87a0-49cc-acda-8e1f7420838d) \
This screenshot above shows our yum_services.yml playbook successfully running and installing firefox onto our util machine. \
![image](https://github.com/user-attachments/assets/45fb0fad-3e33-4fb5-b27e-05814cacfaac) \
This screenshot shows proof that firefox did indeed get added onto Util

## Ansible Users
![image](https://github.com/user-attachments/assets/5197c25e-5a35-40b4-bdb5-75d98eca3886)  
This screenshot above shows our first user creation playbook we created where it is creating sudo users for our Linux boxes. 
![image](https://github.com/user-attachments/assets/66016c47-09bd-49f7-b074-79369eaecc8a)  
We can see in the image above our management2 machine running our linux_user.yml file which ends up running successfully which properly creates a user on both DHCP0 and DHCP02 named ansible. 
![image](https://github.com/user-attachments/assets/5716b0b1-8928-471e-bb2c-18a77e7d89c1)  
![image](https://github.com/user-attachments/assets/baecdf7f-c7f9-4197-a6e1-3fada5b81fc3)  
These Images above show proof that a user named ansible has been properly created on each DHCP01 and DHCP02. 
![Passowrd](https://github.com/user-attachments/assets/d3ae9edf-a03c-4059-87cc-8ddba3c0d5a7)  
This screenshot above shows our second user creation ansible playbook where the playbook creates a domain user named ansible that any of the windows machines can connect to.
![image](https://github.com/user-attachments/assets/656bc126-0b72-4f40-b6fc-a38aa35624b3)  
We can see in the image above our management2 machine running our windows_user.yml file which ends up running successfully which properly creates a domain user on mgmt01-jan named ansible.
![image](https://github.com/user-attachments/assets/f287c177-99b9-4364-b935-6b7acc524833)  
The image above shows proof that a domain user name ansible was properly created. 

## Group Policy
### Remote Desktop
![image](https://github.com/user-attachments/assets/01d74c40-3360-4e37-abb9-295d1ce51eac)  
This displays that wks01 is able to remote desktop to wks02.

### DFS User Files
![image](https://github.com/user-attachments/assets/2511609a-0515-4d8b-883d-cf2cb084da75)  
The screenshot above displays that the user information being stored on the remote file share.
![image](https://github.com/user-attachments/assets/1e3b84a5-9ca5-4866-b353-fe6f2083f7f4)  
As you can see both users are in this shared system.

### Corporate wallpaper
![image](https://github.com/user-attachments/assets/0abdc503-3e0d-4296-9232-af8021c0625e)  
Above shows that the desktop wallpaper setting is enabled.  
![image](https://github.com/user-attachments/assets/e2ba41e1-1a0a-4019-8ee4-a7613b641585)  
You can see the wallpaper file being shared in the screenshot above.

# Network Diagram
![image](https://github.com/user-attachments/assets/781bcd46-607a-44b9-b5ad-fda5290db15d)


# Issues
## GPO Stuff
### Problem
We had trouble finding the right configuration for putting the user files on the file share.

### Solution
We had the right configurations but missed the right directory for file redirection.