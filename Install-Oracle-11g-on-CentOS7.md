# Install Oracle 11g on CentOS7


check swap memory

    ]$ sudo free 
    [sudo] password for fororacle:
    total        used        free      shared  buff/cache   available
    Mem:        4028540      372096      198280       58328     3458164     3239892
    Swap:             0           0           0

check swap config

    ]$ sudo cat /etc/waagent.conf | grep Resource
    ResourceDisk.Format=y
    ResourceDisk.Filesystem=ext4
    ResourceDisk.MountPoint=/mnt/resource
    ResourceDisk.EnableSwap=n
    ResourceDisk.SwapSizeMB=0
    ResourceDisk.MountOptions=None

    