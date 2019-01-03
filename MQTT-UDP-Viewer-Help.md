MQTT/UDP Viewer is a desktop application written in Java and, consequently, it can run on any operating system.

[[https://github.com/dzavalishin/mqtt_udp/blob/master/dox/TrafficViewerScreen_Dec2018.png|alt=ScreenShot]]

# Main UI

Viewer's main screen is divided in to three parts. All of them show MQTT/UDP traffic from network.

Upper part shows current values of items. Each item is updated as new value arrives from net.

Middle part is a scrolling log of all incoming messages.

Lower part is a list of host IP addresses. It shows what hosts messages come from.

## Start/Stop.

Use F5 key or Display/Update menu item to start/stop UI update.

## Logging

You can write incoming data to log file, see "File/Start log" menu or press Ctrl-L.
Note that F5 key stops logging too.

## Ping

By default viewer pings world. You can disable it with Send/Ping menu.

# Topic Editor

You can send data too from Topic editor screen, which is shown when you press yellow book toolbar button at the top right of main screen.

[[https://github.com/dzavalishin/mqtt_udp/blob/master/dox/TrafficViewerScreen_Jan2019.png|alt=ScreenShot]]

By default topic editor listens to incoming data and updates itself. If you want to change and send data turn off update first, press top right toolbar button with yellow lock.

Now double click on value to change and enter new data. Press leftmost button in the same row to send changed value to network.

Next button with revolving green/red arrows sends SUBSCRIBE packet to ask some other node to PUBLISH its value for this topic.

Last button in a row, with keys, selects between broadcast or direct to host transmission. By defalut program broadcasts topic value, but if this button is pressed, value will be sent to IP address in **Host** column.

Top left toolbar button with pencil lets you create new topic row.

Next to it is a topic search button.
