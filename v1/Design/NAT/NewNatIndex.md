# New Nat Index
## Description
This will be used to create a new entry in the NAT table. By first creating a starting hash using [CreateNatIndex](./CreateNatIndex.md) and then checking its free OR finding the next free space using [NATHashAvoidance](./NATHashAvoidance.md)

---
```mermaid
flowchart TD
    Start[["NewNatIndex(sip, dip, spt, dpt, udp, hash)"]] --> Create[["CreateNatIndex(sip, dip, spt, dpt, udp, hash)"]]
    Create --> Avoid[["NATHashAvoidance(index, CollisionN, hash)"]]
    Avoid --> Return(["return index"])
```
---
