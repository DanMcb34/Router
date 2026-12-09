# V1 Description

### Introduction
This was my first ever attempt in making a router so I fully expected to make loads of errors, hit edge cases and get loads of headaches. However, turns out I actually really enjoyed focusing on specific bits and understanding what the CPU preferred. Discovering what allowed for the best performance really changed how I code. Comparing my previous project (DHCP) I can already see how much I've grown - I can barely look through my DHCP code without feeling ill. 
My favourite part was implementing batch processing. This changed my thinking from, creating a filter machine to creating a factory. I reduced if statements as much as possible and preferred using maths instead. It was tough! The hardest part was trying to figure out what is actually more efficient. I refrained from using research as much as possible and instead tried using what I've learned from studying for Network+.

## Modules

### Start()
[Flowchart](./Design/Setup.md)

**Logic:** This will read from a bunch of configuration files setting up the constant and global variables. This strips the code from any hardcoded values and makes it much quicker to setup and run. I do intend to use this on a VM so adapting to different environments will be a challenge and config files will help with that.

### Main()
[Flowchart](./Design/Main.md)

**Logic:** This collects raw frames in batches of 64 packets (unless it times out). Then it will pass the entire batch through 1 function at a time. Starting with the header validation. This is done as to ensure 1. The packet is safe to be processed and 2. the packet is RFC compliant (RFC 1812). Route resolution follows, which uses a Longest Prefix Match by walking through a 32 bit binary prefix trie until a Network ID has been found. Also ensuring that its the most detailed NID by continuing to walk until the trie ends and falling back to the last NID found. Then comes the NAT decision making section. It takes the NID and takes the action and decides whether NAT needs to get involved. For a home router, most of the time its a yes. Finally it finishes up by performing fragmentation when needed and completing the correct checksums.

### DropTest
[Flowchart](./Design/DropTest.md)

**Logic:** A long list of if statements that will confirm that the current IP packet is RFC 1812 and RFC 791 compliant BEFORE any decisions occur. This checks: 2/3 frame bounds, IPV4 header checksums, version number, minimum header length and total payload length consistency. Due to vector processing, I decided to flag the IPs that are bad and log them in the main loop. This does mean I have to constantly check before each function. However this should be simple as bad IPs are flagged with either a 1 or 0, which will allow for an easy mathematical operation to occur which could be used to skip a loop in a function.

### Routing Logic
[Folder](./Design/RoutingLogic)

**Logic:** This uses a massive 32 bit long tree. Mapping out every single possible IP. Each node is either a 1, or a 0 and by the time you reach the final leaf, you will have constructed a 32 binary number which represents a IPv4 address. A node may also have a NID class attached to it. This is when the IP created matches a Network ID of a valid route the router can take. To search for a NID, you take you target IP and follow the trail of 1s and 0s until you find a NID, in which you add it to your memory and keep going. Each query of the binary tree will take you to the very end of the tree. However, the binary tree will be stripped down so it only contains valid routes. At the root of the tree will also be the default route, so each query will start with collecting the NID of the default route and saving it to its memory. Ensuring that at the very least the router will be able to send it somewhere.

### NAT
[Folder](./Design/NAT)

**Logic:** This uses around 7 functions to track every connection passing by the router. It uses a NAT table to keep track which has a one to one relationship with the amount of ports the router has to give. A session can be found in O(1) lookup time due to the 5 tuple hashing algorithm I created. After performing a calculation with the, src IP, dst IP, src Port, dst Port, and protocol, you can instantly find exactly what port the connection is using. However, a hashing algorithm will have collisions. So in preparation of that I made a algorithm that uses bitwise XOR shifts and binary rotation to properly shuffle and distribute the connections around. This takes the current hash as an input and performs said calculation. In order to keep track of the chain, inside each NAT entry contains the walking variables: prevhash and nexthash. Together these form an array of NATs inside my NAT table allowing for quick lookups and preventing the chain from being broken when clean-up occurs. Each session is tracked using state slots. Either being a time integer of when the session will close, a dead state saying the session has been shut down or a free state saying the session is not being used. Its important to keep track of the dead states as deleting them randomly may break the chain of NATs causing a session to be lost. Another function will sweep up the NAT table looking for any entries that are both dead and have a nexthash value of -1, suggesting that there are no further NATs in the chain. This cleaner function will reset this NAT back to an empty slot, it will then chain backwards along this line of NATs using prevhash until finding a NAT in use. Before continuing up the NAT index as normal.

