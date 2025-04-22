## Usage
This is a redundant machine for the other DFS machine. It does the same exact thing but is a backup in case the other fails.

## Network Configuration
![image](https://github.com/user-attachments/assets/d27b5efa-6cd8-4573-a337-b8e30fb65f85)  
As you can see above the IP address for this machine is 172.16.1.103 and was configured via DHCP. The hostname for this machine is dfs02-jan and it is on the jan.local domain.

## Server Roles
![image](https://github.com/user-attachments/assets/a5c3c9ad-afe8-4a92-a774-904520260577)  
This server has the same services as the last DFS server (dfs01-jan).

### In Use
![image](https://github.com/user-attachments/assets/a8be2aa1-92a7-4d0d-9d73-e954f9c94197)  
The screenshot above displayed the dfs02-jan file share. As you can see the dfs01 and dfs02 are redundant sharing the same files.