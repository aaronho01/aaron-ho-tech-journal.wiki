## Summary
In this lab, I configured VLANs on Cisco switches to segment network traffic across multiple floors, demonstrating how VLANs create logical separation even on the same physical network. To create VLANs on a switch, I navigated to the Config tab, selected VLAN Database, and added each VLAN by entering its number and name, such as VLAN 10 named ENG. To configure an interface as an Access port, I went to the Config tab, selected the specific interface like FastEthernet 0/1, and assigned it to a VLAN by changing the VLAN number in the Access Port configuration section. To configure an interface as a Trunk port, I selected the interface like GigabitEthernet 0/1, changed the mode to Trunk, and added the VLANs that should be allowed to pass through by checking the appropriate VLAN numbers.

## Key Commands
+ [[ping]]

## Results
<img width="1919" height="1199" alt="Screenshot 2025-11-06 000625" src="https://github.com/user-attachments/assets/c8f25ada-88be-4af4-aba5-d8bcabd54ba5" />
