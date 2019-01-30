UDP considered to be a non-reliable protocol, as it does not guarantee delivery.

Nevertheless, reliability of UDP in modern networks is really high. Test show that
even in a highly loaded home network (2 HD IPTV streams + network file copy) loss rate 
of UDP packets is 0.1%-0.5%. 

If we are using MQTT/UDP for regular measurements transmission, it is not a problem
at all - once in 1000 measurements we will loose 1 to 5 packets and it is ok for that
kind of use.

But if we want to use MQTT/UDP for event driven systems (such as On/Off messages for
light switches, for example), we want delivery to be absolutely reliable, with no
packet loss at all.

It is not really hard to achieve. Lets suppose that sending party sends ```PUBLISH```
message with non-zero QoS field, receiver replies with ```PUBACK``` message and if
sender gets no ```PUBACK``` in a reasonable time, such as 100 msec, it resends message.
If there is no ```PUBACK``` again, message repeats with increasing interval up to some
10-20 seconds. If network is not completely down, second message will do the job with
probability of 99.999%.

It's ok, but... (there's allways some 'but'!) we really do not know how many receivers 
we have on the network. MQTT/UDP is broadcasting, and listeners can come and go.

We can try to keep list of known listeners on each sending node and wait for all of them
to acknowlenge each message, but we want to keep MQTT/UDP really simple. Is there any idea
that can bring delivery reliability to a higher level but keep basic MQTT/UDP node 
implementation simple?

Well, yes.

## Step one - QoS of receiver

Do we have to try hard delivering message to all the listeners on the network?
Maybe not. Receivers are different. Some of them are relevant to our main task, 
some not. We can distinguish them by setting maximum level of ```PUBACK``` packet
QoS field for each listener. If it is a main IoT/smarthome hab which is a main
processor of our message, we will give it right to answer with ```PUBACK``` packet
with QoS field == 3, other nodes will answer with QoS 2 and sender node will wait 
just for ```PUBACK``` with QoS == 3 to decide that message is delivered.

If we will come this way we can even define different levels of QoS for different 
topics on different listeners. Each listener acknowledges with a higher level of
QoS just topics it really relies on.

To prevent sender from resending messages forever if main listener is gone, we can
stop resend on getting few ```PUBACK``` messages of lower QoS level. For example,
we will treat one level 3 ```PUBACK``` as final acknowledge, or three level 2
```PUBACK``` packets.

This logic is sufficient if we can decide that one listener for each topic is critical
and others are not. Parcitcally it will bring really high level of reliability, but
what if we need to be really sure that **all** listeners will get message with probability
of 1?

## Let the broker come

Oh, my. Do I say thar brokerless MQTT/UDP protocol needs a broker?

<TO BE FINISHED>
