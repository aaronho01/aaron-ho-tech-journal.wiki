## Summary
In this lab, I built a network with two separate networks called Foster and Skiff, connected by a router. I configured IP addresses on a laptop and server, set up the router interfaces to connect the two networks, and tested connectivity by pinging between devices. I then used Packet Tracer's simulation mode to watch HTTP traffic travel between the networks and analyzed the packet details to see MAC and IP addresses. Finally, I learned how to save the router's configuration so it doesn't get lost when the router is powered off.

## How To
+ I enter simulation mode by clicking the stopwatch icon in the bottom-right corner of Packet Tracer. In simulation mode, I can watch packets travel step-by-step through the network by using the Capture/Forward button. I can click on packets in the simulation panel to see detailed information about their contents, including MAC addresses, IP addresses, and protocol information.  
  
+ I save router configurations by going to the Config tab on the router and clicking "Save NVRAM." This saves the current configuration to non-volatile memory so it won't be lost when the router is powered off and back on.  
  
+ Some helpful tips to remember are: the Fast Forward button helps get links back up quickly after powering devices back on, and sometimes the first ping between devices might fail in Packet Tracer, but subsequent pings usually work.

## Results
<img width="768" height="420" alt="Screenshot 2025-09-21 130839" src="https://github.com/user-attachments/assets/161e4198-8b56-44a5-b83b-b35f631fca3f" />


## Key Commands
+ [[ping]]

## Problems
+ It took me a while to figure out what I should be looking for when I was instructed to find and analyze an HTTP packet. I eventually realized I should be looking for activity on port 80, which is a common port for HTTP activity, and for a Layer 7 entry in the details.
