# MQTT/UDP message content

## Maximum message length

Taking in account usual MTU on Ethernet networks we should not use more than 1432 bytes per UDP packet. Taking away MQTT header and topic string length it gives maximum of 1427 bytes for topic and content. Supposing that reasonable topic length should not exceed 64 bytes (and topic is just ASCII characters), we can use max of 1363 bytes for data itself. 

Hence, the **recommendations**:

* Maximum MQTT/UDP packet length on Ethernet networks: 1432 bytes
* Maximum MQTT/UDP topic length: 64 bytes
* Maximum MQTT/UDP content length: 1360 bytes

Note that on different network hardware limits can differ. Jumbo Ethernet packets can be of about 10k bytes in length, for example, but not all of equipment can handle 'em.

## Regular data messages

It is recommended, but not requiredm that data messages must be in UTF-8 string format. Numeric data is a string representing a number. C language locale is used to represent values, specifically decimal point is `"."`.

## Complex data messages

Complex data structures transfer is discouraged due to data size limitations, but if you need to transfer complex data, JSON format is recommended (and required for some kinds of packets).

## Discovery packets

**To be defined**

Endpoint should be able to report its name, protocol version and additional information to central configuration system.

## Configuration packets

**To be defined**

Endpoint should be able to report and consume list of configuration records.

