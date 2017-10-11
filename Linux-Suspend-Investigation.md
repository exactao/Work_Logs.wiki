## Install Qemu on Ubuntu Vmware 
    $ apt-get install kvm qemu libvirt-bin virtinst virt-manager virt-viewer 
## Get linux kernel source code

  search linux source version 
 
    $ apt-cache search linux-source      
  install the source ( to /usr/src by default)  

    $ apt-get install linux-source-3.0.0 

  get busybox from https://busybox.net/

  compile busybox and linux   [detial](http://blog.csdn.net/xueli1991/article/details/51658162)

    $ cd busybox-1.27.2
    $ make menuconfig
    $ make
    $ cd ../linux-source-3.13.0
    $ make menuconfig
    $ make  

 create cramfs as ramdisk by run below script

    #!/bin/sh
    KERNEL=$(pwd)
    BUSYBOX=$(find busybox* -maxdepth 0)
    LINUX=$(find linux* -maxdepth 0)

    #create filesystem
    cd $BUSYBOX/_install
    mkdir -pv proc sys dev etc etc/init.d
    cat << EOF > etc/init.d/rcS 
    #!/bin/sh
    mount -t proc none /proc
    mount -t sysfs none /sys
    /sbin/mdev -s
    EOF

    chmod 777 ./etc/init.d/rcS
    cd -

    #create cpio img
    cd $BUSYBOX/_install
    find . | cpio -o --format=newc > $KERNEL/rootfs.img
    cd -

    #create zip img
    cd $KERNEL
    gzip -c rootfs.img > rootfs.img.gz

run the qemu by the below script

    #!/bin/sh
    
    LINUX=$(find linux* -maxdepth 0)
    #launch qemu
    if [ $# = 0 ] ; then
        qemu-system-x86_64 -kernel $LINUX/arch/x86/boot/bzImage -initrd rootfs.img.gz -append "root=/dev/ram rdinit=sbin/init noapic"
    fi

    if [ "$1" = "s" ] ; then
        qemu-system-x86_64 -s -S -kernel $LINUX/arch/x86/boot/bzImage -initrd rootfs.img.gz -append "root=/dev/ram rdinit=sbin/init noapic console=ttyS0" -serial file:/tmp/serial.out
    fi

    
    








## Reference
  https://my.oschina.net/wenhaowu/blog/197985
  https://balau82.wordpress.com/2010/04/12/booting-linux-with-u-boot-on-qemu-arm/
  http://blog.csdn.net/xueli1991/article/details/51658162  
  https://www.linux.com/learn/wake-linux-rtc-alarm-clock