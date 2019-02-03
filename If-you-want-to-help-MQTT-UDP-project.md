## Test it

Even running MQTT/UDP and giving feedback is a help. See and extend [[List of tested environments]].

## Write implementation in your favorite language

We did it in a most popular languages, but there's much more.

## Write/tailor implementation for your platform

Small hadware? RTOS? Please add binding! Read about ARCH and GLUE in [C code directory](https://github.com/dzavalishin/mqtt_udp/tree/master/lang/c).

## Extend MQTT broker with MQTT/UDP support

It would be nice if all brokers will support MQTT/UDP out of the box. Of course, we implmeneted a gateway to connect MQTT/UDP environment to MQTT broker, but native support is much better. And more reliable.

## Extend IoT/smart home software of your choice with MQTT/UDP support

Again, it is better to have native support everywhere. 

## implement gateway to other IoT/Smart Home protocol

For example, connector to OpenHAB seems to be an obvious need.

## Help us with multicast implementation

Broadcast is not the best idea. Multicast is much better. But not as simple to work with. Still we need to move in this direction.

## Help us with digital signature implementation

It is very easy to spoof MQTT/UDP data. We need digital signature support to protect from that. 
Java code is already supporting signature generation and check. We need it for the rest of lanuages.


