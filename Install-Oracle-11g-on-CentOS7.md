# Install Oracle 11g on CentOS7


check swap memory

    ]$ sudo free 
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

edit swap config to enable swap  

    # Create and use swapfile on resource disk.
    ResourceDisk.EnableSwap=y

    # Size of the swapfile.
    ResourceDisk.SwapSizeMB=4096

restart waagent(Linux Agent) [Link to Document of Azure](https://docs.microsoft.com/ko-kr/azure/virtual-machines/extensions/update-linux-agent)

    ]$ sudo service waagent restart

check swap memory enabled
 
    ]$ sudo free
    total        used        free      shared  buff/cache   available
    Mem:        4028540      333788      216236       58324     3478516     3278492
    Swap:       4194300           0     4194300

or check swap memory enabled 

    ]$ sudo dmesg | grep swap
    [174022.619195] Adding 4194300k swap on /mnt/resource/swapfile.  Priority:-1 extents:9 across:4636668k FS