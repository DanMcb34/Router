# NAT Hash Avoidance
## Description
This runs a MAXIMUM of 10 times before causing an error. This will first check the hash index its been given by looking at the slot in the NAT table and check if its free. It will repeat until it finds a free slot. This uses the function [RotationalPrime](./RotationalPrime.md) to calculate the next hash and [NATPerfectMatch](./NATPerfectMatch.md) to ensure the NATs are equal.

---
```mermaid
flowchart TD
    Start[["NATHashAvoidance(index, CollisionN, hash)"]] --> Init["failindex = 0<br/><i>// MAXNATCHAIN = 10 (global constant)</i>"]
    
    Init --> CheckMax{"failindex >= MAXNATCHAIN ?"}
    
    CheckMax -- yes --> Log[/"Log"/]
    Log --> FailIndex["index = -1"]
    FailIndex --> Return(["return index"])
    
    CheckMax -- no --> CheckFree{"is hash[index].state == free?"}
    
    CheckFree -- yes --> Return
    CheckFree -- no --> CheckMatch[["NATPerfectMatch(hash[index], currentpacket)"]]
    
    CheckMatch -- yes --> Return
    CheckMatch -- no --> Rotate[["RotationalPrime(index, CollisionN, hash)"]]
    
    Rotate --> IncFail["failindex++"]
    IncFail --> CheckMax
```
---
>[!NOTE]
>If the function repeats 10 times or more, an error will occur and this will be logged.
