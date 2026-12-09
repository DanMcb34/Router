# Network ID class
## Description
This will be stored in the routing table and be used to direct traffic where they intend to go.

---
```mermaid
classDiagram
    class NID {
        +byte[] ip
        +byte[] subnet
        +byte[] nextlink
        +bit action
    }
```
---
>[!NOTE]
> Holds the NID, then the subnet id too.
> action holds a binary number, the 2 actions are FORWARD and ___
> Next link holds the IP that the packet is going to need for its action
