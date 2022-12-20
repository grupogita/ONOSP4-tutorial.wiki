The objective of this exercise is to implement two VLANS for the purpose of logically splitting two network segments each composed of two end devices (hosts). You will apply the concepts of the VLANS traffic handling process into the programming logic in order to modify the P4 file and enable successful communication between end devices that are part of the same logical network segment.

You will have to modify the following files in this exercise:

* topo.py located on the path ONOSP4-tutorial/Exercise-4/mininet/topo.py
* main.p4 located on the path ONOSP4-tutorial/Exercise-4/p4src/main.p4
* flows file located on the path ONOSP4-tutorial/Exercise-4/p4src/flows

### Topology and Mininet

The exercise requires the creation of links between host H1 and Switch S1, host H2 and Switch S1, host H3 and Switch S2, host H4 and Switch S2 and between Switches S1 and S2. The following diagram shows the resulting topology:

<p align="center">
  <img src="https://github.com/grupogita/ONOSP4-tutorial/blob/main/wiki-images/Topology_4.png" />
</p>

The first task to be performed is to edit the "topo.py" file applying the knowledge acquired so far to build the topology illustrated above by addressing the tasks indicated with the ”TO-DO” comments within the code.

After performing the previous step, you can check the topology was created correctly using the following commands:
* `make app-build`
* `make start`
* `make mn-log`

At the end of the last command, the CLI output is expected to look like the following code block:
~~~
1  docker logs -f mininet
2  *** Error setting resource limits. Mininet's performance may be affected
3  *** Creating network
4  *** Adding hosts:
5  h1 h2 h3 h4
6  *** Adding switches:
7  s1 s2
8  *** Adding links:
9  (s1, h1) (s1, h2) (s1, s2) (s2, h3) (s2, h4)
10 *** Configuring hosts
11 h1 h2 h3 h4
12 *** Starting controller
13
14 *** Starting 1 switches
15 s1 stratum_bmv2 @ 50001
16 s2 stratum_bmv2 @ 50002
17 *** Starting CLI
~~~ 

Another way to check that the topology was successfully created is to use the command `make mn-cli` to access the mininet CLI. Then, you can use the `net` command to visualize the topology currently deployed on Mininet. You should see a CLI output similar to the following code block:
~~~ 
1 *** Attaching to Mininet CLI...
2 *** To detach press Ctrl-D (Mininet will keep running)
3 mininet> net
4 h1 h1-eth0: s1-eth1
5 h2 h2-eth0: s1-eth2
5 h3 h3-eth0: s2-eth1
5 h4 h4-eth0: s2-eth2
6 s1 lo: s1-eth1:h1-eth0 s1-eth2:h2-eth0 s1-eth3:s2-eth3
7 s2 lo: s2-eth1:h3-eth0 s2-eth2:h4-eth0 s2-eth3:s1-eth3
~~~ 

### P4 program

### References

[1] 