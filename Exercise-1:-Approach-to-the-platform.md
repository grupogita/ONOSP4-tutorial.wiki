This exercise provides an introduction to the tutorial environment. 

Files that must be modified in this exercise:
* topo.py located on the path GITA-P4/mininet/topo.py
* main.p4 located on the path GITA-P4/p4src/main.p4
* flows file located on the path GITA-P4/p4src/flows

### Topology and Mininet
The exercise requires the creation of two links between two devices (H1 - H2) and one switch (SW), the following diagram shows the resulting topology:

<p align="center">
  <img src="https://github.com/grupogita/ONOSP4-tutorial/blob/main/wiki-images/topology.png" />
</p>

The first task to perform is to edit the file “topo.py” and the instructions can be found in the file with the comment code _”TO DO”_. 

After the previous step you can check that the topology was created correctly using the following commands:
The first task to perform is to edit the file “topo.py” and the instructions can be found in the file with the comment code ”TO DO”. 

After the previous step you can check that the topology was created correctly using the following commands:
* `make app-build`
* `make start`
* `make mn-log`

> NOTES: 
> * The `make app-build` command in addition to building the ONOS pipeline includes `make p4-build`. This is why it is not necessary to use the make p4-build command directly.
> * Although the p4 file has not yet been edited, is necessary build the p4 program because the command `make start` uses it to create the switch s1.

At the end of the last command, the CLI output is expected to look like the following code block, line 15 indicates that the topology was successfully created with mininet (on console you can find a lightning bolt emoticon between `s1` and `stratum_bmv2`):

~~~
1  docker logs -f mininet
2  *** Error setting resource limits. Mininet's performance may be affected
3  *** Creating network
4  *** Adding hosts:
5
6  *** Adding switches:
7  s1
8  *** Adding links:
9
10 *** Configuring hosts
11
12 *** Starting controller
13
14 *** Starting 1 switches
15 s1 stratum_bmv2 @ 50001
16
17 *** Starting CLI
~~~ 

Another way to check that the topology was successfully created isto use the command `make mn-cli` to enter the mininet CLI and use the `net` command to visualize the topology currently running on Mininet. You would expect an CLI output similar to the following code block:

~~~ 
1 *** Attaching to Mininet CLI...
2 *** To detach press Ctrl-D (Mininet will keep running)
3 *WARNING: The NGSDN_TOPO_PY variable is not set. Defaulting to a blank sting.
4 mininet> net
5 h1 h1-eth0: s1-eth1
6 h2 h2-eth0: s1-eth2
7 s1 1o: s1-eth1:h1-eth0 s1-eth2:h2-eth0
8 mininet>
~~~ 

> NOTE: Since the p4 program has not been modified, the ping between h1 and h2 is not successful yet.

### P4 program

For the purpose of this exercise the P4 program is simple and indicates that all traffic coming in on port 1 goes out on port 2 and the same way when the traffic is coming in on port 2 goes out on port 1. 

The performance of the P4 program is based on the action table. In this case, there is simply an instruction that depending on the input and destination parameter has an action. At this point it is not used because there is no “flow” to send or receive, this will be done in the next section of this exercise.

It is necessary to be familiar with the structure of the file that contains the P4 program (main.p4) and how it works, the following figure shows graphically the operation and interaction of the parts which make up the program:

<p align="center">
  <img src="https://github.com/grupogita/ONOSP4-tutorial/blob/main/wiki-images/P4ProgramArchitecture.png" />
</p>

The second task is to modify the file "main.p4" and the instructions can be found in the file with the comment code _”TO DO”_. The objective is to emit an ipv4 packet by modifying the Deparser section of the P4 program.