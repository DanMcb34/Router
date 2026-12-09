# Routing Tree
## Description
This is a rough idea on how the routing tree works, this was more for me as I created this from scratch.

---
```mermaid
flowchart TD
    Root(("Root (Bit 0)")) --> B1["1..."]
    Root --> B0["0..."]
    
    B1 --> N9["9..."]
    B1 --> N4a["4..."]
    N4a --> N2a["2..."]
    
    N9 --> N2b["2..."]
    N2b --> Match1["<b>NID Match Found</b><br/><i>(Cached as current best route)</i>"]
    
    Match1 --> Leaf1(["End of Branch<br/><i>Stops here & returns NID</i>"])
    Match1 --> N4b["4...<br/><i>(More specific subnet exists)</i>"]
    N4b --> Match2["<b>More Specific NID Found!</b><br/><i>Overrides previous NID</i>"]

    style Match1 fill:#1f6feb,stroke:#58a6ff,color:#ffffff
    style Match2 fill:#238636,stroke:#3fb950,color:#ffffff
    style Leaf1 fill:#30363d,stroke:#8b949e,color:#ffffff
```
---
>[!NOTE]
>All of this will be in binary but I used the 192/8 to help me visualise it
