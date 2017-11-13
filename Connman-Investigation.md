## Connman Configuration 
*  How to make Connman only manages WiFi and Cellular, but does not for ethernet
   Exclude ethernet from technologies managed by connman by configuring /etc/connman/main.conf  
    > [General]          
    > NetworkInterfaceBlacklist=vmnet,vboxnet,virbr,ifb,docker,veth,eth      
    > PreferredTechnologies=wifi,cellular
2. 
