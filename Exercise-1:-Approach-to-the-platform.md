This exercise provides an introduction to the tutorial environment. 

Files that must be modified in this exercise:
* topo.py located on the path GITA-P4/mininet/topo.py
* main.p4 located on the path GITA-P4/p4src/main.p4
* flows file located on the path GITA-P4/p4src/flows

### Topology and Mininet
The exercise requires the creation of two links between two devices (H1 - H2) and one switch (SW). The following diagram shows the resulting topology:

<p align="center">
  <img src="https://github.com/grupogita/ONOSP4-tutorial/blob/main/wiki-images/Topology_1.png" />
</p>

The first task to perform is to edit the file “topo.py” by addressing the tasks indicated with the _”TO DO”_ comments within the code. 

After performing the previous step, you can check the topology was created correctly using the following commands:
* `make app-build`
* `make start`
* `make mn-log`

> NOTES: 
> * The `make app-build` command, in addition to building the ONOS pipeline, executes the `make p4-build`. Hence, it is not necessary to use the make p4-build command separatedly.
> * Although the main.p4 file has not yet been edited, it is necessary to build the p4 program because the command `make start` requires it to create the switch s1 in the topolgy.
> * The file topo.py must have write access permissions to allow its execution within the `make start` command, use `chmod 755 topo.py` shell command before executing the `make start` command. Otherwise, the `make start` command will fail.

At the end of the last command, the CLI output is expected to look like the following code block. Line 15 indicates the topology was successfully created with mininet (on the console, you might find a lightning bolt emoticon between `s1` and `stratum_bmv2`):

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

Another way to check the topology was successfully created is to use the command `make mn-cli` to enter the mininet CLI. Then, you can use the `net` command to visualize the topology currently running on Mininet. You should see a CLI output similar to the following code block:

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

> NOTE: At this point, the ping between h1 and h2 is not successful since the p4 program has not been modified in order to define the switch behavior.

### P4 program

For the purpose of this exercise, the P4 program is simple and indicates that all traffic coming in on port 1 will go out through port 2. The same way, when the traffic is coming in on port 2, it will go out on port 1. 

The logic of the P4 program, and therefore the behavior of the switch, is based on the `action` table. For the scenario that is going to be defined in this exercise, the switch will execute an action (i.e. forwarding a packet) depending on the input and destination parameters. In order to perform this action, the switch must have entries (i.e. flow entries) in this `action` table. This will be done in the next sction of this exercise.

It is necessary to be familiar with the structure of the file that defining the P4 program (main.p4) and how it works. The following figure shows graphically the operation and interaction of the parts which make up the program:

<p align="center">
  <img src="https://github.com/grupogita/ONOSP4-tutorial/blob/main/wiki-images/P4ProgramArchitecture.png" />
</p>

The second task is to modify the file "main.p4". The instructions can be found in the file with the comment code _”TO DO”_. The objective is to emit an ipv4 packet by modifying the Deparser section of the P4 program.

### Flows and successful PING

When the `make start` command was executed in the first _”TO DO”_, the modification of the P4 program had not been performed. After performing the corresponding modifications to the main.p4 file, run the following commands:
* `make stop` to stop all previously started dependencies
* `make app-build` to compile the edited P4 program 
* `make start` to start the topology and the edited P4 program
* `make app-reload` to install and launch the ONOS app 

At this point, the P4 program defining the switch behavior to enable communication between the hosts through the P4 switch has been designed, the topology has been created and the ONOS application has been launched. However, the topology has not been made visible to the ONOS controller. Hence, it is necessary to execute the command `make netcfg` which sends the JSON file which indicates to the ONOS controller the capabilities of the switch. After performing this step, the ONOS controller becomes aware of the topology, and therefore it can be seen both from the Graphical and Command Line interfaces.

To access the graphical interface of the ONOS application, open a web browser window and enter the following URL `http://<controller IP>:8181/onos/ui` where `controller IP` refers to IP address of the machine where the controller is running. If you are running this tutorial directly on the same machine, you can use the `127.0.0.1` IP address. Verify in the GUI the topology and features in the P4 switch such as the capacity of each port and their speeds.

> NOTE: The default credentials to access the ONOS GUI are the following: 
> * user: onos
> * password: rocks

### Interacting with the ONOS controller through the REST API

One of the ways to interact with the ONOS controller is via a REST API. This interface is documented in detail and from the documentation page itself  enables the interaction with the controller. In the browser of preference enter the following address `http://<controller IP>:8181/onos/v1/docs/`(keeping the credentials and the value for `controller IP` used for the GUI) and follow the next steps:

1. Go to "flows: Query and program flow rules".
2. Select "flow/{deviceId}" which will allow posting a flow through a device by its ID.
3. In the "device Id" field, enter the switch ID. If you are not sure about this value, you can go to the "devices" section in order to find it out.
4. In the "appId" field, set the default indicator to 0.
5. The documentation provides an example flow used as a reference to generate the CURL command to be used directly on the operating system shell or through a REST client such as Postman. Click on the yellow box on the right side to use the example flow.
6. Click on the "Try it out" button and copy the generated segment titled "Curl".

In order to communicate with the REST API, you can use the curl operating system command or a REST client such as Postman. For this exercise Postman will be used as an intermediary to manage and send the CURL commands in order to define the entries for the action table in the switch (i.e. the flow entries). Tt will communicate through the REST API with the controller. The information previously obtained through the interface available in the documentation page will be necessary to obtain the CURL characteristic of the switch. Follow the next steps:

1. Start Postman
2. Click on "import" and select raw text.
3. Paste the CURL generated from the ONOS documentation and import it.

> NOTE: The process to obtain the CURL from the ONOS documentation is performed once for each switch.

From now it is possible to manipulate the device (in this case the switch initially created with mininet) from Postman for the flow injection. The third task requires the modification of the file "flows" locate at the p4src folder. This file contains the structure of the REST commands that will create the entries for the action table. This file contains some _”TO DO”_ indicating information that must be provided when modifying the code of these commands.

The Postman authentication method must be modified in order to be able to post commands to the switch. Tor this purpose, in the "Authentication" section, select "Basic Auth" as the authentication method with the credentials used to access the ONOS GUI. After that, you can modify in the "body" section the desired REST command. Copy and paste the REST commands in the "flows" file and finally press the "send" button to send the REST command to the switch via the POST method.

> NOTE: In the flows file there are two flow structures, differentiate them and send them one by one. That is, repeat the process of modifying the "body".

Now a successful ping can be performed from the mininet CLI using the following commands from the home CLI:

* `make mn-cli`
* `h1 ping h2`