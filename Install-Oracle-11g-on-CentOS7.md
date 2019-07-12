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


check the required linux package [CentOS Package Check](https://webdir.tistory.com/104)

    rpm -qa

        ]$ sudo yum install libstdc++-devel.x86_64
        Loaded plugins: fastestmirror, langpacks
        Loading mirror speeds from cached hostfile
        Resolving Dependencies
        --> Running transaction check
        ---> Package libstdc++-devel.x86_64 0:4.8.5-36.el7_6.2 will be installed
        --> Processing Dependency: libstdc++(x86-64) = 4.8.5-36.el7_6.2 for package: libstdc++-devel-4.8.5-36.el7_6.2.x86_64
        --> Running transaction check
        ---> Package libstdc++.x86_64 0:4.8.5-28.el7_5.1 will be updated
        ---> Package libstdc++.x86_64 0:4.8.5-36.el7_6.2 will be an update
        --> Finished Dependency Resolution
        ....

        ]$ sudo yum install libaio-devel.x86_64
        Loaded plugins: fastestmirror, langpacks
        Loading mirror speeds from cached hostfile
        Resolving Dependencies
        --> Running transaction check
        ---> Package libaio-devel.x86_64 0:0.3.109-13.el7 will be installed
        --> Finished Dependency Resolution


        ]$ sudo yum install compat-libcap1.x86_64
        Loaded plugins: fastestmirror, langpacks
        Loading mirror speeds from cached hostfile
        Resolving Dependencies
        --> Running transaction check
        ---> Package compat-libcap1.x86_64 0:1.10-7.el7 will be installed
        --> Finished Dependency Resolution


        ]$ sudo yum install compat-libstdc++-33.x86_64
        Loaded plugins: fastestmirror, langpacks
        Loading mirror speeds from cached hostfile
        Resolving Dependencies
        --> Running transaction check
        ---> Package compat-libstdc++-33.x86_64 0:3.2.3-72.el7 will be installed
        --> Finished Dependency Resolution

        ]$ sudo yum install gcc.x86_64
        Loaded plugins: fastestmirror, langpacks
        Loading mirror speeds from cached hostfile
        Resolving Dependencies
        --> Running transaction check
        ---> Package gcc.x86_64 0:4.8.5-36.el7_6.2 will be installed
        --> Processing Dependency: libgomp = 4.8.5-36.el7_6.2 for package: gcc-4.8.5-36.el7_6.2.x86_64
        --> Processing Dependency: cpp = 4.8.5-36.el7_6.2 for package: gcc-4.8.5-36.el7_6.2.x86_64
        --> Processing Dependency: libgcc >= 4.8.5-36.el7_6.2 for package: gcc-4.8.5-36.el7_6.2.x86_64
        --> Processing Dependency: glibc-devel >= 2.2.90-12 for package: gcc-4.8.5-36.el7_6.2.x86_64
        --> Processing Dependency: libmpfr.so.4()(64bit) for package: gcc-4.8.5-36.el7_6.2.x86_64
        --> Processing Dependency: libmpc.so.3()(64bit) for package: gcc-4.8.5-36.el7_6.2.x86_64
        --> Running transaction check
        ---> Package cpp.x86_64 0:4.8.5-36.el7_6.2 will be installed
        ---> Package glibc-devel.x86_64 0:2.17-260.el7_6.6 will be installed
        --> Processing Dependency: glibc-headers = 2.17-260.el7_6.6 for package: glibc-devel-2.17-260.el7_6.6.x86_64
        --> Processing Dependency: glibc = 2.17-260.el7_6.6 for package: glibc-devel-2.17-260.el7_6.6.x86_64
        --> Processing Dependency: glibc-headers for package: glibc-devel-2.17-260.el7_6.6.x86_64
        ---> Package libgcc.x86_64 0:4.8.5-28.el7_5.1 will be updated
        ---> Package libgcc.x86_64 0:4.8.5-36.el7_6.2 will be an update
        ---> Package libgomp.x86_64 0:4.8.5-28.el7_5.1 will be updated
        ---> Package libgomp.x86_64 0:4.8.5-36.el7_6.2 will be an update
        ---> Package libmpc.x86_64 0:1.0.1-3.el7 will be installed
        ---> Package mpfr.x86_64 0:3.1.1-4.el7 will be installed
        --> Running transaction check
        ---> Package glibc.x86_64 0:2.17-222.el7 will be updated
        --> Processing Dependency: glibc = 2.17-222.el7 for package: glibc-common-2.17-222.el7.x86_64
        ---> Package glibc.x86_64 0:2.17-260.el7_6.6 will be an update
        ---> Package glibc-headers.x86_64 0:2.17-260.el7_6.6 will be installed
        --> Processing Dependency: kernel-headers >= 2.2.1 for package: glibc-headers-2.17-260.el7_6.6.x86_64
        --> Processing Dependency: kernel-headers for package: glibc-headers-2.17-260.el7_6.6.x86_64
        --> Running transaction check
        ---> Package glibc-common.x86_64 0:2.17-222.el7 will be updated
        ---> Package glibc-common.x86_64 0:2.17-260.el7_6.6 will be an update
        ---> Package kernel-headers.x86_64 0:3.10.0-957.21.3.el7 will be installed
        --> Finished Dependency Resolution

        ]$ sudo yum install gcc-c++.x86_64
        Loaded plugins: fastestmirror, langpacks
        Loading mirror speeds from cached hostfile
        Resolving Dependencies
        --> Running transaction check
        ---> Package gcc-c++.x86_64 0:4.8.5-36.el7_6.2 will be installed
        --> Finished Dependency Resolution


        ]$ sudo yum install ksh.x86_64
        Loaded plugins: fastestmirror, langpacks
        Loading mirror speeds from cached hostfile
        Resolving Dependencies
        --> Running transaction check
        ---> Package ksh.x86_64 0:20120801-139.el7 will be installed
        --> Finished Dependency Resolution

