Some features exist in all languages represented in this repository, some 
implemented just in Java or Python. Eventually all features will make it 
to all languages, though.

Here is a table of new things that exist not in all languages.

|     Feature      |     Java      |    Python     |       C       |       Go        |       Lua       |
| ---------------- | ------------- | ------------- | ------------- | --------------- | --------------- |
| Public package   |  No           | Yes           | Won't?        | Not yet         | Yes             |
| TTRs             |  Yes          | Yes           | Yes           | Yes             | Won't?          |
| Signature        |  Yes          | Yes           | Yes           | To be           | Won't?          |
| Throttling       |  Yes          | Yes           | Yes (simple)  | Yes             | Won't?          |
| Passive RConfig  |  Yes          | Client        | Client        | Client          | Client (simple) |
| Active RConfig   |  Yes          | No            | No            | No              | No              |
| Err handler      |  Yes          | Yes           | Yes           | Yes             | No              |
| QoS              |  No           | No            | No            | In progress     | No              |
| Multicast        |  No           | No            | No            | No              | No              |

Lua implementation is supposed to be very simple to run on low memory devices. 
NodeMCU is supposed to be minimal hardware level.

