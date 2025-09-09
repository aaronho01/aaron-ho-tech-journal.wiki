## Summary
In this lab I captured ICMP traffic between my workstation and the default gateway with Wireshark to better understand MAC addresses.

## Key Commands
+ [[ipconfig /all]]
+ [[ping]]

## Results
<img width="768" height="420" alt="Screenshot (9)" src="https://github.com/user-attachments/assets/6a372677-8375-485a-83aa-8a11954b6ca1" />

## Problems
I initially didn’t know what an “NIC” was or how to identify it on my system. I eventually figured out NIC stands for Network Interface Card. Your NIC is the hardware (or virtual) interface that connects your machine to a network (Ethernet port or Wi-Fi adapter). Knowing this, I just found the Physical Address listed when I used the command ipconfig /all.