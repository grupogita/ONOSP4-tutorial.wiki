This exercise provides an introduction to the tutorial environment. 

Files that must be modified in this exercise:
* topo.py located on the path GITA-P4/mininet/topo.py
* main.p4 located on the path GITA-P4/p4src/main.p4
* flows file located on the path GITA-P4/p4src/flows

### Topology and Mininet
The exercise requires the creation of two links between two devices (H1 - H2) and one switch (SW), the following diagram shows the resulting topology:

<p align="center">
  <img src="https://github.com/grupogita/ONOSP4-tutorial/blob/main/wiki-images/Topology_1.png" />
</p>

The first task to perform is to edit the file “topo.py” and the instructions can be found in the file with the comment code _”TO DO”_. 

After the previous step you can check that the topology was created correctly using the following commands:
* `make app-build`
* `make start`
* `make mn-log`

> NOTES: 
> * The `make app-build` command in addition to building the ONOS pipeline includes `make p4-build`. This is why it is not necessary to use the make p4-build command directly.
> * Although the p4 file has not yet been edited, it is necessary to build the p4 program because the command `make start` uses it to create the switch s1.
> * The file topo.py must have all the access permissions to allow its execution from the `make start` command, use `chmod 777 topo.py` before executing the `make start` command.

At the end of the last command, the CLI output is expected to look like the following code block, line 15 indicates that the topology was successfully created with mininet (on the console you can find a lightning bolt emoticon between `s1` and `stratum_bmv2`):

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

Another way to check that the topology was successfully created is to use the command `make mn-cli` to enter the mininet CLI and use the `net` command to visualize the topology currently running on Mininet. You would expect a CLI output similar to the following code block:

~~~ 
1 *** Attaching to Mininet CLI...
2 *** To detach press Ctrl-D (Mininet will keep running)
3 *WARNING: The NGSDN_TOPO_PY variable is not set. Defaulting to a blank string.
4 mininet> net
5 h1 h1-eth0: s1-eth1
6 h2 h2-eth0: s1-eth2
7 s1 1o: s1-eth1:h1-eth0 s1-eth2:h2-eth0
8 mininet>
~~~ 

> NOTE: Since the p4 program has not been modified, the ping between h1 and h2 is not successful.

### P4 program

For the purpose of this exercise, the P4 program is simple and indicates that all traffic coming in on port 1 goes out on port 2 and the same way when the traffic is coming in on port 2 goes out on port 1. 

The performance of the P4 program is based on the action table. In this case, there is simply an instruction that depending on the input and destination parameter has an action. At this point it is not used because there is no “flow” to send or receive, this will be done in the next section of this exercise.

It is necessary to be familiar with the structure of the file that contains the P4 program (main.p4) and how it works, the following figure shows graphically the operation and interaction of the parts which make up the program:

<p align="center">
  <img src="https://github.com/grupogita/ONOSP4-tutorial/blob/main/wiki-images/P4ProgramArchitecture.png" />
</p>

The second task is to modify the file "main.p4" and the instructions can be found in the file with the comment code _”TO DO”_. The objective is to emit an ipv4 packet by modifying the Deparser section of the P4 program.

### Flows and successful PING

When the `make start` command was executed in the first _”TO DO”_, the modification of the P4 program had not been performed. Run the following commands:
* `make stop` to stop all previously started dependencies
* `make app-build` to compile the edited P4 program 
* `make start` to start the topology and the edited P4 program
* `make app-reload` to install and launch the ONOS app 

At this point, the P4 program necessary to enable communication between the hosts through the P4 switch has been designed, the topology has been created and the ONOS application has been launched, however, the topology has not been made visible to the ONOS controller, so it is necessary to execute the command `make netcfg` which sends the JSON file which contains the necessary characteristics for the visualization in ONOS of both the controller and the GUI.

To access the graphical interface of the ONOS application, open a web browser window and enter the following URL `http://<controller IP>:8181/onos/ui` where `controller IP` refers to the assigned IP, by default `127.0.0.1` is used. Verify in the GUI the topology and features in the P4 switch such as the capacity of each port and their speeds.

> NOTE: The default credentials to access the GUI are the following: 
> * user: onos
> * password: rocks

ONOS has documentation for each of the functions available as REST API, this documentation is used for the flow-application. In the browser of preference enter the following address `http://<controller IP>:8181/onos/v1/docs/`(keeping the credentials and the value for `controller IP` used for the GUI) and follow the next steps:

1. Go to "flows: Query and program flow rules".
2. Select "flow/{deviceId}" which will allow posting a flow through a device by its ID.
3. In the "device Id" field, select the name and ID of the switch displayed in the GUI.
4. In the "appId" field, set the default indicator to 0.
5. The documentation provides an example flow used as a reference to generate the CURL for use by Postman. Click on the yellow box on the right side to use the example flow.
6. Click on the "Try it out" button and copy the generated segment titled "Curl".

Postman will be used as an intermediary to manage and send the flows, it will communicate through REST API with the controller and the ONOS GUI, which is why the previous process is necessary to obtain the CURL characteristic of the switch. Follow the next steps:

1. Start Postman
2. Click on "import" and select raw text.
3. Paste the CURL generated from the ONOS documentation and import it.

> NOTE: The process to obtain the CURL from the ONOS documentation is performed once for each switch.

From now it is possible to manipulate the device(in this case the switch initially created with mininet) from Postman for the flow injection. The third task requires the modification of the file "flows", which contains the structure of the P4 flows to be sent to the switch through Postman and the instructions can be found in the file with the comment code _”TO DO”_.

The postman authentication method must be modified to allow the sending of flows, for this purpose, in the "Authentication" section, select "Basic Auth" as the authentication method with the credentials used for the GUI. After that, you can modify in the "body" section the desired flow, copy and paste the flow structure found in the "flows" file and finally press the "send" button to send the flow to the switch.

> NOTE: In the flows file there are two flow structures, differentiate them and send them one by one, that is repeat the process of modifying the "body".

Now a successful ping can be performed from the mininet CLI using the following commands from the home CLI:
* `make mn-cli`
* `h1 ping h2`