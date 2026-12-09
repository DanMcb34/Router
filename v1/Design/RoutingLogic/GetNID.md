# Get Network ID
## Description
Extract the Network ID class from the routing tree. The routing tree is a 32 bit long tree with its nodes as 1 or 0. This will perfectly include every single possible combination of IPv4. We compare each bit of the targeted IP with each node, directing us down our routing table. Eventually we will either hit the exact IP we are looking for OR the end of the routing table (when the routing table has no nodes) in which we will fallback to the last collected NID.

---
```mermaid
flowchart TD
    Start[["GetNID(byte[] ip)"]] --> Init["ipbit = Convert ip to long list of bits 1 and 0<br/>NID = null<br/>counter = 0"]
    Init --> LoadTree[["tree = LoadRoutingTree()"]]
    LoadTree --> FirstNode["tempnode = treenode[ipbit[counter]]"]
    
    FirstNode --> CheckEnd{"If tempnode = -1"}
    CheckEnd -- yes --> Return(["return route"])
    CheckEnd -- no --> CheckRoute{"If tempnode[3] != null"}
    
    CheckRoute -- yes --> UpdateNID["NID = tempnode[3]"]
    UpdateNID --> Inc["counter ++"]
    CheckRoute -- no --> Inc
    
    Inc --> CheckCounter{"If counter > 32"}
    CheckCounter -- yes --> Return
    CheckCounter -- no --> NextNode["tempnode = tempnode[ipbit[counter]]"]
    NextNode --> CheckEnd
```
---
>[!NOTE]
> First we setup the target IP and the routing table to be searched on.
> Then we will iterate through the entire IP until we find the end of the routing table.
> When at the end, we return NID
> When we find a NID in the routing table, we will save that in NID
> Should be noted that at the very top of the routing table will be the default route, so NID will always have a value.

>[!Warning]
>Move the LoadTree function to Setup and have the routing tree be a global constant
