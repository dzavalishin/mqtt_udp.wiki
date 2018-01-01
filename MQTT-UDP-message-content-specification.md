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

## Complex data messages

Complex data structures transfer is discouraged due to data size limitations, but if you need to transfer complex data, JSON format is recommended (and required for some kinds of packets).

## Discovery packets

**To be defined**

Endpoint should be able to report its name, protocol version and additional information to central configuration system.

## Configuration packets

**To be defined**

Device supporting MQTT/UDP should be able to report and consume list of configuration records. Note that these topic names must not be broadcast, but sent with unicast UDP.

Special topic names are defined for this pupose

* `$SYS/node/addr` - address/identity JSON record (must be JSON to set all fields atomically)
* `$SYS/node/conf/<number>/info` - configuration item name/type JSON record
* `$SYS/node/conf/<number>/limits` - configuration item value limits
* `$SYS/node/conf/name` - configuration item value itself

Not required by MQTT/UDP, but handy:

* `$SYS/node/addr/dns` - DNS server address. If not set up, default gateway address is used.
* `$SYS/node/name` - Human-readable name of unit. `"Kichen climate control unit"`

Possibly we should add also `$SYS/id/_<node-id>_/node/name` form to be used with broadcast too.

### Get list of configuration items

Each item is a JSON:
* Item name (hierarchical string, actual MQTT topic name for item)
* Item type (`int`: integer, `num`: numeric, `str`: string)

Example:
```json
{
  "item": {
    "name": "pin1",
    "type": "int"
  }
}
```

### Get item limits or value list

Returns a JSON with fields 
* `min`: minimal numeric value
* `max`: maximal numeric value
* `list`: array of strings representing possible string or numeric values to be used

Examples:

```json
{
  "limits": {
    "min": "3.0",
    "max": "5.0"
  }
}
```

```json
{
  "limits": {
    "list": [
      "off",
      "3state",
      "on"
    ]
  }
}
```

### Get item value

**Not finished**

Just an direct addressed (not broadcast, but UDP packet sent to IP address) PUBACK-alike packet used as request?

### Set item value

**Not finished**

Just an direct addressed (not broadcast, but UDP packet sent to IP address) PUBLISH packet?

### Set device MAC/IP

**Not finished**

Some of the simplest devices have no unique MAC address, DHCP support and can not setup really unique addressing. It is more or less ok for MQTT/UDP itself for UDP broadcast will work even if no correct IP addressing is set up. But if we want to configure nodes, we must distinguish them.

Nodes that have unique MAC address can be distinguished by it. If more than one node has same MAC address we need some other identifier. It is up to the node to supply one. Good idea of unique number source is Dallas DS2401 silicon serial number.

Example:

```json
{
  "addr": {
    "mac": "02:A0:23:39:15:01",
    "IP": "192.168.0.33",
    "mask": "255.255.255.0",
    "gate": "192.168.0.1",
    "id": "07:00:00:12:21:A6:87:01"
  }
}
```