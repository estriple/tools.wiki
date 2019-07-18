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


check the required linux package [CentOS Package Check](https://webdir.tistory.com/104), [required package](https://puttico.tistory.com/119?category=601216)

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
       
	]$ sudo yum -y install unixODBC
	[sudo] password for fororacle:
	Loaded plugins: fastestmirror, langpacks
	Loading mirror speeds from cached hostfile
	Resolving Dependencies
	--> Running transaction check
	---> Package unixODBC.x86_64 0:2.3.1-11.el7 will be installed
	--> Processing Dependency: libltdl.so.7()(64bit) for package: unixODBC-2.3.1-11.el7.x86_64
	--> Running transaction check
	---> Package libtool-ltdl.x86_64 0:2.4.2-22.el7_3 will be installed
	--> Finished Dependency Resolution

	]$ sudo yum -y install unixODBC-devel
	Loaded plugins: fastestmirror, langpacks
	Loading mirror speeds from cached hostfile
	Resolving Dependencies
	--> Running transaction check
	---> Package unixODBC-devel.x86_64 0:2.3.1-11.el7 will be installed
	--> Finished Dependency Resolution

	]$ sudo yum -y install binutils
	[sudo] password for fororacle:
	Loaded plugins: fastestmirror, langpacks
	Loading mirror speeds from cached hostfile
	Resolving Dependencies
	--> Running transaction check
	---> Package binutils.x86_64 0:2.27-28.base.el7_5.1 will be updated
	---> Package binutils.x86_64 0:2.27-34.base.el7 will be an update
	--> Finished Dependency Resolution


make linux user for install 

    ]$ sudo groupadd oinstall
    ]$ sudo groupadd dba
    ]$ sudo useradd -g oinstall -G dba oracle


    ]$ sudo vi /etc/sysctl.conf
    # sysctl settings are defined through files in
    # /usr/lib/sysctl.d/, /run/sysctl.d/, and /etc/sysctl.d/.

    ]$ sudo vi /etc/sysctl.d/99-sysctl.conf

    ]$ sudo cp  /etc/sysctl.d/99-sysctl.conf sysctl.conf

    ]$ sudo vi /etc/sysctl.d/sysctl.conf

        # sysctl settings are defined through files in
        # /usr/lib/sysctl.d/, /run/sysctl.d/, and /etc/sysctl.d/.
        #
        # Vendors settings live in /usr/lib/sysctl.d/.
        # To override a whole file, create a new file with the same in
        # /etc/sysctl.d/ and put new settings there. To override
        # only specific settings, add a file with a lexically later
        # name in /etc/sysctl.d/ and put new settings there.
        #
        # For more information, see sysctl.conf(5) and sysctl.d(5).
        kernel.shmall = 2097152
        kernel.shmmax = 536870912
        kernel.shmmni = 4096
        fs.aio-max-nr = 1048576
        fs.file-max = 6815744
        kernel.sem = 250 32000 100 128
        net.ipv4.ip_local_port_range = 9000 65500
        net.core.rmem_default = 262144
        net.core.rmem_max = 4194304
        net.core.wmem_default = 262144

    ]$ sudo sysctl -p




    [root@OTS ~]# vi /etc/security/limits.conf

    oracle  soft    nproc   2047
    oracle  hard    nproc   16384
    oracle  soft    nofile  1024
    oracle  hard    nofile  65536


    [root@OTS ~]# vi /etc/pam.d/login
    session required pam_limits.so


    ]$ sudo vi /etc/hosts
    # 추가
    52.183.0.149 TestForOracleInstall

    ]$ su - oracle

    [oracle@ ~]$ vi .bash_profile

    export ORACLE_BASE=/app/oracle
    export ORACLE_HOME=$ORACLE_BASE/product/11.2.0/db_1
    export ORACLE_SID=xe
    export ORACLE_TERM=xterm
    export PATH=/usr/sbin:$PATH
    export PATH=$PATH:$ORACLE_HOME/bin
    export LD_LIBRARY_PATH=$ORACLE_HOME/lib:/lib:/usr/lib:/usr/local/lib
    export CLASSPATH=$ORACLE_HOME/JRE:$ORACLE_HOME/jlib:$ORACLE_HOME/rdbms/jlib

    [oracle@ ~]$ source .bash_profile

    [oracle@ ~]$ exit

    ]$ sudo mkdir -p /app/oracle/product/11.2.0/db_1
    ]$ sudo chown -R oracle:oinstall /app
    ]$ sudo chmod -R 775 /app

    ]$ sudo mv ./database /app/oracle/
    ]$ sudo chown -R  oracle:oinstall ./database


    [oracle@ ~]$ cd /app/oracle/database/response

    [oracle@ ~]$ vi db_install.rsp


    [oracle@OTS ~]$ vi db_install.rsp

    Line 29 oracle.install.option=INSTALL_DB_SWONLY
    Line 42 UNIX_GROUP_NAME=oinstall
    Line 49 INVENTORY_LOCATION=app/oraInventory
    Line 78 SELECTED_LANGUAGES=en,ko
    Line 83 ORACLE_HOME=app/oracle/product/11.2.0/db_1
    Line 88 ORACLE_BASE=app/oracle
    Line 99 oracle.install.db.InstallEdition=EE
    Line 142 oracle.install.db.DBA_GROUP=dba
    Line 147 oracle.install.db.OPER_GROUP=oper
    Line 385 DECLINE_SECURITY_UPDATES=true