**Changes and Previous models:** Using SAST I determined the need for prevhash and nexthash and the importance of keeping the NAT chains alive. Without this it would cause a bug known as "Open Addressing Deletion Bug" where when a cleaner randomly deletes any dead states and then a session tries to find its old session. The session will go down the chain and be lost when it finds a free space in the middle of the chain.

Taking a step back to before I made nexthash and prevhash. I had a couple ideas before my NAT table. I was still prioritising small files and small code. This led me to making a quicklookup NAT sheet. This avoids the need of a massive NAT table, and allows for a smaller lookup table too. This led me to realising how slow it would be when the router starts tracking thousands of connections. But I still liked this feature so I tried using it in my cleaner function. Each time a session was created, it gets added to a quicklookup sheet. The cleaner just looks at the sheet and deletes any dead states. I could use my hash avoidance algorithm to quickly check if that state has any chains to it and if it was safe to delete. If it was I can instantly clean it. However, that means for every single connection, I have to run an algorithm. And then when I do delete one, that means another one might be able to be deleted. If I had a massive chain of length "n" it would take me "n" run throughs of the entire list to clean up just that one chain. That would take way to long and my NAT table would fill up too quickly. Furthermore, my data would be in 2 places. Meaning the deleting algorithm would take twice as long. I decided to bite the bullet and opt to add 2 more states to the NAT table, that being nexthash and prevhash.

### Fragment
[Flowchart](./Design/Fragment.md)

**Logic:** Currently this function checks the MTU which would be stored in the routing table making it RFC 1191 compliant. This will then cut the packet down to the correct size. This follows the RFC 791 Max Split by filling each packet as much as possible before adding the correct L3 and L2 headers on. Currently this lacks logic for DF (Don't Fragment) flags.

## RFC Compliance

### RFC 1812
**Definition:** *Defines the mandatory architectural, forwarding, and packet-validation standards that an IPv4 router must follow before routing traffic (specifically Section 5.2.2: IP Header Validation).*

**Applied:** [DropTest](./Design/DropTest.md) ensures all 5 ingress header checks are completed first.

### RFC 791
**Definition:** *Defines the core IPv4 datagram header structure, addressing rules, checksum calculation, and the mechanism for splitting oversized datagrams into smaller fragments to fit network MTUs.*

**Applied:** [DropTest](./Design/DropTest.md) and [Fragment](./Design/Fragment.md) Ensures each IPv4 Header is correct and sliced as per the MTU

### RFC 4632
**Definition:** *Eliminates fixed classful networks (Class A/B/C) in favor of variable-length subnet masks, requiring routers to forward packets using Longest Prefix Match (LPM).*

**Applied:** [Routing Logic](./Design/RoutingLogic) Walks through the 32 bit binary prefix trie bit by bit, this is a LPM search.

### RFC 3022
**Definition:** *Defines Network Address Port Translation (NAPT), allowing multiple private internal hosts to share a single public IPv4 address by translating both IP addresses and transport-layer TCP/UDP port numbers.*

**Applied:** [NAT](./Design/NAT) Using 5 tuple NAT tracking and session management.

### RFC 2663
**Definition:** *Establishes standard NAT architecture terms, address binding lifecycles, session state tracking, and timeout-based port reclamation.*

 **Applied:** [NAT](./Design/NAT) Implements the cleaner function to safely sweep and delete any dead sessions whilst also checking for any ones that have timed out.

 ### RFC 1191
 **Definition:** *Defines how routers enforce per-path Maximum Transmission Unit (MTU) limits along a route rather than assuming a single uniform packet size across all links.*

 **Applied:** [Fragment](./Design/Fragment.md) and [Routing Logic](./Design/RoutingLogic) The NID class will store the MTU required for the link and the Fragment function will ensure each packet applies.

 ### RFC 793
 **Definition:** *Defines connection-oriented transport mechanics, including the 3-way handshake initiated by the TCP SYN control flag.*

 **Applied:** [Main](./Design/Main.md) Inspects the TCP SYN bit to determine whether the session is new or old

### RFC 768
**Definition:** *Defines connectionless, transaction-oriented datagram transport without handshakes or SYN flags.*

**Applied:** [Main](./Design/Main.md) and [NAT Cleaner](./Design/NAT/ActivateNATCleaner.md) Allocates NAT bindings on the first outbound UDP packet and expires idle UDP flows by using a timer.

### RFC 894
**Definition:** *Specifies how IPv4 packets are encapsulated inside Layer 2 Ethernet frames, including destination/source MAC addressing and EtherType framing.*

**Applied:** [Start](./Design/Start.md) [Main](./Design/Main.md) and [Fragment](./Design/Fragment.md) Captures raw Ethernet frames, rewrites next-hop MAC addresses and appends L2 headers and checksums.
