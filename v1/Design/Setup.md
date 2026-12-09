# Setup WIP
## Description
First function that will run. This will setup the global constants and variables that I need to reference constantly. Will pull all details from its setup file, this allows the code to be almost an image. Furthermore a different script can be used to edit the router.

---
```mermaid
flowchart TD
    Start(["Router Start()"]) --> Constants["<b>--Global Constants</b><br/>GOODIPSTATE = 0x0<br/>BADIPSTATE = 0x1<br/>ROUTERIP"]
    Constants --> Variables["<b>--Global Variables</b><br/>L2HEADER ="]
    Variables --> Sockets["Socket Connections<br/>Promiscuous mode"]
    Sockets --> Main[["Main"]]
    Main --> Main
```
---
>[!NOTE!]
>Very work in progress, Right now all that is setup is the GOODSTATEIP and BADSTATEIP, this is used to keep track of which IP has passed or failed the RFC L3 header check. Without this I would have to stop the entire workflow to edit my batch, which would slow down performance.
