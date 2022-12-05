Debugging is a vital task for any programming exercise in any language. Having mechanisms to check the values of variables either directly assigned or obtained during the program execution is quite important in order to validate the correct processing flow of the program logic.

Due to its nature, P4 lacks of expressive mechanisms to perform execution debugging. The language does not have things such as print/printf functions or logging factories that enable to print variables in arbitrary formats. Nevertheless, it is possible to have an approximation to check the values of the variables in order to verify that program executions is working as desired.

According to P4 documentation there are two options that can be followed. These options output information to the switch log file and helps to determine specially how match/action artifacts are operating.

## Dummy debug tables
The first debuggig mechanism consists in creating dummy debug tables. These tables have two main properties:
* As keys, the developer may use any field: Protocol header fields, metadata fields, variables
* As action, no action needs to be defined. That is, the action block of the table remains empty

Next, there is an example of a dummy debug table to show the values of the standard 5-tuple defining an IP flow, assuming that the corresponding fields have been previously defined

`table debug_flow {
    key = {              
              hdr.ipv4.src_ip: exact;
              hdr.ipv4.dst_ip: exact;
              hdr.ipv4.protocol: exact;
              hdr.tcp.src_port: exact;
              hdr.tcp.dst_port: exact;
    }
    actions = {

    }
`

After the definiton of this table, the way to generate the log is simply applying this table at the desired point (e.g. Ingress or Egress Pipelines) 

`apply { 
....
    if(hdr.ipv4.isValid()) {
        ...
        debug_flow.apply();
`

This will cause that the corresponding values defined in the key will be printed as debug messages in the switch logfile, provided that the switch has been started with debug level. This can be done by changing the loglevel parameter in the stratum2.py file which defines the StratumBmv2Switch wrapper class used for the mininet integration.