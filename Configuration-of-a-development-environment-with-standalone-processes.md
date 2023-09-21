**Note: As of September 21st 2023, this description of the setup of a virtual machine to support the development of this tutorial is deprecated and no longer supported. Use under your own risk.**

As an alternative to the approach based on docker containers, and aiming at providing an environment where the developer has a more complete control of the elements forming the infrastructure (i.e. ONOS Controller, Mininet and stratum_bmv2 switches), we present the following procedure to configure a development environment with the components installed within the base Operating System.

As first step, you must install a base Operating System. Although any linux distribution should work, for this tutorial we indicate Ubuntu Server 20.04, where we have tested all the commands and procedures indicated. This Operating System installation, either physical or virtual machine, must have at least 30GB of free hard disk, 4GB of RAM memory and 2 CPU cores.

Note 0: For convenience, you might want to download this [Virtual Machine Image](https://drive.google.com/file/d/1wLUGJE0Pj5AIxhE8H8WciocLXlQlU6EN/view?usp=sharing) which has all the components preinstalled. It is based on Ubuntu Server 20.04. Username is **p4** and password is **tutorial**. The virtual machine is equipped with two network interfaces. One is configured as NAT interface in order to provide Internet Connectivity. The second one is connected to the internal network of the virtualization software (In the case of VirtualBox, this is a host-only adapter), and it is configured to receive an IP address via DHCP. This interface is used for the management of the virtual machine. Please follow the particular procedures of your virtualization software for the deployment of the virtual machine on your particular environment.

Note 1: If installing a virtual machine, it is recommended to create two network interfaces: A NAT interface for external communication and a host-only interface to access the instance for management and interaction.

Note 2: If installing Ubuntu Server, keep in mind that it uses by default logical volumes for disk layout. The root filesystem is created in a logical volume called _ubuntu-lv_ which, regardless the disk capacity, is configured with a size of 14GB. In order to avoid issues associated to disk space exhaustion when installing and configuring components, it is recommended to configure at installation time this volume to use the maximum disk capacity.

Proceed with the usual installation procedure. You might consider to install OpenSSH server at installation time. No other packages are required at installation time.

### Supporting packets
In order to compile stratum_bmv2 and p4c, some Operating Systems packets are required. Using the corresponding software installation procedure of your particular distribution, make sure that the following packets are installed:

`docker.io docker-compose build-essential cmake flex bison autoconf automake libtool libgc-dev libfl-dev libgmp-dev libboost-dev libboost-iostreams-dev pkg-config mininet`

Although this development environment is not intended to be based on docker images, there are two particular cases which at the time of writing this tutorial still rely on this approach. See below the further explanation.

Note: The prompt indicates what privileges you require to execute the command. **$** means that the command may be executed as regular user. **#** means that the commands needs to be executed with root privileges.

### Installing protobuf
protobuf library is a prerequisite to build p4c. For this tutorial, we specifically validated the 3.18.1 version. Hence, this has to be taken into account when cloning the code from the git repository. The followings steps are required to build protobuf from source:

* Clone the repository

`$ git clone --depth=1 -b v3.18.1 https://github.com/google/protobuf.git`

* Update the code:

```
$ cd protobuf 
$ git submodule update --init --recursive
```

* Configure the sources:

```
$ ./autogen.sh 
$ ./configure
```

* Compile:

`$ make -j 2`

Note: the -j2 option indicates to make to proceed with two processes in parallel. This helps to accelerate the compilation process.

* Install the sources (By default, they will be installed at /usr/local prefix):

`# make install`


* Update the Operating System cache of libraries:

`# ldconfig -v`

### Installing p4c
After installing protobuf, proceed to install the P4 compiler. This installation procedure is based on the indications contained in [p4c github repository.](https://github.com/p4lang/p4c).

* Clone the repository: 

`$ git clone https://github.com/p4lang/p4c`

* Update the code: 

```
$ cd p4c
$ git submodule update --init --recursive`
```

* Configure the sources

``` 
$ mkdir build 
$ cd build 
$ cmake ..
```

* Compile:

`$ make -j 2`

* Install the sources (By default, they will be installed at /usr/local prefix):

`# make install`

### Installing stratum bmv2
After installing p4c, then the stratum bmv2 switch can be installed. The installation procedure is based on the instructions contained at the [Stratum repository](https://github.com/stratum/stratum). This procedure depends on a docker image. 

* Enroll your operating system user in the docker group:

`# usermod -aG docker $USER`

Note: $USER is an environment variable which contains the username of your current user. After performing this step, you need to log out and log in again. Keep in mind that if you execute the command directly as super user (e.g. you got the super user privileges by using su(1M)), you must replace $USER with the login of the non privileged user.

* Clone the git repository

`$ git clone https://github.com/stratum/stratum`

* Update the code: 

`$ git submodule update --init --recursive`

* Init and execute the development environment

```
$ cd stratum 
$ ./setup_dev_env.sh
```

This procedure inits a docker image where the compilation of stratum bmv2 is performed. Just wait for the completion of this step. When completing, you will be within the environment of the docker image where the compilation will be performed.

* Build the stratum bmv2 component

Stratum bmv2 uses the bazel framework.

`$ bazel build //stratum/hal/bin/bmv2:stratum_bmv2_deb`

After the building process finishes, a deb package is generated. Hence, you can either run the stratum_bmv2 switch within the docker image, or you can install it in the base Operating System. In this tutorial we follow the same approach.

When finished the installation, the .deb package should be copied onto a directory shared with the base Operating System

`$ cp -f /stratum/bazel-bin/stratum/hal/bin/bmv2/stratum_bmv2_deb.deb /stratum/`

The stratum directory is a directory of the base Operating System which is mounted within the docker image. Thus, it allows moving files between the docker image and the base Operating System.

After performing the copy, exit from the docker image and return to the base operating system. Then, proceed to install the deb package which was previously built.

```
# apt-get update 
# apt-get install -y --reinstall ./stratum_bmv2_deb.deb
```

After installing the deb package, you can try to run stratum_bmv2 switch to check whether it was successfully installed. Try the following command:

```
$ stratum_bmv2 \
    -chassis_config_file=/etc/stratum/chassis_config.pb.txt \
    -bmv2_log_level=debug
```

Some errors might appear related to the add of interfaces. However, if you see a line with the content: "Stratum external facing services are listening to 0.0.0.0:9339 ... " then it means that stratum_bmv2 switch was successfully installed

### Installing ONOS

The final step to complete the configuration of your development environment is installing ONOS. Proceed with the following steps:

* Create an Operating System user to configure the execution of ONOS with an unprivileged user:

`# adduser sdn --system --group`

* Install JAVA JDK 11

`# apt install openjdk-11-jdk`

* Define system wide environmental variables associated to Java (JDK_HOME and JRE_HOME)

```
# cat >> /etc/environment <<EOL
JAVA_HOME=/usr/lib/jvm/java-11-openjdk-amd64
JRE_HOME=/usr/lib/jvm/java-11-openjdk-amd64/jre
EOL
```

* Download the ONOS installer

At the time of writing this tutorial, the latest stable version is 2.7.0. To download this version, use the following command

```
# cd /opt 
# wget -t0 https://repo1.maven.org/maven2/org/onosproject/onos-releases/2.7.0/onos-2.7.0.tar.gz
```

* Unpack the sources, rename the directory to a more convenient name and fix the permissions

```
# tar xvf onos-2.7.0.tar.gz
# mv onos-2.7.0 onos; chown -R sdn onos
```

* Copy the init script of onos to the system location

`# cp /opt/onos/init/onos.initd /etc/init.d/onos`

* Copy the service configuration file of ONOS to the system location

`# cp /opt/onos/init/onos.service /etc/systemd/system/`

* Reload the system daemon and enable the onos service

```
# systemctl daemon-reload
# systemctl enable onos
```

* Create an options file for ONOS

```
# cat >> /opt/onos/options <<EOL
ONOS_USER=sdn
ONOS_APPS=
EOL
```

At this point, you can start ONOS and verify that the installation was correct.

`# systemctl start onos.service`

You can verify the onos log with the following command until you see a line containing the string "Started HttpServiceContext". 

` $ tail -f /opt/onos/log/karaf.log`

When ONOS starts, you can access its graphical user interface at the URL http://A.B.C.D:8181/onos/ui where A.B.C.D is the IP address of the machine (either physical or virtual) where you installed ONOS.

### Installing Maven

Apache Maven is a tool which allows the centralized management of Software Projects. The compilation and building of ONOS applications, which are written in Java, is done by using this tool. At the time of writing this tutorial, the latest version available is 3.8.6. Hence, this is the one that we will install. Nevertheless, look for the latest version, download it and install it.

* Download Maven and install at a convenient location

```
# cd /opt
# wget -t0 https://dlcdn.apache.org/maven/maven-3/3.8.6/binaries/apache-maven-3.8.6-bin.tar.gz
# tar xvfz apache-maven-3.8.6-bin.tar.gz
```

* Rename the installation directory to a more convenient name

```
# cd /opt
# mv apache-maven-3.8.6 maven
```

* Update the PATH environmental variable, either globally or for the current user

`# echo export "PATH=$PATH:/opt/maven/bin" >> /etc/environment"`

If you completed successfully these points, then your development environment where you will be able to integrate stratum_bmv2 p4-programmable switch with ONOS.

Then, you can go to the first exercise to get familiar with the development of P4 applications integrated with ONOS.