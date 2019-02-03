Packet format is mostly the same as in MQTT, but:

* No packet ID variable header
* Only one topic per packet is allowed
* Requested QoS is ignored

## Purpose

Translate current value for given topic. Send data.

## Structure

* Packet type and flags: `0x30`
* Remaining length (1-2 bytes)
* **NO** Packet id
* Topic length (2 bytes)
* Topic name, UTF-8 string
* Value, UTF-8 string
* Possible [[Tagged Tail]]

