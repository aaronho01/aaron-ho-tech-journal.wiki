## Summaries
+ [[Memory Partitioning]]
+ [[Virtual Memory]]
+ [[Paging]]
+ [[Memory Management Requirements]]
+ [[Segmentation]]
+ [[Windows Disk Caching]]
+ [[Windows Memory Monitoring]]
+ [[Memory Module Compatibility]]

## Definitions
+ [[RAM]]
+ [[Pages]]

## Questions
Based on the number of applications you typically run and the amount of physical RAM on your system, do you think your personal computer should use a larger or smaller page file?
+ With my 32GB of RAM, I definitely think I could use a smaller page file than the Windows default. Most of the time when I'm running multiple applications - maybe Chrome with 20+ tabs, Visual Studio Code, Discord, and Spotify - I rarely see my memory usage go above 16GB. I've actually set my page file to around 4GB instead of the default 48GB that Windows wanted to use. For my typical workflow, the physical RAM handles everything just fine, so I don't need much virtual memory backup.  
  
Have you ever had issues with a program using excessive amounts of memory or disk space and slowing down your computer? If so, how did you identify and solve the problem? 
+ I actually did run into this problem a few months ago! Spotify was eating up about 24GB of RAM, which was crazy. I first noticed it when my laptop started getting sluggish when switching between applications. I opened Task Manager and saw Spotify at the top of the memory usage list. Turned out it was related to my large local music library - I had downloaded a ton of playlists for offline use. I ended up clearing Spotify's cache from the AppData folder and reducing the amount of offline content I had synced. After that, it went back to using a normal 200-300MB of RAM.  
  
Talk about your experience with using flash memory (for example, USB flash drives) in the past. Do you think making hard drives out of flash memory rather than spinning disks would be a good decision?
+ I've been using those 256GB flash drives mainly for storing files between my laptop and school computers, and for making bootable OS installers when I mess around with different Linux distros. Honestly, fast flash storage is pretty much all I've ever known - my laptop came with an SSD and most of the USB drives I've used have been reasonably quick. I don't really have much experience with the old slow mechanical drives that people talk about, since by the time I was old enough to have my own computer, SSDs were already pretty standard. From what I can tell though, SSDs are definitely better than spinning hard drives - everything loads instantly and I've never had reliability issues with my flash drives or SSD. The main downside is just that flash storage costs more per GB, but for most things I do, the speed is totally worth it.