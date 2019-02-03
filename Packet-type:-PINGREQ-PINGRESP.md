## PINGREQ

`PINGREQ` packet can be broadcast to find all the MQTT/UDP parties in the network. 

Packet format is mostly the same as in MQTT, but:

* No packet ID variable header
* Requested QoS is ignored

## Purpose

Ask nodes to reply with `PINGRESP`

## Structure

* Packet type and flags: `0xC0`
* Remaining length (1 byte): `0x00`
* **NO** Packet id
* Possible [[Tagged Tail]]


## PINGRESP

PINGRESP is sent by nodes in responce.

Packet is empty (aside from [[Tagged Tail]])
