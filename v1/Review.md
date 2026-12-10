# V1 Review

## How V1 Went

Looking at my flowcharts, I can see a ton of issues and edge cases. But I can also see loads of improvements I've made to my actual coding style. I can clearly see how I'm understanding the CPU more and what works well for performance and what doesn't. With these changes I've made a vectorized factory rather than a simple filter machine.

My aim for this project was to take what I've learnt throughout and put it to the test. Throughout studying for Network+ I became increasingly less threatened by network devices. A year ago a router seemed like something made by professionals only and yet here I am constructing the skeleton of what will be my Home lab. RFC was a huge worry for me during Network+, through my studies now I can see its just a Wiki for tech nerds. Used to make everything high performance and standardised.
I restricted myself to only using what I've learnt from Network+ and the RFC page. Which after completing the flowcharts, I now realise how many "original ideas" were just in the RFC all along.


## What Went Well

- **64-Packet Vectorized Batching:** Capturing 64 packets, loading a function to memory and then performing said function to each packet, attempting to have as little edge cases as possible. This was my first major leap. Jumping from OOP and ensuring each case has its own unique result, to trying to pack everything into the same result. Made coding far more interesting to me and really sparked life back into what I used to love. During college Maths became my most hated subject. But here, the seemingly useless equations became required.
- **Binary Tree Routing Decisions and LPM:** Constructing a giant tree of all NIDs and using LPM to search for the target route.
- **NAT Chains:** Linking NATs together by ensuring each NAT keeps the previous hash collision and the next hash collision in its object. This allows someone searching the NAT to quickly jump until the next available space, rather than slowly doing the algorithm over and over again.
- **Circular Prime Collision avoidance:** A perfect way to preserve hash entropy in O(1) CPU cycles.

## Known Issues and wanted improvements
### Lack of code
Plan to complete after CEH

### DropTest sending the wrong flag. 
GoodIPs get given a 0 which causes any further calculations to be times by 0. Should be the other way round

**FIX:** Swap the values for GOODIPSTATE and BADIPSTATE

### Some functions fail to comply with GOODIPSTATE
Some functions don't * their index by the current IPSTATE which would point to index = 0, which is a known safe placeholder packet in each batch

**FIX:** Times index by IP state in each function

### > and < flipped round
A few if statements have the grt sign and lt sign the wrong way round. 

**FIX:** Double check before coding them in.

### DF is not a thing
I haven't setup Don't Fragment so the fragment function will just fragment no matter what

**FIX:** Setup edge case that detects when packet is bigger than MTU and DF is enabled

### No ICMP messages
Haven't properly setup the ICMP messages

**FIX:** Add proper ICMP messages

### No way to change the config files
I haven't added a CLI to change and edit the router. So currently you have to just edit the file it reads

**FIX:** Add a CLI

### TCP SYN and TCP SYN ACK treated the same
I used TCP SYN flag to detect for when a new connection has been setup, but failed to check if ACK is enabled too.

**FIX:** Detect for SYN ack
