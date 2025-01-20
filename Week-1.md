# Overview

This week was not filled with anything too technical -- but rather, we discussed more of the _Ethical_ side of what we will be doing in this class. Everything was fairly basic when it came to assignments and the parts worth noting are: gaining access to our VMs via google remote desktop as well as reviewing the NASA SOP on penetration testing. Going through the rules of the job was very informative and gives a perspective on what the actual role of a Pen. Tester is.

# Class Activities

This is for what we went over in class

Passive Reconnaissance
-

In the first class of the semester, we split off into groups and did an exercise on passive reconnaissance to gain some more knowledge on it. Ultimately, we demonstrated effective use of passive reconnaissance techniques by gathering information about the target's network, applications, security infrastructure, and personnel. This approach avoided direct interaction with the target, relying instead on public data and tools like theHarvester, Netcraft, Metagoofil, and Google Dorking.

Our target for experimenting on passive reconnaissance was my old employer, Rock Spot Climbing which was fairly interesting to do since I didn't know some of the information (like IPs and emails) would be so easy to acquire. 

### We used the tool theHarvester with the command in a Kali terminal:

`
theHarvester -d rockspotclimbing.com -b all > output.txt
`

This command gave us an entire list of IPs of the various hosts that are owned by the domain

![image](https://github.com/user-attachments/assets/725fd0bc-6005-4d34-be84-d7e41ae32f0d)


Next, we leveraged [Netcraft's Site Report](https://sitereport.netcraft.com/) to identify technologies and security systems.

### Here's what we discovered: 

* Applications Used:

```
    Shopify (supports the gym's ticket/store system)
    Widget
    Cloudflare
```

* Security Systems Used:

```
    SSL
    Cloudflare
    UTF-8 (character encoding)
    TLS
```

We also discovered some targets that could be used for social engineering through theHarvester.

![image](https://github.com/user-attachments/assets/a7c53c6e-49b3-448b-8d9e-6f771d9412d3)

We were easily able to look up who some of these people are on [LinkedIn](https://www.linkedin.com/) and figure out where they are from and what positions they are employed into in Rock Spot Climbing. 

