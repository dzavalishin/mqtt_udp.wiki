# MQTT/UDP message content

This part is work in progress, no implementation exist.

## Maximum message length

Taking in account usual MTU on Ethernet networks we should not use more than 1432 bytes per UDP packet. Taking away MQTT header and topic string length it gives maximum of 1427 bytes for topic and content. Supposing that reasonable topic length should not exceed 64 bytes (and topic is just ASCII characters), we can use max of 1363 bytes for data itself. 

Hence, the **recommendations**:

* Maximum MQTT/UDP packet length on Ethernet networks: 1432 bytes
* Maximum MQTT/UDP topic length: 64 bytes
* Maximum MQTT/UDP content length: 1360 bytes

Note that on different network hardware limits can differ. Jumbo Ethernet packets can be of about 10k bytes in length, for example, but not all of equipment can handle 'em.

## Regular data messages

It is recommended, but not requiredm that data messages must be in UTF-8 string format. Numeric data is a string representing a number. C language locale is used to represent values, specifically decimal point is `"."`.

## Discovery packets

To find out which nodes exist send PINGREQ packet. Each node (except for muted ones)
will respond with PINGRESP packet.

To find out which configurable parameters node hasm send SUBSCRIBE packet with ```$SYS/conf/#```
topic. Nodes will reply with current settins, which possibly can be modified by sending PUBLISH
to corresponding topic.

## Configuration packets

### Passive mode configuration

In this mode device is waiting passively to be asked for current configutation settings or
for new configuration data.

Device supporting this mode should be able to report and consume list of configuration records. 

See Java ru.dz.mqtt_udp.config.Controller class and C module mqtt_udp_rconfig.c for implementation.
Also there is a sample [project for atmega](https://github.com/dzavalishin/smart-home-devices/tree/master/mmnet_mqt_udp_server) impementing this mode.

Special topic names are defined for this pupose

* `$SYS/conf/{MAC}/topic/{name}` - configurable topic name for node's data exchange
* `$SYS/conf/{MAC}/net/mac` - Node's MAC address, if it can be changed
* `$SYS/conf/{MAC}/info/soft` - Node software name, function, etc, R/O
* `$SYS/conf/{MAC}/info/ver` - Software version and build time, R/O
* `$SYS/conf/{MAC}/info/uptime` - Node uptime, "1d 2:32:12", R/O
* `$SYS/conf/{MAC}/node/location` - Node location, "Living room", R/W
* `$SYS/conf/{MAC}/node/name` - Human-readable name of unit. "Kichen climate unit", R/W

Where {MAC} is MAC address hex string or other id.

Note that 4-th part of topic name is referred as *kind* and tells configuration software 
how to process item.

* topic - item is a topic name. Current implementation of configuration software shows user current value for topic.
* info - intem is read-only
* node - item is r/w but describes node in general
* net - item is about communication

### Communications example

```
C: Configuration tool
N: Node

N: PUBLISH temperature/outdoor = 23.7
N: PUBLISH lightness/outdoor = 122
...
C: SUBSCRIBE $SYS/conf/#
N: PUBLISH $SYS/conf/020032763474/node/name = Outdoor climate sensor
N: PUBLISH $SYS/conf/020032763474/node/ver = 2.0.1 22:34:12 13/04/1967
N: PUBLISH $SYS/conf/020032763474/topic/outdoort = temperature/outdoor
N: PUBLISH $SYS/conf/020032763474/topic/lightness = lightness/outdoor
C: PUBLISH $SYS/conf/020032763474/topic/outdoort = sensors/temp/outdoor
C: SUBSCRIBE $SYS/conf/020032763474/topic/outdoort
N: PUBLISH $SYS/conf/020032763474/topic/outdoort = sensors/temp/outdoor
...
N: PUBLISH sensors/temp/outdoor = 23.8
N: PUBLISH lightness/outdoor = 122
```

### Active mode configuration