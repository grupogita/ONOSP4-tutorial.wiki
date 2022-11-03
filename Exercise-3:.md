In this exercise, you will configure a mininet topology formed by two hosts and two software switches programmable with P4. The goal of this exercise is to evidence frame processing times through timestamps and identify how much the network parameters defined from the mininet topology affect the Round-trip time (RTT). In this case, you will make your switches capable of calculating time metrics through the P4 program.

Round-Trip Time (RTT) is the time required for a packet to travel from a specific device to another device besides the time back to the originating device[1]. It is frequently used as a metric for network performance assessment[2]. Although in the following image RTT is represented by hosts, it should be clear that it can be applied to any device in the network as long as it can send and receive information (i.e. packets or frames).

<p align="center">
  <img src="https://github.com/grupogita/ONOSP4-tutorial/blob/main/wiki-images/Excercise3_RTT.png" />
</p>

You will have to modify the following files in this exercise:
* Topo.py located on the path ONOSP4-tutorial/mininet/topo.py
* main.p4 located on the path ONOSP4-tutorial/p4src/main.p4
* flows file located on the path ONOSP4-tutorial/p4src/flows

### Topology and Mininet

The exercise requires the creation of three links between two devices (H1 - H2) and two switches (SW1 - SW2). The following diagram shows the resulting topology:

<p align="center">
  <img src="https://github.com/grupogita/ONOSP4-tutorial/blob/main/wiki-images/Topology_3.png" />
</p>

The first task to be performed is to edit the "topo.py" file applying the knowledge acquired so far to build the topology illustrated above, note that you will have to repeatedly change the channel bandwidth parameters in order to demonstrate its effect on the RTT once the exercise is finished.

After performing the previous step, you can check the topology was created correctly using the following commands:
* `make app-build`
* `make start`
* `make mn-log`

At the end of the last command, the CLI output is expected to look like the following code block:
~~~
~~~

Another way to check that the topology was successfully created is to use the command `make mn-cli` to access the mininet CLI. Then, you can use the `net` command to visualize the topology currently deployed on Mininet. You should see a CLI output similar to the following code block:
~~~
~~~

### P4 program

Considering the approach to the p4 program developed in [Exercise 1: first approach to the P4 development process](https://github.com/grupogita/ONOSP4-tutorial/wiki/Exercise-1:-First-approach-to-the-P4-development-process), this exercise focuses on Egress Processing and uses a packet header designed for convenience, this modified header is based on the architecture of an ethernet header with the following field description:

* Inpo: Port through which the frame enters to the Switch.
* Egpo: Port through which the frame egresses to the Switch.
* dsw1: Time taken by the Switch1 to process the frame.
* dsw2: Time taken by the Switch2 to process the frame.
* esw1: Time in which the frame gets out of Switch1.
* ibsw1: Represents the time it takes for the frame to enter Switch1 once it has been sent from Switch2.
* total: represents the communication time (processing time in each Switch plus channel time).
* th: Refers to the RTT concept

In order to complete this exercise you have to modify the file "main.p4". The instructions can be found in the file with the comment code _”TO-DO”_. The objective is to use logic statements to identify which Switch is processing the frame and calculate the time metrics to assign them to the total and the header fields. 

<p align="center">
  <img src="https://github.com/grupogita/ONOSP4-tutorial/blob/main/wiki-images/Excercise3_timestamp.png" />
</p>

> NOTE: Use the above image as support for the resolution of the requested TO-DO.

### References

[1] Haggag, A. (2019). Network optimization for improved performance and speed for SDN and security analysis of SDN vulnerabilities. International Journal of Computer Networks and Communications Security, 7(5), 83-90.

[2] A. Atary and A. Bremler-Barr, "Efficient Round-Trip Time monitoring in OpenFlow networks," IEEE INFOCOM 2016 - The 35th Annual IEEE International Conference on Computer Communications, 2016, pp. 1-9, doi: 10.1109/INFOCOM.2016.7524501.