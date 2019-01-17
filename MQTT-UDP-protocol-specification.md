# MQTT/UDP protocol specification

MQTT/UDP tries to be compatible as far as it is possible with MQTT. Network byte order, string encoding, etc is the same.

[See MQTT 3.1.1 specfication ](http://docs.oasis-open.org/mqtt/mqtt/v3.1.1/os/mqtt-v3.1.1-os.html#_Toc398718013)

Aside from UDP transport related modifications we add a (partial) [[MQTT/UDP message content specification]]

There is possible addition to classic MQTT packet payload: [[Tagged Tail]]

## Packet types

### Publish

Current implementation uses only PUBLISH (0x30) packet type. Packet format is just the same as in MQTT. Flag bits as of now supposed to be zero. It is possible though to use QoS flags as a request for destination to send PUBACK packet back to acknowledge communication. This way some more reliable communication can be established.

Details: [[Packet type: PUBLISH]]

### Subscribe

In MQTT/UDP is used to request party to publish topic right now.

Details: [[Packet type: SUBSCRIBE]]

### Connect/ConnAck

Next version is supposed to use CONNECT/CONNACK packet types for device discovery and configuration purposes, and packet format will possibly differ from MQTT.

Details: [[Packet type: CONNECT/CONNACK]]

### Ping

PING packets must, suuposedly, be implemented too. Current code does not support it.

PINGREQ packet can be broadcast to find all the MQTT/UDP parties in the network. PINGRESP must be sent back directly to requesters' address.

Details: [[Packet type: PINGREQ/PINGRESP]]



