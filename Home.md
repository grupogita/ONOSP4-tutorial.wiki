Welcome to the ONOSP4-tutorial wiki!

[GITA Lab)](https://gita.udea.edu.co/) from [Universidad de Antioquia](http://www.udea.edu.co) presents the process of deploying a test environment to execute different tutorial exercises aiming at the familiarization and understanding of the [P4 programming](http://www.p4.org) environment. In this process, we integrate mininet as network simulation platform, a software switch programmable via P4 and the ONOS SDN Controller. 

We provide a set of exercises which will contribute to the reader to become familiar with the basic elements of P4-programmable switches, their architecture, and the process of implementing basic operations leveraging these devices.

* [Configuration and deployment of the test environment](https://github.com/grupogita/ONOSP4-tutorial/wiki/ONOS-and-P4:-TUTORIAL)
* [Docker dependencies](https://github.com/grupogita/ONOSP4-tutorial/wiki/Docker-dependencies)

In addition to this setup which follows a line similar to the one used in other tutorials, with an environment based on docker containers, we also provide a guide for the full configuration of an environment with mininet and stratum_bmv2 switch running as operating system processes and integrated with ONOS

* [Configuration of a development environment with standalone processes](https://github.com/grupogita/ONOSP4-tutorial/wiki/Configuration-of-a-development-environment-with-standalone-processes)

### Exercises (Basic environment)
We have developed a set of exercises which allow to get familiar with P4 programming environment. Keep in touch for new challenges and exercises

  * [Exercise 1: First approach to the P4 development process](https://github.com/grupogita/ONOSP4-tutorial/wiki/Exercise-1:-First-approach-to-the-P4-development-process)
  * [Exercise 2: A Switch with a built in ARP responder](https://github.com/grupogita/ONOSP4-tutorial/wiki/Exercise-2:-A-Switch-with-a-built-in-ARP-responder)
* [Exercise 3: Timestamp management](https://github.com/grupogita/ONOSP4-tutorial/wiki/Exercise-3:-Timestamp-management)
* [Exercise 4: VLAN management](https://github.com/grupogita/ONOSP4-tutorial/wiki/Exercise-4:-VLAN-management)

### Exercises (Advanced environment)

Considering our alternate environment, we have created also a set of advanced exercises where it is expected that you make more steps, including the programming of ONOS applications in addition to the P4 programming itself.

* [Exercise 2.1: A Switch with autonomous ARP responder](https://github.com/grupogita/ONOSP4-tutorial/blob/main/Exercise-2.1/readme.md)
* [Exercise 2.2: A Switch capable to filter unexpected TCP packets](https://github.com/grupogita/ONOSP4-tutorial/wiki/Exercise-2.2:-A-switch-filtering-unexpected-TCP-Packets)
* [Exercise 3.1: Timestamp management in order to calculate Round-Trip Time (RTT)](https://github.com/grupogita/ONOSP4-tutorial/wiki/Exercise-3.1:-Timestamp-management-in-order-to-calculate-Round-Trip-Time-(RTT))

### Credits
Some parts of this tutorial are based on ideas contained in the [NG-SDN Tutorial](https://github.com/opennetworkinglab/ngsdn-tutorial)

This work has been developed by several members of GITA Lab:

* Santiago Taborda (santiago.tabordae@udea.edu.co)
* Natalia Pérez (natalia.perezp@udea.edu.co)
* Jaime Vergara (jalberto.vergara@udea.edu.co)
* Christian Garzón (christianc.garzon@udea.edu.co)
* Sergio Gutiérrez (sergio.gutierrezb@udea.edu.co)