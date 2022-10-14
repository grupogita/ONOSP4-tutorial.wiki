As an alternative to the approach based on docker containers, and aiming at providing an environment where the developer has a more complete control of the elements forming the infraestructure (i.e. ONOS Controller, Mininet and stratum_bmv2 switches).

As first step, you must install a base Operating System. Although any linux distribution should work, or this tutorial we indicate ubuntu server 20.04, where we have tested all the commands and procedures. This Operating System installation, either physical or virtual machine, must have at least 30GB of free hard disk, 4GB of RAM memory and 2 CPU cores.

Note 1: If installing a virtual machine, it is recommended to create two network interfaces: A NAT interface for external communication and a host-only interface to access the instance for and interaction.

Note 2: If installing Ubuntu Server, keep in mind that it uses by default logical volumes for disk layout. The root filesystem is created in a logical volume called ubuntu-lv which despite the disk capacity is configured with a size of 14GB. In order to avoid issues associated to disk space exhaustion, it is recommended to configure at installation time this volume to use the maximum disk capacity.

Proceed with the usual installation procedure. You might consider to install OpenSSH server at installation time. No other packages are required.  