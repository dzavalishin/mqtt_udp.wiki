MQTT/UDP Viewer is a desktop application written in Java and, consequently, it can run on any operating system.

[[https://github.com/dzavalishin/mqtt_udp/blob/master/dox/TrafficViewerScreen_Dec2018.png|alt=ScreenShot]]

# Main UI

Viewer's main screen is divided in to three parts. All of them show MQTT/UDP traffic from network.

Upper part shows current values of items. Each item is updated as new value arrives from net.

Middle part is a scrolling log of all incoming messages.

Lower part is a list of host IP addresses. It shows what hosts messages come from.

## File menu

### Logging

You can write incoming data to log file, see "File/Start log" menu or press Ctrl-L.
Note that F5 key stops logging too.

## Display menu

### Update

Use F5 key or Display/Update menu item to start/stop UI update. There's also a toolbar button: [[https://raw.githubusercontent.com/dzavalishin/mqtt_udp/master/tools/viewer/icons/start32.png]]

### Hosts view

Show or hide host list section at screen bottom

## Send menu

### Replies

By default application sends replies to incoming packets accordint to protocol specification. You can mute replies by unchecking this menu item. This is handy to debug what is going on without intervention.

### Ping

By default viewer pings world. You can disable it with Send/Ping menu.

# Topic Editor

You can send data too from Topic editor screen, which is shown when you press [[https://raw.githubusercontent.com/dzavalishin/mqtt_udp/master/tools/viewer/icons/content32.png]] toolbar button at the top right of main screen.

[[https://github.com/dzavalishin/mqtt_udp/blob/master/dox/TrafficViewerScreen_Jan2019.png|alt=ScreenShot]]

By default topic editor listens to incoming data and updates itself. If you want to change and send data turn off update first, press top right toolbar button [[https://raw.githubusercontent.com/dzavalishin/mqtt_udp/master/tools/viewer/icons/unlocked32.png]].

Now double click on value to change and enter new data. Press leftmost button in the same row to send changed value to network.

Next button [[https://raw.githubusercontent.com/dzavalishin/mqtt_udp/master/tools/viewer/icons/order32.png]] sends SUBSCRIBE packet to ask some other node to PUBLISH its value for this topic.

Last button in a row, [[https://raw.githubusercontent.com/dzavalishin/mqtt_udp/master/tools/viewer/icons/keys32.png]], selects between broadcast or direct to host transmission. By defalut program broadcasts topic value, but if this button is pressed, value will be sent to IP address in **Host** column.

Top left toolbar button [[https://raw.githubusercontent.com/dzavalishin/mqtt_udp/master/tools/viewer/icons/tests32.png]] lets you create new topic row.

Next to it is a topic search button [[https://raw.githubusercontent.com/dzavalishin/mqtt_udp/master/tools/viewer/icons/analysis32.png]], press it to find topics in a long list.

# Remote configuration

Some MQTT/UDP nodes implement remote configuration protocol. This interface used to work with such nodes.
Press [[https://raw.githubusercontent.com/dzavalishin/mqtt_udp/master/tools/viewer/icons/surveys32.png]] toolbar button on main screen to open configuration window.

If there is a node which supports passive remote configuration, this window will contain a tab with configuration items for that node.

[[https://github.com/dzavalishin/mqtt_udp/blob/master/dox/TrafficViewerScreen_Feb2019.png|alt=RemoteConfig]]

Enter correct parameter values and press 
[[https://raw.githubusercontent.com/dzavalishin/mqtt_udp/master/tools/viewer/icons/options32.png]] toolbar button to send all parameters to node. You can also send settings item by item pressing corresponding button next to the item you want to send.

Use [[https://raw.githubusercontent.com/dzavalishin/mqtt_udp/master/tools/viewer/icons/order32.png]] to request current values from node. If current value in entry field is different from setting active for node, [[https://raw.githubusercontent.com/dzavalishin/mqtt_udp/master/tools/viewer/icons/Folder-Delete32.png]] button will be available. Press it to revert to current active setting value. You will loose local modifications.

See [[MQTT UDP message content specification]] for implementation details.

