## Summary
In this lab, I explored inter-VLAN routing by implementing the "router on a stick" configuration, which uses sub-interfaces on a single router interface to enable communication between different VLANs. I learned how to configure and troubleshoot sub-interface encapsulation settings to allow PCs on separate VLANs to communicate with each other through the router acting as their default gateway.

## Key Commands
+ [[ping]]

## Results
<img width="768" height="420" alt="Screenshot 2025-11-07 132407" src="https://github.com/user-attachments/assets/ad6e0097-f9ce-42af-be18-1c2d6efaf91e" />


## Problems
The main problem I encountered had to do with the last instructions in the lab. The lab instructions only tell me to do this to for the ENG subnet, but for some reason I had to do it with all three, changing the '10' in the commands to a '20' or '30' for the corresponding subnet and VLAN. I figured this out eventually, but it took me a bit.