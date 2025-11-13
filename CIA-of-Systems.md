## Readings
+ [[The CIA Triad]]
+ [[Malware Removal]]
+ [[Digital Security Certificates]]
+ [[Firewalls]]
+ [[Whitelists and Blacklists]]
+ [[Demilitarized Zone (DMZ)]]
+ [[NAT/PAT]]
+ [[Remote Access to Network Devices]]
+ [[Wireless Network Security Overview]]

## Guiding Questions
Booting into Safe Mode is valuable for antivirus scans because it loads only the essential system drivers and services needed to run Windows, which means most malware won't be loaded into memory. When malware is actively running in normal mode, it can defend itself by blocking antivirus software, hiding its files, or even corrupting the scan process. In Safe Mode, the malware typically isn't running, so the antivirus can detect and remove infected files without interference. This is especially important for rootkits and other sophisticated malware that deeply embed themselves into the operating system. Safe Mode essentially levels the playing field by preventing the malware from fighting back during removal.  
  
When you browse to an HTTP site over WiFi using WPA2, the communication is only encrypted between your device and the wireless access point or router. WPA2 encrypts the data as it travels through the air, protecting it from anyone trying to intercept the WiFi signal. However, once the data reaches the router, it's decrypted and then sent over the internet in cleartext to its destination. This means your internet service provider, the website server, and anyone with access to the network infrastructure between the router and the destination can see the unencrypted HTTP traffic. The WPA2 encryption only protects the wireless portion of the journey, not the entire communication path.  
  
First, WPA3 or WPA2 encryption protects the wireless traffic by scrambling the data as it travels through the air, making it unreadable to anyone who intercepts the signal without the correct password. Second, disabling WPS (WiFi Protected Setup) improves security because WPS uses a simplified PIN-based connection method that has known vulnerabilities allowing attackers to brute-force their way onto the network much faster than trying to crack the actual WiFi password. Third, implementing MAC address filtering creates a whitelist of approved devices by their hardware addresses, so only devices you've specifically authorized can connect to the network even if someone knows your WiFi password. While MAC addresses can be spoofed by determined attackers, this adds an extra layer of defense that stops casual unauthorized access attempts.