# Activate NAT Cleaner
## Description
The NAT is now full. But most of the connections are actually dead. So I made this function to determine the actual true state of the connection and to clean up any dead ones

---
#### 4.8 NAT Table Garbage Collector (`ActivateNATCleaner`)
*Sweeps the NAT table to expire timed-out sessions into `dead` tombstones, then safely reclaims dead chains backward via `prevhash` only once the tail (`nexthash = -1`) is dead—preventing orphaned downstream links.*

```mermaid
flowchart TD
    Start[["ActivateNATCleaner(NATTable)"]] --> Init["index = 0<br/>freenat = nat class that is completely empty<br/><i>// MAXNATCHAIN = 10 (global constant)</i>"]
    
    Init --> CheckEnd{"if index >= NATTable.length"}
    CheckEnd -- yes --> Return(["return"])
    CheckEnd -- no --> CheckDead{"if NAT[index].state = dead"}
    
    %% Active entry expiration branch
    CheckDead -- no --> CheckExp{"<i>Check Expiration Time</i><br/>if NAT[index].state < currenttime"}
    CheckExp -- no --> IncIndex["index ++"]
    CheckExp -- yes --> MarkDead["NAT[index].state = dead"]
    MarkDead --> IncIndex
    
    %% Dead entry tail-reclamation branch
    CheckDead -- yes --> CheckTail{"if NAT[index].nexthash = -1"}
    CheckTail -- no --> IncIndex
    CheckTail -- yes --> InitFailsafe["failsafe = 0"]
    
    InitFailsafe --> WalkBack["nextlookup = nat[nextlookup].prevhash<br/>nat[prevlookup] = freenat<br/>prevlookup = nextlookup"]
    
    WalkBack --> CheckFailsafe{"if failsafe > MAXNATCHAIN"}
    CheckFailsafe -- yes --> Log[/"Log"/]
    Log --> IncIndex
    
    CheckFailsafe -- no --> CheckPrevDead{"if nat[nextlookup].state = dead"}
    CheckPrevDead -- yes --> IncFailsafe["failsafe ++"]
    IncFailsafe --> WalkBack
    CheckPrevDead -- no --> IncIndex
    
    IncIndex --> CheckEnd
```
---
>[!NOTE]
>This uses the prevhash and nexthash entries to walk up and down the table. This is very very important because if we iterate through the hash table and delete any dead states we might split the arrays apart. So I ensure I only delete the very last node of each array, continuing up the chain until a active session has been found. This keeps the chain intact and clears up the max amount of states.
