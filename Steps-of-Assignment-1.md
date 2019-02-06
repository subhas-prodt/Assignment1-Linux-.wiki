## 1. Swap file for Ec2 Ubuntu 16.04
```
-> Use the dd command to create a swap file on the root file system, where "bs" is the block size and "count" is the number of blocks. In this example the swap file is 500 MB:

$ sudo dd if=/dev/zero of=/swapfile bs=500M count=1

-> Update the read and write permissions for the swap file: 

$ chmod 600 /swapfile

-> Set up a Linux swap area: 

$ mkswap /swapfile

-> Make the swap file available for immediate use by adding the swap file to swap space: 

$ swapon /swapfile

-> Verify that the procedure was successful: 

$ swapon -s

-> Enable the swap file at boot time by editing the /etc/fstab file:

$ vi /etc/fstab
$ /swapfile swap swap defaults 0 0
```

2. EBS volume attach to /app directory

$ mkfs -t xfs /dev/xvdf
$ mkdir /app
$ mount /dev/xvdf /app

To mount an attached volume automatically after reboot:

-> blkid = Use the blkid command to find the UUID of the device. 
-> Open the /etc/fstab file using any text editor and add

UUID=88ff448a-628d-4e14-a897-f3a3f180f7e8  /app  xfs  defaults,nofail  0  2

---------------------------------------------------------------------

Changing Hostname

$ hostnamectl set-hostname prodt.localdomain

Edit /etc/hosts file: 127.0.0.1 localhost prodt.localdomain

Reebot the server

