**Currently working on integrating:**

**1.** **device discovery tools and techniques along with nmap**
* broadcast ping
* run arpscan and append the discovered ip addresses to the targets.txt file
* run nmap device discovery and append to targets.txt
* arp -a to send discovered ip addresses to the targets.txt file
* remove duplicates 
* count devices found 
 
**2.** **vulnerability discovery options that are more accurate than searchsploit and look for CVEs**

**3.** **nmap scripting engine**
* --script-updatedb #run update in script every month or so

**4.** **giving user options for nmap scan type**
* _Spoofing (MAC, IP address)_
* "-D [decoy1,decoy2,ME,RND]" #should be an online ip address #hosts also scanning network
* "-S <sourceip>" #spoof source address #usually won't receive reply packets #makes network thinks someone else is scanning them
* "--spoof-mac 0" #randomly spoof source mac address
* "--spoof-mac <mac address, prefix, or vendor name>" #vendor information located in nmap-mac-prefixes file #ex: Dell, Apple, Cisco, Hewlett Packard
* _Intensity (Normal, Extreme)_
* "nmap -sV --version-all" #try every single probe, highest intensity
* "nmap -O --osscan-guess" #agressive os scan
* "-v" #increases verbosity level
* "-vv" #most verbosity
* _Scan Concealing Techniques_
* "--data-length <bytes>" #add additional data to packet size to avoid firewall length detection
* "--randomize-hosts" #scan hosts in random order #default is sequential 


