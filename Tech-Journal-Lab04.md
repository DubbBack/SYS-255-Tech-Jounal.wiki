A dhcp item called DHCP DECLINE is a dhcp response sent because the client IP request failed, when this happens the packet will show the ip requested but it won't be implemented or active. Another item is DHCP RELEASE this is sent from a client to the server on request of a IP address release in the RELEASE packet it will have the old client ip but no new one. Finally an item called DHCP INFORM lets the client request the other configuration parameters once it already has a IP, stuff like the gateway address and the dns address. 
How to establish ssh connection to dhcp01-colin via PuTTY:
Downloading PuTTY to Rocky Linux VM (ad01)- 
~ on ad01 open a internet browser and go to https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html 
~ Install putty-64bit-0.76-installer.msi
Opening ssh connection:
~ Open PuTTY Configuration
~ Host name: dhcp01-colin 
~ port 22
~ ssh
~ open
~ login

