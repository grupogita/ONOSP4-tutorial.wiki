As an alternative to the approach based on docker containers, and aiming at providing an environment where the developer has a more complete control of the elements forming the infraestructure (i.e. ONOS Controller, Mininet and stratum_bmv2 switches).

As first step, you must install a base Operating System. Although any linux distribution should work, or this tutorial we indicate ubuntu server 20.04, where we have tested all the commands and procedures. This Operating System installation, either physical or virtual machine, must have at least 30GB of free hard disk, 4GB of RAM memory and 2 CPU cores.

Note 1: If installing a virtual machine, it is recommended to create two network interfaces: A NAT interface for external communication and a host-only interface to access the instance for and interaction.

Note 2: If installing Ubuntu Server, keep in mind that it uses by default logical volumes for disk layout. The root filesystem is created in a logical volume called ubuntu-lv which despite the disk capacity is configured with a size of 14GB. In order to avoid issues associated to disk space exhaustion, it is recommended to configure at installation time this volume to use the maximum disk capacity.

Proceed with the usual installation procedure. You might consider to install OpenSSH server at installation time. No other packages are required.

### Supporting packets
In order to compile stratum_bmv2 and p4c, some Operating Systems are required. Using the corresponding software installation procedure of your particular distribution, make sure that the following packets are installed:

`docker.io docker-compose build-essential cmake flex bison autoconf automake libtool libgc-dev libfl-dev libgmp-dev libboost-dev libboost-iostreams-dev pkg-config`

Although this development environment is not intended to be based on docker images, there are two particular cases which at the time of writing this tutorial still rely on this approach. See below the further explanation.

### Installing protobuf
protobuf library is a prerequisite to build p4c. The followings steps are required to build protobuf from sources:

* Clone the repository

`git clone https://github.com/protocolbuffers/protobuf`

* Update the code:

`git submodule update --init --recursive`

* Configure the sources:

`mkdir build; cd build; cmake ..`

* Compile:

`make -j 2`

* Install the sources (By default, they will be installed at /usr/local prefix):

`sudo make install`

### Installing p4c
After installing protobuf, proceed to install the P4 compiler. This installation procedure is based on the indications contained in [p4c github repository.](https://github.com/p4lang/p4c).

* Clone the repository: 

`git clone https://github.com/p4lang/p4c`

* Update the code: 

`git submodule update --init --recursive`

* Compile:

`make -j 2`

* Install the sources (By default, they will be installed at /usr/local prefix):

`sudo make install`
