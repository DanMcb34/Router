# NAT Perfect Match
## Description
This was made because I knew the NATs would take a lot more than a simple equation to check if they are equal. So I made this function to avoid repeating myself.

---
```mermaid
flowchart TD
    subgraph MatchGroup [" "]
        Start[["NATPerfectMatch(nat1, nat2)"]] --> Check{"nat1 = nat2?"}
        Check -- no --> False(["return false"])
        Check -- yes --> True(["return true"])
    end

    style MatchGroup fill:transparent,stroke:#8957e5,stroke-width:2px
```
---
