## Industrial Control

* [EtherNet/IP](https://www.odva.org/Technology-Standards/EtherNet-IP/Overview)
  * [Common Industrial Protocol](https://www.odva.org/Technology-Standards/Common-Industrial-Protocol-CIP/Overview) (CIP) is one layer in this stack
  * [OpENer](https://github.com/EIPStackGroup/OpENer) is an open source implementation of EtherNet/IP
* [Modbus](http://www.modbus.org/)
  * [rmodbus](https://github.com/rmodbus/rmodbus) is a ruby implementation of Modbus
* [PROFINET](http://www.profibus.com/nc/download/specifications-standards/downloads/profinet-io-specification/display/) ethernet adaption of fieldbus / profibus


## Base Building

These are protocols commonly encountered when interfacing with core building infrastructure (Access control, environment control, alarms)

* [BACnet](http://www.bacnet.org/) - [Engine support](https://github.com/acaprojects/ruby-bacnet)
  * [BACnet4J](https://github.com/infiniteautomation/BACnet4J) java implementation
* [LonWorks](http://www.echelon.com/)
  * [Protocol spec](http://www.enerlon.com/JobAids/Lontalk%20Protocol%20Spec.pdf)
* [KNX](https://www.knx.org/) also known as EIBnet/IP or KNXnet/IP - [Engine support](https://github.com/acaprojects/ruby-knx)
  * [knx.net](https://github.com/lifeemotions/knx.net) C# implementation
* [OPC Classic](https://opcfoundation.org/about/opc-technologies/opc-classic/)
* [OPC UA](https://opcfoundation.org/about/opc-technologies/opc-ua/)
  * [Open source implementations](https://github.com/OPCFoundation/)


## Lighting

* [KNX](https://github.com/acaprojects/aca-device-modules/blob/master/modules/knx/baos_lighting.rb)
* [CBus](https://github.com/acaprojects/aca-device-modules/tree/master/modules/clipsal)
* [Dynalite](https://github.com/acaprojects/aca-device-modules/tree/master/modules/philips)
* [DALI](https://github.com/acaprojects/aca-device-modules/blob/master/modules/dali/dali-commands.pdf)
