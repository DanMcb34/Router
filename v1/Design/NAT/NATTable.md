# Network Address Translation Table
## Description
This is how I will store each NAT. For my 5 tuple NAT tracking. This uses my own hashing algorithm which will take the source IP, source port, destination IP, destination port and protocol (order matters) and convert it into a hash which will directly reference a entry in this table and a valid port number. With way more IPs then ports we will absolutely run into collisions, so when that occurs we run the hashing algorithm again and place that hash in the next hash slot. then move to the new place and reference the previous hash in the prevhash slot. This creates an array of hashes inside the array table for quick lookups.

---
| Field | Port `0` | Port `1` | Port `2` | Port `3` | Purpose |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`n = port`** | `0` | `1` | `2` | `3` | External translated port (direct array index) |
| **`state`** | `free` | `expiration` | `dead` | `expiration` | Slot lifecycle state (`free`, active/TTL `expiration`, or `dead`) |
| **`srcip`** | `0` | `3245234` | `0` | `6345122` | Internal client IPv4 address (stored as integer) |
| **`srcprt`** | `0` | `22` | `0` | `25` | Internal client source port |
| **`dstip`** | `0` | `456453` | `0` | `4567345` | External destination IPv4 address |
| **`dstprt`** | `0` | `80` | `0` | `445` | External destination port |
| **`protocol`** | `0` | `udp` | `0` | `tcp` | Transport protocol (`TCP` / `UDP`) |
| **`prevhash`** | `-1` | `3` | `-1` | `60` | Previous port index in the hash collision chain (`-1` = none) |
| **`nexthash`** | `-1` | `30` | `-1` | `1` | Next port index in the hash collision chain (`-1` = none) |
---
