# Main
## Description
The main loop that runs EVERYTHING. This captures a batch of 64 and uses vector processing. Loading the function to memory and running each packet through it rather than loading the function over and over again enhances performances exponentially. However, I ensured that I reduced the if statements as little as possible and used branchless filtering to reduce CPU usage and allow the CPU to predict what the result is!

---
## Main Loop (`Main()`)
*Vectorized 64-packet batch processing pipeline engineered for branchless SIMD execution—eliminating branch mispredictions across header validation, route lookups, NAT dispatch, fragmentation, and egress queueing.*

```mermaid
flowchart TD
    Start[["Main()"]] --> InitBatch["Create byte[] array of len 64.<br/>make byte[0] a valid value<br/>Create bytecheck[] len 64<br/>loglist[]<br/>Time = 0<br/>set all bytecheck[1] to 0x0 right now<br/>set all actionlist to 0"]
    
    %% Stage 1: Batch Ingestion
    InitBatch --> Detect{"Detect<br/>incoming<br/>Packet"}
    Detect -- yes --> SaveByte["Save to byte array"]
    SaveByte --> IncTime["Time ++"]
    Detect -- no --> IncTime
    
    IncTime --> CheckBatch{"Time hit max<br/>time or byte<br/>reach limit"}
    CheckBatch -- no --> Detect
    
    %% Stage 2: Vectorized Header Check
    CheckBatch -- yes --> InitCheck["<i>Mass check the bytes</i><br/>index = 1"]
    InitCheck --> SetCheck["checkbyte[index] =="]
    SetCheck --> CallDrop[["Droptest(byte[])"]]
    CallDrop --> LogBad["<i>Add bad ip headers to the log list</i><br/>tempbyteflip = 1 - checkbyte[index]<br/>loglist[index] = tempbyteflip * byte[index]"]
    LogBad --> EndCheck{"is index >=<br/>byte.len?"}
    EndCheck -- no --> IncCheck["index++"]
    IncCheck --> SetCheck
    
    %% Stage 3: Vectorized NID Route Lookup
    EndCheck -- yes --> InitNID["<i>NID for loop</i><br/>index = 1<br/>create actionlist[] len 64"]
    InitNID --> NewNID["new NID class ="]
    NewNID --> CallNID[["GetNID(byte[index]*by<br/>techeck[index])"]]
    CallNID --> ApplyNID["actionlist[NID,index] = NID.action<br/>edit packet with NID.MAC"]
    ApplyNID --> EndNID{"is index >=<br/>byte.len?"}
    EndNID -- no --> IncNID["index++"]
    IncNID --> NewNID
    
    %% Stage 4: NAT Dispatch Loop
    EndNID -- yes --> InitNAT["index = 1"]
    InitNAT --> CheckAct{"is actionlist<br/>[index] == 1"}
    CheckAct -- no --> NextNAT{"is index ><br/>actionlist.len"}
    
    CheckAct -- yes --> CheckSYN{"is TCP SYN<br/>bit?"}
    
    %% New TCP SYN Connection Path
    CheckSYN -- "yes<br/><i>(New connection, create NAT)</i>" --> CallNewNAT[["NewNatIndex(sip, dip,<br/>spt, dpt, udp, hash)"]]
    CallNewNAT --> CheckNewNeg1{"is -1?"}
    CheckNewNeg1 -- yes --> DropNew["drop packet"]
    DropNew --> NextNAT
    
    CheckNewNeg1 -- no --> BuildNAT["new natclass<br/>srcip = sip<br/>srcprt = spt<br/>dstip = dip<br/>dstprt = dpt"]
    BuildNAT --> CheckUDPProto{"udp == 1?"}
    
    CheckUDPProto -- "yes (UDP)" --> SetUDP["time + nat as expiration time of<br/>CONSTANT TIME ADDITON<br/>natclass.state = time<br/>natclass.protocol = udp"]
    CheckUDPProto -- "no (TCP)" --> SetTCP["natclass.state = CONSTNATTIME<br/>natclass.protocol = tcp"]
    
    SetUDP --> CommitNAT["add to NAT<br/>add reverse NAT<br/>update headers<br/>continue"]
    SetTCP --> CommitNAT
    CommitNAT --> NextNAT
    
    %% Existing Connection / UDP Check Path
    CheckSYN -- "no<br/><i>(Old connection check NAT or UDP)</i>" --> CallPersist[["PersistentCheck(sip, dip,<br/>spt, dpt, udp, hash)"]]
    CallPersist --> CheckNeg2{"is -2?"}
    CheckNeg2 -- "yes<br/><i>(Error: NAT full)</i>" --> DropFull["drop packet"]
    DropFull --> NextNAT
    
    CheckNeg2 -- no --> CheckPersNeg1{"is -1?"}
    CheckPersNeg1 -- no --> FoundNAT["nat found<br/>load all the deets onto it and continue"]
    FoundNAT --> NextNAT
    
    CheckPersNeg1 -- yes --> CheckIsUDP{"is UDP?"}
    CheckIsUDP -- no --> DropInvalid["drop packet"]
    DropInvalid --> NextNAT
    CheckIsUDP -- yes --> CallNewNAT
    
    NextNAT -- no --> IncNAT["index ++"]
    IncNAT --> CheckAct
    
    %% Stage 5: Fragmentation & Queueing
    NextNAT -- yes --> InitFrag["index = 1<br/>create queue"]
    InitFrag --> AddL2["append l2 header onto the packet with<br/>details"]
    AddL2 --> CallFrag[["Fragment(MTU,byte[])"]]
    CallFrag --> PushQ["add each to queue"]
    PushQ --> CheckFragEnd{"is index =<br/>batch.len"}
    CheckFragEnd -- no --> IncFrag["index ++"]
    IncFrag --> AddL2
    
    %% Stage 6: Egress Drain & Outer Loop Return
    CheckFragEnd -- yes --> CheckQEmpty{"is queue<br/>empty?"}
    CheckQEmpty -- no --> PopSend["pop<br/>add l2 and l3 checksum<br/>send it"]
    PopSend --> CheckQEmpty
    CheckQEmpty -- yes --> InitBatch

    style SetTCP fill:transparent,stroke:#8957e5,stroke-width:2px
```
---
>[!NOTE]
>Needs a lot of refining as there are a few edge cases I'd like to address. And the workflow won't fully work as there are some functions taking in the wrong data type.
