# Persistent Check
## Description
This will jump through the arrays inside the NAT table looking for the specific target. It will not stop until it finds a match or a dead end (hash collision finds a free space in the NAT without finding the target). This function uses [NATHashAvoidance](./NATHashAvoidance.md) to get the next Hash jump and [NATPerfectMatch](./NATPerfectMatch).

---
```mermaid
flowchart TD
    Start[["PersistentCheck(sip, dip, spt, dpt, udp, hash)"]] --> Create[["CreateNatIndex(sip, dip, spt, dpt, udp, hash)"]]
    Create --> CheckAlive{"if state != dead or free"}
    
    CheckAlive -- "true<br/>(State is alive)" --> Match[["NATPerfectMatch(hash[index], properties)"]]
    CheckAlive -- "false<br/>(State is either dead or free)" --> CheckFree{"if state = free"}
    
    Match -- "yes (FOUND)" --> RetFound(["return index"])
    Match -- no --> Avoid[["NATHashAvoidance(index, CollisionN, hash)"]]
    
    CheckFree -- yes --> SetNeg1["index = -1"]
    SetNeg1 --> RetNotFound(["return index"])
    CheckFree -- no --> Avoid
    
    Avoid --> CheckNeg1{"is? -1"}
    CheckNeg1 -- yes --> RetExhausted(["return -2"])
    CheckNeg1 -- no --> CheckAlive
```
---
>[!NOTE]
>This currently doesn't use the nexthash or prevhash entries in. Mainly because this ensures that it will either return -1 (no slot available) or the slot we are looking for.
