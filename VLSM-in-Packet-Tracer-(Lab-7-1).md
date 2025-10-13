## Summary
In this lab, I used Cisco's Packet Tracer to build a network from scratch, designating a certain amount of hosts to 5 different subnets under one network.

## Results
<img width="1919" height="350" alt="Screenshot 2025-10-13 140223" src="https://github.com/user-attachments/assets/0d4bb5bc-2586-48d7-a63c-68084f91afa5" />

## Key Commands
+ [[ping]]

## Problems
I felt I had configured everything perfectly, so I was frustrated when my packets kept dropping/failing when they tried to pass the router to get to the subnets connected to the other router. It took me a lot of time and research to realize I needed to set up an ip route so that the two routers could see each other's subnets.