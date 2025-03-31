# Tasks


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
Originaly, the local administrator was signed in on management where the server manager is, but by logging out and logging in as a domain admin, the domain controller can be added to the server manager. The error seemed to occur because of an authentication error because a local user was trying to add the domain controller.