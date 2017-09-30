Description: After install ubuntu 14.04.5 lts on vmware player, I installed open-vm-tools by the following commands,  

    sudo apt-get install open-vm-toolbox open-vm-tools-dev \
    open-vm-tools-desktop open-vm-tools-dkms
but there is no /mnt/hgfs. (I have permission issue to update vmware tools in vmware on windows. It might be some other issue)    
To fixed the issue. I search on the internet and get the [way](https://askubuntu.com/questions/580319/enabling-shared-folders-with-open-vm-tools) as below,  
    
    git clone https://github.com/rasa/vmware-tools-patches.git
    cd vmware-tools-patches
    ./patched-open-vm-tools.sh
    mkdir /mnt/hgfs
    sudo vmhgfs-fuse -o allow_other,umask=000,sync_read .host:/ /mnt/hgfs/
Put the last command at the last line of ~/.bashrc, to automatically mount share folder (which can be enabled in vmware playing vm setting) during the booting time.

