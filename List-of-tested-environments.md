# Here is what was tested already



## Unix

OS | Language
---|----------------------
Raspberry PI | Python 2
CentOS | Python 2.7.5, Python 3.6, C
MacOS | Java tools


## Windows

Env | Language
---|----------------------
Cygwin | C, Python 2, Python 3
MinGW | C (```make GLUE=mingw```)
Standalone | Lua, Java, Java tools

## NodeMCU

There are examples in [lua/nodemcu](https://github.com/dzavalishin/mqtt_udp/tree/master/lang/lua/nodemcu) directory.

Tested on Wemos D1 mini module.

## Arduino

Of course I did an Arduino example. Send only yet, though.

Max32 arduino compatible unit - C language (See [arduino](https://github.com/dzavalishin/mqtt_udp/tree/master/lang/arduino) directory)

## AVR Atmega

Env | Language
---|----------------------
Nut/OS | C (```make GLUE=nutos ARCH=atmega```), see [project](https://github.com/dzavalishin/smart-home-devices/tree/master/mmnet_mqt_udp_server).



## CodeSys

Send only implementation for CodeSys 2.3 was written and tested with Owen PLK100.60 controller.
