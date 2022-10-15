As an alternative to the approach based on docker containers, and aiming at providing an environment where the developer has a more complete control of the elements forming the infraestructure (i.e. ONOS Controller, Mininet and stratum_bmv2 switches).

As first step, you must install a base Operating System. Although any linux distribution should work, or this tutorial we indicate ubuntu server 20.04, where we have tested all the commands and procedures. This Operating System installation, either physical or virtual machine, must have at least 30GB of free hard disk, 4GB of RAM memory and 2 CPU cores.

Note 1: If installing a virtual machine, it is recommended to create two network interfaces: A NAT interface for external communication and a host-only interface to access the instance for and interaction.

Note 2: If installing Ubuntu Server, keep in mind that it uses by default logical volumes for disk layout. The root filesystem is created in a logical volume called ubuntu-lv which despite the disk capacity is configured with a size of 14GB. In order to avoid issues associated to disk space exhaustion, it is recommended to configure at installation time this volume to use the maximum disk capacity.

Proceed with the usual installation procedure. You might consider to install OpenSSH server at installation time. No other packages are required.

### Supporting packets
In order to compile stratum_bmv2 and p4c, some Operating Systems are required. Using the corresponding software installation procedure of your particular distribution, make sure that the following packets are installed:

`docker.io docker-compose build-essential cmake flex bison autoconf automake libtool libgc-dev libfl-dev libgmp-dev libboost-dev libboost-iostreams-dev pkg-config`

Although this development environment is not intended to be based on docker images, there are two particular cases which at the time of writing this tutorial still rely on this approach. See below the further explanation.

Note: The prompt indicates what privileges you require to execute the comand. **$** means that the command may be executed as regular user. **#** means that the commands needs to be executed with root privileges.

### Installing protobuf
protobuf library is a prerequisite to build p4c. For this tutorial, we specifically validated the 3.18.1 version. Hence, this has to be taken into account when checking the code.The followings steps are required to build protobuf from sources:

* Clone the repository

`$ git clone --depth=1 -b v3.18.1 https://github.com/google/protobuf.git`

* Update the code:

`$ cd protobuf; git submodule update --init --recursive`

* Configure the sources:

`$ ./autogen.sh; ./configure`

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

`$ git submodule update --init --recursive`

* Compile:

`$ make -j 2`

* Install the sources (By default, they will be installed at /usr/local prefix):

`# make install`

### Installing stratum bmv2
After installing p4c, then the stratum bmv2 switch can be installed. The installation procedure is based on the instructions contained at the [Stratum repository](https://github.com/stratum/stratum of stratum depends on a docker image). 

* Enroll your operating system user in the docker group

`# usermod -aG docker $USER`

Note: $USER is an environment variable which contains the username of your current user. After performing this step, you need to log out and log in again.

* Init and execute the development environment

`$ cd stratum; ./setup_dev_env.sh`

This procedure inits a docker image where the compilation of stratum bmv2 is performed. Just wait for the completion of this step. When completing, you will be within the environment of the docker image where the compilation will be performed.

* Build the stratum bmv2 component

Stratum bmv2 uses the bazel framework.

`$ bazel build //stratum/hal/bin/bmv2:stratum_bmv2_deb`

After the building process finishes, a deb package is generated. Hence, you can either run the stratum_bmv2 switch within the docker image, or you can install it in the base Operating System. In this tutorial we follow the same approach.

When finished the installation, the .deb package should be copied onto a directory shared with the base Operating System

`$ cp -f /stratum/bazel-bin/stratum/hal/bin/bmv2/stratum_bmv2_deb.deb /stratum/`

`# apt-get update `
`# apt-get install -y --reinstall ./stratum_bmv2_deb.deb`

`$ stratum_bmv2 \
    -chassis_config_file=/etc/stratum/chassis_config.pb.txt \
    -bmv2_log_level=debug
`

The second command, which may be executed as regular user, is useful as a quick check to confirm the installation went well.
