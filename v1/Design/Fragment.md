# Fragment
## Description
This will fragment the packets. Very much a get it working function. Loads of issues already detected and will be fixed in the next version.

---
```mermaid
flowchart TD
    Start[["Fragment(MTU, byte[])"]] --> Init["new byte[][]<br/>byte[] l2<br/>byte[] l3<br/>pointer = 0"]
    
    Init --> CheckMTU{"if len(byte[]) - pointer < MTU"}
    
    CheckMTU -- yes --> FinalFrag["append to byte[][]<br/>l2, l3(EDIT WITH CHECKSUM)<br/>byte[pointer, len(byte[])]"]
    FinalFrag --> Return(["return byte[][]"])
    
    CheckMTU -- no --> ChunkFrag["append to byte[][]<br/>l2, l3(EDIT WITH CHECKSUM)<br/>byte[pointer, pointer + MTU]<br/>pointer + MTU"]
    ChunkFrag --> CheckMTU
```
---
>[!NOTE]
>DF flag will not work here. And I need to account for fragment offset.
