Some features exist in all languages represented in this repository, some 
implemented just in Java or Python. Eventually all features will make it 
to all languages, though.

Here is a table of new things that exist not in all languages.

|     Feature      |     Java      |    Python     |       C       |       Lua       |
| ---------------- | ------------- | ------------- | ------------- | --------------- |
| Public package   |  No           | Yes           | Won't?        | Yes             |
| TTRs             |  Yes          | Yes           | Yes           | Won't?          |
| Signature        |  Yes          | Yes           | Yes           | Won't?          |
| Throttling       |  Yes          | Yes           | Yes (simple)  | Won't?          |
| Passive RConfig  |  Yes          | Client        | Client        | Client (simple) |
| Active RConfig   |  Yes          | No            | No            | No              |
| Err handler      |  Yes          | Yes           | Yes           | Won't?          |
| QoS              |  No           | No            | No            | No              |
| Multicast        |  No           | No            | No            | No              |

Lua implementation is supposed to be very simple to run on low memory devices. 
NodeMCU is supposed to be minimal hardware level.
It is possible that there will be 2 levels of Lua library, one with all possible
functionality, and one reduced.
