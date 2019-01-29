A WienerMpodHvModule device server controls a single iseg high-voltage module. It can easily be configured using Jive.

**IMPORTANT:** this DS requires a running [WienerMpodLvHvCtrl DS](https://github.com/gerard-af/tango-controls-wiener-mpod-server/wiki/Configuring-a-WienerMpodLvHvCtrl-DS) which must be set up first.

**IMPORTANT:** this DS takes into account the specifities of iseg high-voltage modules. It shouldn't be used for low-voltage MPV modules.

![tango controls mpod module server properties](http://www.analogflavor.com/en/wp-content/uploads/2019/01/tango-controls-mpod-module-server-properties.png)

To configure the DS the following properties need to be adjusted before re-starting the DS.
* **WienerMpodLvHvCtrlDevice:** This DS requires a connection to a running WienerMpodLvHvCtrl DS which is the device used for communication to the Wiener MPOD. The commands of this device server are used. 
* **CrateSlotIndex:** Defines the slot in the MPOD crate where the
HV module is inserted. 
* **ModuleNumberOfChannels:** If this property is> 0, dynamic attributes are
generated for these channels. 

If everything went well you should be able to visualize the modules's attributes with Jive:

![tango controls mpod module attributes](http://www.analogflavor.com/en/wp-content/uploads/2019/01/tango-controls-mpod-module-attributes.png)

For each channel of the high-voltage module a set of dynamic attributes are created. They allow to control all of it's channels:

![tango controls mpod channel attributes](http://www.analogflavor.com/en/wp-content/uploads/2019/01/tango-controls-mpod-channel-attributes.png)

The last measured voltages and currents are available as "Spectrum Attributes". They can be visualized as curves with Jive. The time when these values have been measured is not really precise. It is given in the "ChannelMeasurementTimeVector" attribute. The values in this vector are updated every time one of the "MeasurementVoltageVector" or "MesurementCurrentVector" attribute is read.

![tango controls mpod channel voltage measurements](http://www.analogflavor.com/en/wp-content/uploads/2019/01/tango-controls-mpod-channel-measured-voltages.png)

![tango controls mpod channel current measurements](http://www.analogflavor.com/en/wp-content/uploads/2019/01/tango-controls-mpod-channel-measured-currents.png)
