Welcome to the openhab2-addons wiki!

Information used to get personalised home automations system running:
* [openHAB documentation](https://docs.openhab.org/tutorials/beginner/): Old tutorial explaining basics.
* [openHAB documentation](https://www.openhab.org/docs/): New tutorial explaining basics.
* [openHAB add-ons](https://www.openhab.org/addons/bindings/avmfritz/#supported-things): All add-ons features explained.
* [openHAB2 add-ons](https://github.com/openhab/openhab2-addons): Source code for openHAB2 add-ons. Always interesting to see how others developed add-ons. Binding folder is of particular interest.
* [Eclipse SmartHome bindings](https://github.com/eclipse/smarthome/tree/master/extensions/binding): Source code from various SmartHome bindings (openHAB is build on top of the Eclipse SmartHome framework).
* [Setup development environment for openHAB bindings](https://docs.openhab.org/developers/development/bindings.html): Setup of eclipse for developing SmartHome/openHAB bindings.
* [Implement SmartHome bindings](https://www.eclipse.org/smarthome/documentation/development/bindings/how-to.html): Example source code/skeleton code for developing your own binding.
* [Persistence tutorial](http://smarthomeblog.net/openhab-persistence-tutorial/): Excellent tutorial on storing your home automation sensors/actuators values into database (influxdb) and visualising (Grafana).
* [Basic UI graph visualisation](https://community.openhab.org/t/influxdb-grafana-persistence-and-graphing/13761#starting-point): Tutorial on persistence/Grafana and explaining how to get images link from Grafana to openHAB basic UI.

It is also possible to use modbus add-on and configure the Dantherm HCV5 with this plugin. See [modbus with HVAC plugin](https://community.openhab.org/t/modbus-with-hvac-pluggit/28862). But after experimenting with this plugin, it seems that read functionality works perfect, but write functionality (i.e. writing 32-bit values in one time with "write multiple registers") is supposed to be supported but has several bugs/flaws. The Dantherm HCV5 was unable to be commanded with writing with the modbus add-on. You still find leftovers in the conf files on how to configure the modbus add-on.


