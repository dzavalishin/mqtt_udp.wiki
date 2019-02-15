MQTT/UDP packets can be digially signed using [[Tagged Tail]] protocol extensions.

Digital signatures are optional part of protocol and if some old implementation
does not support signatures, such implementation will still understand basic packet itself
and communicate as usual.

Such a design permits user to mix full-featured and limited MQTT/UDP devices and programs
in one installation.

## Replay attacks

Digital signature prevents malitious party from building fake messages: to 
sign correctly each sender has to know signature password. But any node on
the network can replay previously recorded message and bring problems to 
communicating parties, for such a replayed message will have correct signature.

There are two possible ways to fight this.

For short time replays (such as < 5 sec between original packet and replay) it is 
possible to keep list of received messages and throw away duplicates using packet id.

For long time replays it is possible to add send time/date field with each message and
throw away messages with send time more than 5 seconds in the past.

