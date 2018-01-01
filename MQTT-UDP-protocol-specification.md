# MQTT/UDP protocol specification

MQTT/UDP tries to be compatible as far as it is possible with MQTT. Network byte order, string encoding, etc is the same.

[See MQTT 3.1.1 specfication ](http://docs.oasis-open.org/mqtt/mqtt/v3.1.1/os/mqtt-v3.1.1-os.html#_Toc398718013)

Aside from UDP transport related modifications we add a (partial) [[MQTT/UDP message content specification]]

## Packet types

### Publish

Current implementation uses only PUBLISH (0x30) packet type. Packet format is just the same as in MQTT. Flag bits as of now supposed to be zero.

### Connect/ConnAck

Next version is supposed to use CONNECT/CONNACK packet types for device discovery and configuration purposes, and packet format will possibly differ from MQTT.

### Ping

PING packets must, suuposedly, be implemented too.



