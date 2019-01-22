A WienerMpodLvHvCtrl device server can easily be configured using Jive. 

![tango controls mpod crate server properties](http://www.analogflavor.com/en/wp-content/uploads/2019/01/tango-controls-mpod-crate-server-properties.png)

The following properties are available:
* **IpAddr:** IP Address for the MPOD controller. 
* **SnmpCommunityName:** Used SNMP community. This property can limit the access to SNMP variables.
By default `guru` defines the read-write community.
The community `public` prohibits write operations.
These default settings can be changed. 
* **SnmpTimeout:** This value is passed to the net-snmp library. For values
<= 0 the library default is used. The value is given in ms.
Appropriate values are 500 ... 2000. 
* **ThreadPollingIntervalMsFast:** The communication to the MPOD can be run in a thread.
This property defines a time intarval for periodic
polling of all data in milliseconds. The defined interval
should be 200 ms or greater.
If the value of this property is 0, the thread is not started,
all commands are directly sent to the MPOD, the device
server waits for the response from the MPOD.
The property ThreadPollingIntervalMsFast concerns the
measured voltages and currents. 
* **ThreadPollingIntervalMsIntermediate:** Like ThreadPollingIntervalMsFast.
The property ThreadPollingIntervalMsIntermediate concerns the
polling for status flags and most other SNMP variables. 
* **ThreadPollingIntervalMsSlow:** Like ThreadPollingIntervalMsFast.
The property ThreadPollingIntervalMsSlow concerns the
polling of SNMP variables that are set by the user.
These variables are read if ThreadPollingIntervalMsSlow
has expired or a value has been set. This represents an
important speedup for the communication with the MPOD.

If everything worked well Jive allows to visualize the crate's attributes:

![tango controls mpod crate attributes](http://www.analogflavor.com/en/wp-content/uploads/2019/01/tango-controls-mpod-crate-attributes.png)
