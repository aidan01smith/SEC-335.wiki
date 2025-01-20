# Overview

This week was not filled with anything too technical -- but rather, we discussed more of the _Ethical_ side of what we will be doing in this class. Everything was fairly basic when it came to assignments and the parts worth noting are: gaining access to our VMs via google remote desktop as well as reviewing the NASA SOP on penetration testing. Going through the rules of the job was very informative and gives a perspective on what the actual role of a Pen. Tester is.

# Class Activities

This is for what we went over in class

Passive Reconnaissance
-

In the first class of the semester, we split off into groups and did an exercise on passive reconnaissance to gain some more knowledge on it. Ultimately, we demonstrated effective use of passive reconnaissance techniques by gathering information about the target's network, applications, security infrastructure, and personnel. This approach avoided direct interaction with the target, relying instead on public data and tools like theHarvester, Netcraft, Metagoofil, and Google Dorking.

Our target for experimenting on passive reconnaissance was my old employer, Rock Spot Climbing which was fairly interesting to do since I didn't know some of the information (like IPs and emails) would be so easy to acquire. 

We used the tool theHarvester with the command in a Kali terminal:

`
theHarvester -d rockspotclimbing.com -b all > output.txt
`

Next, we leveraged [Netcraft's Site Report](https://sitereport.netcraft.com/) to identify technologies and security systems.