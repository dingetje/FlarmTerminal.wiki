# Welcome to the FLARM Terminal wiki!

FLARM Terminal can be used to monitor and control a FLARM device via the standard RS232 interface. Just hook up your FLARM to a Windows PC using a FLARM programming cable (RJ12 <-> 9 pins RS232) and fire up this tool.

Once connected, use the Command menu to request information or change some of the settings of your device. The command set is based on the documentation provided by FLARM.

Supported sentences and commands:
* $PFLAC - Read Device Configuration / Properties / Capabilities
* $PFLAU - Heartbeat, status and basic alarms
* PFLAA – Data on other proximate aircraft
* PFLAE – Self-test result and errors codes


For PowerFlarm devices only:
* Request and display CARP data
* Request download of IGC flight logs
