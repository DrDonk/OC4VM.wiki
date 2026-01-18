# WIP

1. Get recoveryOS utility


2. Run recoveryOS and create a VMDK
```
dave@beryllium:~/vmware/build/recoveryOS/linux/amd64$ ./recoveryOS 

OC4VM recoveryOS Image Maker
============================
Version 1.0.0-e04f399
(c) David Parsons 2022-25

Create a recoveryOS virtual image
1. Catalina
2. Big Sur
3. Monterey
4. Ventura
5. Sonoma
6. Sequoia
7. Tahoe

0. Exit
Input menu number: 6
Downloading DMG...

Downloading 093-10615...
Saving http://oscdn.apple.com/content/downloads/52/42/093-10615/f1wx7fb81oy1x1l3d5kjfce2iurbhw9qbk/RecoveryImage/BaseSystem.chunklist to sequoia.chunklist...
0.0 MB downloaded...                                                          
Download complete!
Saving http://oscdn.apple.com/content/downloads/52/42/093-10615/f1wx7fb81oy1x1l3d5kjfce2iurbhw9qbk/RecoveryImage/BaseSystem.dmg to sequoia.dmg...
847.4/847.4 MB |==========================| 100.0% downloaded                 
Download complete!
Verifying image with chunklist...
Chunk 85 (7811435 bytes)                                                      
Image verification complete!

Convert the recoveryOS virtual image
1. VMware VMDK
2. QEMU QCOW2
3. Microsoft VHDX
4. Raw image
5. All

0. Exit
Input menu number: 1
Converting to vmdk:
    (100.00/100%)
Created vmdk disk: sequoia.vmdk

Done! Your recoveryOS image is ready.
```

Gives us these

sequoia.chunklist  sequoia.dmg  sequoia.vmdk

3. Copy the template 
![](assets/Screenshot-From-2026-01-17-12-51-50.png)

4. Open VM
![](assets/Screenshot-From-2026-01-17-13-02-36.png)

5. Change CPU count
![](assets/Screenshot-From-2026-01-17-13-02-52.png)
![](assets/Screenshot-From-2026-01-17-13-02-59.png)

6. Add ROS VMDK
![](assets/Screenshot-From-2026-01-17-13-07-05.png)
![](assets/Screenshot-From-2026-01-17-13-07-10.png)
![](assets/Screenshot-From-2026-01-17-13-07-17.png)
![](assets/Screenshot-From-2026-01-17-13-07-33.png)
![](assets/Screenshot-From-2026-01-17-13-07-39.png)
![](assets/Screenshot-From-2026-01-17-13-07-49.png)

7. Save VM






