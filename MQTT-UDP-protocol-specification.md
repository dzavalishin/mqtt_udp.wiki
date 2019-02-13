# MQTT/UDP protocol specification

MQTT/UDP tries to be compatible as far as it is possible with MQTT. Network byte order, string encoding, etc is the same.
[See MQTT 3.1.1 specfication](http://docs.oasis-open.org/mqtt/mqtt/v3.1.1/os/mqtt-v3.1.1-os.html#_Toc398718013)

Specific for MQTT/UDP is:

* [[MQTT/UDP message content specification]] including remote config spec.
* [[Tagged Tail]] packet structure extension

![](https://raw.githubusercontent.com/dzavalishin/mqtt_udp/master/dox/source/illustrations/PacketStructure.svg)

## Packet types

### Publish

Current implementation uses only PUBLISH (0x30) packet type. Packet format is just the same as in MQTT. Flag bits as of now supposed to be zero. It is possible though to use QoS flags as a request for destination to send PUBACK packet back to acknowledge communication. This way some more reliable communication can be established.

Details: [[Packet type: PUBLISH]]

### Subscribe

In MQTT/UDP is used to request party to publish topic right now.

Details: [[Packet type: SUBSCRIBE]]

### Ping

PINGREQ packet is used to find all working nodes.

PINGRESP is sent by current protocol implementations as responce.

Details: [[Packet type: PINGREQ/PINGRESP]]



