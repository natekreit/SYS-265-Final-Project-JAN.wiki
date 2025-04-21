# fw01-jan
## Usage
This is the firewall in our network. It is the default gateway that connects us out past our LAN.

## Network Configuration
![image](https://github.com/user-attachments/assets/e3219bc2-e8fd-48e1-9283-8e7c0fbe3256)  
The LAN of our network is 172.16.1.2. The WAN of our network is 10.0.17.50 and the upstream gateway is 10.0.17.2.


# ad01-jan
## Usage
The Domain Controller 1 machine is used to keep track of the machines on the domain and use DNS.

## Configuration File
![image](https://github.com/user-attachments/assets/b553c391-7311-4abc-b0a9-d3ef2034122c)  
The IP address used for this machine is 172.16.1.12 and the domain is jan.local.

## Server Roles
![image](https://github.com/user-attachments/assets/819dc52e-6020-4702-84e5-e5dc66048558)  
This server had AD, DNS, and file share services installed on it.


# ad02-jan
## Usage
This is the second Domain Controller and it does the same thing as the first one making them redundant.

## Configuration file
![image](https://github.com/user-attachments/assets/7def9104-83a5-4cae-a4d1-8a625794e8b2)  
The IP address used for this machine is 172.16.1.13 and the domain is jan.local.

## Server Roles
![image](https://github.com/user-attachments/assets/6012b7bd-e4b7-426b-b5d3-fb94cd541fb8)  
This server has the same roles as the other domain controller (ad01-jan).


# mgmt01-jan
## Usage
This machine is our Active Directory controller for our servers.

## Network Configuration
![image](https://github.com/user-attachments/assets/2af66227-b3d8-4f96-ac5f-8c17d764d139)  
This machine uses the above network configuration.

## Server Roles
![image](https://github.com/user-attachments/assets/f6bf6d74-6c6a-4015-921a-55efa7035555)  
This server has file share services and IIS installed.


# mgmt02-jan
## Usage
This management machine is used to control our ansible nodes dhcp1 and dhcp2.

## Network Configuration
![image](https://github.com/user-attachments/assets/be4fe623-55fa-43a5-8eeb-b1373e1e7f27)  
This management server has the same configuration as the last one but it has a different file and IP address. The IP address of this machine is 172.16.1.16.


# wks01-jan
## Usage
This machine is one of our workstations for users to do work on and for us to test Group Policies on.

## Network Configuration
![image](https://github.com/user-attachments/assets/70f70999-93cb-432f-80d8-eb1796f0c40c)  
This workstation is configured completely by DHCP. The DHCP configuration can be seen below.  
![image](https://github.com/user-attachments/assets/ff5f39e7-49bd-446c-b765-e6aa619d7c16)


# wks02-jan
## Usage
This is another workstation just like the one above. It is and functions the same as the one above.

## Network Configuration
![image](https://github.com/user-attachments/assets/70f70999-93cb-432f-80d8-eb1796f0c40c)  
This workstation is configured completely by DHCP. The DHCP configuration can be seen below.  
![image](https://github.com/user-attachments/assets/ff5f39e7-49bd-446c-b765-e6aa619d7c16)


# dhcp01-jan
## Usage
This machine has two functions, one being that is gives workstations on the domain network addresses. The second is that it's an ansible node for the management 2 controller.  
![image](https://github.com/user-attachments/assets/0a9f5db4-e469-40c9-a0a1-3dcfdf4f4374)  
Above you can see the configuration for any machine using DHCP from this machine.

## Network Configuration
![image](https://github.com/user-attachments/assets/27713314-e7f0-4c35-bec0-069c0b37a2c2)  
As you can see above the IP address for this machine is 172.16.1.10.


# dhcp02-jan
## Usage
This machine has two functions, one being that is gives workstations on the domain network addresses. The second is that it's an ansible node for the management 2 controller.  
![image](https://github.com/user-attachments/assets/3ca14d4e-4bc7-4280-a3db-f4c37f1d5443)  
Above you can see the configuration for any machine using DHCP from this machine.

## Network Configuration
![image](https://github.com/user-attachments/assets/a4fd82e0-9306-4f9c-83d8-5ed702323460)  
As you can see above the IP address for this machine is 172.16.1.11.


# dfs01-jan
## Usage
This machine is used for the file share on the domain. Users files are stored on this machine.

## Network Configuration
![image](https://github.com/user-attachments/assets/b70b03b3-d2cc-404a-9da5-1ac57096b494)  
As you can see above the IP address for this machine is 172.16.1.102 and was configured via DHCP.

## Server Roles
![image](https://github.com/user-attachments/assets/1f706d5d-9718-4807-9b0f-5bcc47481aee)  
This server has different file share services in use.


# dfs02-jan
## Usage
This is a redundant machine for the other DFS machine. It does the same exact thing but is a backup in case the other fails.

## Network Configuration
![image](https://github.com/user-attachments/assets/d27b5efa-6cd8-4573-a337-b8e30fb65f85)  
As you can see above the IP address for this machine is 172.16.1.103 and was configured via DHCP.

## Server Roles
![image](https://github.com/user-attachments/assets/a5c3c9ad-afe8-4a92-a774-904520260577)  
This server has the same services as the last DFS server (dfs01-jan).


# util01-jan
## Usage
This machine is used for ansible testing because it is a linux machine.

## Network Configuration
![image](https://github.com/user-attachments/assets/9ad680da-efd9-4c58-8519-da290293eae3)  
As you can see above the IP address for this machine is 172.16.1.15.


# docker01-jan
## Usage
This machine is used to deploy our docker projects.

## Network Configuration
![image](https://github.com/user-attachments/assets/eb979b39-260c-4783-92de-ee3f255467f9)  
As you can see above the IP address for this machine is 172.16.1.5.