## Summary
In this lab I captured and analyzed ARP traffic between my computer and one of my neighboring workstations. I found this lab very intuitive. If I wasn't familiar with you and I wanted to talk to you, I'd probably ask for your name. Address Resolution Protocol is very similar. It's like one computer telling another it's name and asking for one in return. I've used Wireshark a bunch before, so navigating the interface was not difficult.

## Key Commands
+ [[arp -d]]
+ [[arp -a]]
+ [[ping]]

## Results
<img width="768" height="420" alt="unnamed" src="https://github.com/user-attachments/assets/0e4d13ef-8048-4b14-a055-527af972e6c6" />



## Problems
Originally, we were supposed to do this lab on our Windows 10 VMs, but there was a problem with connecting to the network using a Bridged connection. We were also supposed to ping the Default Gateway and analyze the ARP captures that way, but without administrative permission we were unable to clear the ARP cache and therefore unable to complete the lab in this manner.