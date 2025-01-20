# Overview

This week was not filled with anything too technical -- but rather, we discussed more of the _Ethical_ side of what we will be doing in this class. Everything was fairly basic when it came to assignments and the parts worth noting are: gaining access to our VMs via google remote desktop as well as reviewing the NASA SOP on penetration testing. Going through the rules of the job was very informative and gives a perspective on what the actual role of a Pen. Tester is.

# Class Activities

This is for what we went over in class

Passive Reconnaissance
-

In the first class of the semester, we split off into groups and did an exercise on passive reconnaissance to gain some more knowledge on it. Ultimately, we demonstrated effective use of passive reconnaissance techniques by gathering information about the target's network, applications, security infrastructure, and personnel. This approach avoided direct interaction with the target, relying instead on public data and tools like theHarvester, Netcraft, Metagoofil, and Google Dorking.

Our target for experimenting on passive reconnaissance was my old employer, Rock Spot Climbing which was fairly interesting to do since I didn't know some of the information (like IPs and emails) would be so easy to acquire. 

### Target and Network Analysis

We used the tool theHarvester with the command in a Kali terminal:

`
theHarvester -d rockspotclimbing.com -b all > output.txt
`

This command gave us an entire list of IPs of the various hosts that are owned by the domain

![image](https://github.com/user-attachments/assets/725fd0bc-6005-4d34-be84-d7e41ae32f0d)


Next, we leveraged [Netcraft's Site Report](https://sitereport.netcraft.com/) to identify technologies and security systems.

### Applications and Security Systems

Here's what we discovered: 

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

### Social Engineering Targets

We also discovered some targets that could be used for social engineering through theHarvester.

![image](https://github.com/user-attachments/assets/a7c53c6e-49b3-448b-8d9e-6f771d9412d3)

We were easily able to look up who some of these people are on [LinkedIn](https://www.linkedin.com/) and figure out where they are from and what positions they are employed into in Rock Spot Climbing. 

### Metadata Analysis

In this part, we planned to use tools like Metagoofil and Exiftool to extract metadata from public files (e.g., PDFs) associated with the target domain but unfortunately, it seemed like we were blacklisted from doing that at the time the class was going, so we did not get to it.

however, here are the commands to use metagoofil:

```sudo apt install metagoofil
mkdir metagoo_out
sudo metagoofil -d rockspotclimbing.com -t pdf -l 10 -f metagoo_out/domainfiles.txt
```

### Google Hacking (Dorking)

While using tools like metagoofil were unsuccessful, we were still able to find and possibly exfiltrate some PDFs from google as they seemed to be publicly available through a well made google search. 

We used the search

```
"rockspotclimbing.com filetype:pdf"
```

to find any pdfs that are associated with the domain. This is a very common technique used in google dorking to find PDFs that aren't supposed to be viewed by the public. I found this very interesting because there were a good amount of PDFs on there that I had never seen before in my life. 


Summary
-

Passive reconnaissance and the use of some of the tools built into Kali was the main part of the week in my opinion. I now understand more about the process than I did before (such as even doing passive reconnaissance in the first place) and reading the NASA SOP gave me a better understanding of what the job of a red teamer would look like. 
