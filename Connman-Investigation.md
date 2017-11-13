## Connman Configuration 
*  How to make Connman only manages WiFi and Cellular, but does not for ethernet
   Exclude ethernet from technologies managed by connman by configuring /etc/connman/main.conf  
    > [General]          
    > NetworkInterfaceBlacklist=vmnet,vboxnet,virbr,ifb,docker,veth,eth      
    > PreferredTechnologies=wifi,cellular       

    vmnet,vboxnet, virbr, ifb, docker and veth are default interfaces that connman should not manage, so put them in blacklist.
    By default, it seems cellular is prefer technology for default route, but here we prefer to wifi.    

*   How to user static DNS with connman        
    Normally connman has a DNS proxy in itself, we can disable it by "-r" or "--nodnsproxy" when connmand is started. but it seems that connman could start it again when some interface is enabled (to be investigated). if connman proxy is enabled, it will always rewrite the /run/connman/resolv.conf to which a soft link /etc/resolv.conf will be made.There is one way for user to user static DNS by below steps.
    1. Connman uses systemd tmpfiles to overwrite /etc/resolv.conf, you can edit /usr/lib/tmpfiles.d/connman_resolvconf.conf to avoid /etc/resolv.conf be overwriten (remove +, on L+)
    2. remove /etc/resolv.conf if it is a symblink there and move your resolv.conf there
 
*   How connman get ip by DHCP