Install Oracle Product 

    [oracle@ ~]$ ./runInstaller -silent -ignorePrereq -responseFile /app/oracle/database/response/db_install.rsp

[참고링크](https://leegaworld.tistory.com/?page=3)




	]$ cd product/11.2.0/db_1/
	]$ sudo ./root.sh

	~]$ sqlplus /nolog
	SQL> conn sys/ as sysdba
	Enter password:password

    ~]$ mkdir /app/oracle/admin/orcl/adump





	CREATE DATABASE xe
	controlfile reuse   
	datafile '/app/oracle/oradata/xe/system01.dbf' size 300m reuse  
	autoextend on next 10m maxsize 1024m extent management local  sysaux   
	datafile '/app/oracle/oradata/xe/sysaux01.dbf' size 120m reuse
	autoextend on next 10m maxsize 1024m
	default temporary tablespace temp 
	tempfile '/app/oracle/oradata/xe/temp01.dbf' size 50m reuse
	undo tablespace undotbs1 
	datafile '/app/oracle/oradata/xe/undotbs01.dbf' size 200m reuse
	autoextend on next 10m maxsize 1024m
	character set WE8ISO8859P1 
	national character set AL16UTF16 
	logfile 
	group 1 ('/app/oracle/oradata/xe/redolog01.log') size 10m reuse,
	group 2 ('/app/oracle/oradata/xe/redolog02.log') size 10m reuse
	user sys identified by password       
	user system identified by password;    



    ALTER DATABASE DATAFILE '/app/oracle/oradata/xe/system01.dbf' RESIZE 900M; 
    ALTER DATABASE DATAFILE '/app/oracle/oradata/xe/system01.dbf' AUTOEXTEND ON MAXSIZE UNLIMITED; 
    cpexuser/cpublic12#$


    exp userid=sysdba/cpublic12#$@xe file='E:\backup\db_backup\full_201907151131.dmp' full=y

    imp userid=system/cpublic12#$@xe file='./full_201907151131.dmp' full=y



    vi /app/oracle/product/11.2.0/db_1/network/admin/listener.ora
    SUBSCRIBE_FOR_NODE_DOWN_EVENT_<listener.ora>=OFF  추가



    ~]$ sudo vi /etc/hosts
    ~]$ sudo systemctl restart systemd-hostnamed
    ~]$ sudo hostnamectl status