# Introduction
## Enumeration
* **Goal:** To identify all of the way we could attack a target we must find
* Tools should never replace our knowledge and our attention to detail
* Most of the way we can get access we can narrow down to the following two points:
   * Functions and/or resources that allows us to interact with the target and/or provide additional innformation
   * Information that provides us with even more important information to access our target
* When scanning and inspecting, we look exactly for these two possibilities
* ***Manual enumeration*** is a critical component
  * Many scanning tools cannot bypass the security measures of the services
## Introduction to Nmap
* ***Network Mapper*** *(Nmap)* ~ An open-source network analysis and security Auditing tool
  * Designed to scan networks and identify which  hosts are available on the network using raw packets. and services and applications, including the name and version, where possible
  * Can identify the operating systems and versions of these hosts
* Offers scanning capabilities that can determine if packet filters, firewalls, or intrusion detection systems (IDS) are configured as needed
### Use Cases
* Audit the security aspects of networks
* Simulate penetration tests
* Check firewall and IDS settings and configurations
* Types of possible connections
* Network mapping
* Response analysis
* Identify open ports
* Vulnerability Assessment
### Nmap Architecture
* Nmap can be divided into the following scanning techniques:
  * Host discovery
  * Port scanning
  * Service enumeration and detection
  * OS detection
  * Scriptable interaction with the target service (Nmap Scripting Engine)
### Syntax
```nmap <scan types> <options> <target>```
### Scan Techniques
```
$ nmap --help

<SNIP>
SCAN TECHNIQUES:
  -sS/sT/sA/sW/sM: TCP SYN/Connect()/ACK/Window/Maimon scans
  -sU: UDP Scan
  -sN/sF/sX: TCP Null, FIN, and Xmas scans
  --scanflags <flags>: Customize TCP scan flags
  -sI <zombie host[:probeport]>: Idle scan
  -sY/sZ: SCTP INIT/COOKIE-ECHO scans
  -sO: IP protocol scan
  -b <FTP relay host>: FTP bounce scan
<SNIP>
```
* The TCP-SYN scan (``-sS``), one of the  default settings, can send one packer with the SYN flag and never completes the three-way handshake, which results in not establishing a full TCP connection to the scanned port
  * If our target sends a ``SYN-ACK`` flagged packet back to us, Nmap detects that the port is ``open``
  * If the target responds with an ``RST`` flagged packet, it is an indicator that the port iOS ``closed``
  * If Nmap doesn't receive a packet back, it will display it as ``filtered``
    * Depending on the firewall configuration, certain packets may be dropped or ignored by the firewall
```
$ sudo nmap -sS localhost

Starting Nmap 7.80 ( https://nmap.org ) at 2020-06-11 22:50 UTC
Nmap scan report for localhost (127.0.0.1)
Host is up (0.000010s latency).
Not shown: 996 closed ports
PORT     STATE SERVICE
22/tcp   open  ssh
80/tcp   open  http
5432/tcp open  postgresql
5901/tcp open  vnc-1

Nmap done: 1 IP address (1 host up) scanned in 0.18 seconds
```
# Host Enumeration
## Host Discovery
* When an internal penetration test for the entire network of a company needs to be conducted, we need to get an overview of which systems are online that can be worked with
* Always recommended to store every single scan
  * Can be used for comparison, documentation, and reporting
  * Different tools may produce different resulted so it is beneficial to distinguish which tool produces which results
#### Scanning Network Range
```
$ sudo nmap 10.129.2.0/24 -sn -oA tnet | grep for | cut -d" " -f5

10.129.2.4
10.129.2.10
10.129.2.11
10.129.2.18
10.129.2.19
10.129.2.20
10.129.2.28
```
|Scanning Options |Description|
|---|---|
|``10.129.2.0/24`` |Target network range|
|``-sn`` |Disables port scanning|
|``oA tnet`` | Stores the results in all formats starting with the name 'tent'|

* This scanning method works only if the firewalls of the hosts allow it
   * Otherwise, can use other scanning techniques to find out if the hosts are active or not
### Scan IP List
```
$ cat hosts.lst

10.129.2.4
10.129.2.10
10.129.2.11
10.129.2.18
10.129.2.19
10.129.2.20
10.129.2.28
```
* If we use the same scanning technique on the predefined list, the command will look like this:
```
$ sudo nmap -sn -oA tnet -iL hosts.lst | grep for | cut -d" " -f5

10.129.2.18
10.129.2.19
10.129.2.20
```
|Scanning Options|Description|
|---|---|
|``-sn``|Disables port scanning|
|``-oA tnet``|Stores the results in all formats starting with the name 'tnet'|
|``-iL``|Performs defined scans against targets in provided 'hosts.lst' list|
### Scan Multiple IPs
* Can also happen that we only need to scan a small part of a network
```
$ sudo nmap -sn -oA tnet 10.129.2.18 10.129.2.19 10.129.2.20| grep for | cut -d" " -f5

10.129.2.18
10.129.2.19
10.129.2.20
```
* If these IP addresses are next to each other, can also define the range in the respective octect
```
$ sudo nmap -sn -oA tnet 10.129.2.18-20| grep for | cut -d" " -f5

10.129.2.18
10.129.2.19
10.129.2.20
```
### Scan Single IP
* Before scanning a single host for open ports and its services, first have to determine if it is alive or not
```
$ sudo nmap 10.129.2.18 -sn -oA host 

Starting Nmap 7.80 ( https://nmap.org ) at 2020-06-14 23:59 CEST
Nmap scan report for 10.129.2.18
Host is up (0.087s latency).
MAC Address: DE:AD:00:00:BE:EF
Nmap done: 1 IP address (1 host up) scanned in 0.11 seconds
```
|Scanning Options|Desciptions|
|---|---|
|``10.129.2.18``|Performs defined scans against the target|
|``-sn``|Disables port scanning|
|``-oA host``|Stores the results in all formats starting with the name 'host'|
* If *port scan*(``sn``) is disabled, Nmap automatically ping scan with ``ICMP Echo Requests``(``-PE``)
   * Once a request is sent, we usually expect an ``ICMP reply`` if the pinging host is alive
   * An ``ARP ping`` can result in an ``ARP reply``
     * Can confirm this within the "``packet-trace``" option
* **To ensure that ICMP echo requests are sent, we also define the option (``-PE``) for this**
```
$ sudo nmap 10.129.2.18 -sn -oA host -PE --packet-trace 

Starting Nmap 7.80 ( https://nmap.org ) at 2020-06-15 00:08 CEST
SENT (0.0074s) ARP who-has 10.129.2.18 tell 10.10.14.2
RCVD (0.0309s) ARP reply 10.129.2.18 is-at DE:AD:00:00:BE:EF
Nmap scan report for 10.129.2.18
Host is up (0.023s latency).
MAC Address: DE:AD:00:00:BE:EF
Nmap done: 1 IP address (1 host up) scanned in 0.05 seconds
```
|Scanning Options|Description|
|---|---|
|``10.129.2.18``|Performs defined scans against the target|
|``-sn``|Disables port scanning|
|``-oA host``|Stores the results in all formats starting with the name 'hosts'
|``-PE``|Performs the ping scan by using 'ICMP Echo requests' against the target|
|``--packet-tracer``|Shows all packets sent and received|
* **Another way to determine why Nmap has out target marked as "alive" is with the "``reason``" option**
  * ``reason`` ~ Displays the reason for specific result
```
$ sudo nmap 10.129.2.18 -sn -oA host -PE --reason 

Starting Nmap 7.80 ( https://nmap.org ) at 2020-06-15 00:10 CEST
SENT (0.0074s) ARP who-has 10.129.2.18 tell 10.10.14.2
RCVD (0.0309s) ARP reply 10.129.2.18 is-at DE:AD:00:00:BE:EF
Nmap scan report for 10.129.2.18
Host is up, received arp-response (0.028s latency).
MAC Address: DE:AD:00:00:BE:EF
Nmap done: 1 IP address (1 host up) scanned in 0.03 seconds
```
* Can see that ``Nmap`` detect whether the host is alive or not through the ``ARP request`` and ``ARP replly`` alone
  * To disable *ARP requests* and scan target with the desired ``ICMP echo requests``, can disabled ARP pings by setting the "``--disable-arp-ping``" option
* Can then scan target again and look at the packets sent and received
```
$ sudo nmap 10.129.2.18 -sn -oA host -PE --packet-trace --disable-arp-ping 

Starting Nmap 7.80 ( https://nmap.org ) at 2020-06-15 00:12 CEST
SENT (0.0107s) ICMP [10.10.14.2 > 10.129.2.18 Echo request (type=8/code=0) id=13607 seq=0] IP [ttl=255 id=23541 iplen=28 ]
RCVD (0.0152s) ICMP [10.129.2.18 > 10.10.14.2 Echo reply (type=0/code=0) id=13607 seq=0] IP [ttl=128 id=40622 iplen=28 ]
Nmap scan report for 10.129.2.18
Host is up (0.086s latency).
MAC Address: DE:AD:00:00:BE:EF
Nmap done: 1 IP address (1 host up) scanned in 0.11 seconds
```
* ###### <ins>*[TTL](https://www.geeksforgeeks.org/computer-networks/what-is-time-to-live-ttl/)*</ins> is a mechanism that limits the lifespan of data in a computer or network
  * Can give us and  overview of protocols and the OS system that they work with

###### More strategies about host discovery can be found [here](https://nmap.org/book/host-discovery-strategies.html)
## Host and Port Discovery
* Information needed to get a more accurate s picture of the system includes:
  * Open ports and its services
  * Service versions
  * Information that the services provided
  * Operating system
* There are a total of 6 different states for a scanned ports we can obtain:
|State |Description|
|---|---|
|``open``|This indicates that the connection to the scanned port has been established. These connections can be **TCP connections**, **UDP datagrams** as well as **SCTP associations**|
|``closed``|When the port is shown as closed, the TCP protocol indicates that the packet we received back contains an ``RST`` flag. This scanning method can also be used to determine if our target is alive or not.|
|``filteredd``|Nmap cannot correctly identify whether the scanned port is open or closed because either no response is returned from the target for the port or we get an error code from the target.|
|``unfiltered``|This state of a port only occurs during the **TCP-ACK** scan and means that the port is accessible, but it cannot be determined whether it is open or closed.|
|``open|filtered``|If we do not get a response for a specific port, ``Nmap`` will set it to that state. This indicates that a firewall or packet filter may protect the port.|
|``closed|filtered``|This state only occurs in the **IP ID idle** scans and indicates that it was impossible to determine if the scanned port is closed or filtered by a firewall.|
### Discovering Open TCP Ports
* Nmap will scan the top 1000 TCP Ports with the *SYN scan* (``sS``) by default
  * This SYN scan is set only default when we run it as a root
    * Caused by the socket permissions required to create raw TCP packets
* Otherwise, the *TCP scan* (``sT``) is performed by default
   * If we do not define ports and scanning methods, these parameters are set automatically
   * Can define the port:
     * One-by-one (``-p <port numbers>``)
     * Range (``-p <port #> - <port #>``)
     * Top ports (``--top-ports=<#>``)
     * All ports (``-p-``)
     * Define a fast port scan, which contains top 100 ports (``-F``)
* To have a clear view of SYN scan, can disabled the ICMP echo request (``-Pn``), DNS resolution (``n``), and ARP ping scan (``disable-arp-ping``)
#### Nmap - Trace the Packets
```
$ sudo nmap 10.129.2.28 -p 21 --packet-trace -Pn -n --disable-arp-ping

Starting Nmap 7.80 ( https://nmap.org ) at 2020-06-15 15:39 CEST
SENT (0.0429s) TCP 10.10.14.2:63090 > 10.129.2.28:21 S ttl=56 id=57322 iplen=44  seq=1699105818 win=1024 <mss 1460>
RCVD (0.0573s) TCP 10.129.2.28:21 > 10.10.14.2:63090 RA ttl=64 id=0 iplen=40  seq=0 win=0
Nmap scan report for 10.129.2.28
Host is up (0.014s latency).

PORT   STATE  SERVICE
21/tcp closed ftp
MAC Address: DE:AD:00:00:BE:EF (Intel Corporate)

Nmap done: 1 IP address (1 host up) scanned in 0.07 seconds
```
|Scanning Options|Description|
|---|---|
|``10.129.2.28``|Scans the specified target|
|``-p 21``|Scans only the specified port|
|``--packet-tracer``|Shows all packets sent and received|
|``-n``|Disables DNS resolution|
|``--disable-arp-ping``|Disables ARP ping|
* **What does the messages mean?**
  * Can see from the *SENT* line that we (``10.10.14.2``) sent a TCP packet with the ``SYN`` flag (``S``) to our target (``10.129.2.28``)
  * In the next RCVD line, can see that the target responds with a TCP packet containing the ``RST`` and ``ACK`` flags (``RA``)
    * ``RST`` and ``ACK`` flags are used to acknowledge receipt of the TCP packet (``ACK``) and to end the TCP session (``RST``)
###### Request
|Message|Description|
|---|---|
|``SENT (0.0429s``)|Indicates the *SENT* operation of Nmap, which sends a packet to the target|
|``TCP``|Shows the protocol that is being used to interact with the target port|
|``10.10.14.2:63090 >``|Represents our IPv4 address and the source port, which will be used by Nmap to sent the packets|
|``10.129.2.28:21``|Shows the target IPv4 address and port number|
|``S``|SYN flag of the sent TCP packet|
|``ttl=56 id=57322 iplen=44 seq=1699105818 win=1024 mss 1460``|Additional TCP header parameters
###### Response
|Message|Description|
|---|---|
|``RCVD (0.0573s)``|Indicates a received packet from the target|
|``TCP``|Shows the protocol that is being used|
|``10.129.2.28:21 >``|Represents targets IPv4 address and the source port, which will be used to reply|
|``10.10.14.2:63090``|Shows our IPv4 address and the port that will be replied to|
|``RA``|RST and ACK flags of the sent TCP packet|
|``ttl=64 id=0 iplen=4- seq=0 win=0``|Additional TCP Header parameters|
#### Connect Scan
* The [TCP Connect Scan](https://nmap.org/book/scan-methods-connect-scan.html) (``sT``) uses the TCP three-way handshake to determine if a specific port on a target host is open or closed
  * Sends an ``SYN`` packet to the target port and waits for a response
  * Considered ***open*** if the target port responds with an ``SYN-ACK`` packet and ***closed*** if it responds with an ``RST`` packet
* The ``Connect`` scan (A.K.A. *Full TCP Connect Scan*) is highly accurate because it completed the threee-way handshake, allowing us to determine the exact state of a ports
   * Not very stealthy; It fully established a connections, which creates logs on most systems
   * Easily detected by modern IDS/IPS solutions
   * Can be useful in certain situatations when accuracy is a priority and the goal is to map the network without causing significant disruption to services
   * Interacts cleanly with services, making it less likely to cause service errors or instability
   * Sometimes considered a more "polite" scan because it behaves like a normal client connection
* Scans like the ***SYN scan*** (A.K.A. *Half-open scan*) are generally considered more stealthy
  * Do not commplete the full handshake, leaving the connections incomplete after sending the initial SYN packet
    * Minimizes chance of triggering connections logs while still gathering port state information
  * Advances IDS/IPS systems have adapted to detect even these subtler techniques
#### Connect Scan on TCP Port 443
```
]$ sudo nmap 10.129.2.28 -p 443 --packet-trace --disable-arp-ping -Pn -n --reason -sT 

Starting Nmap 7.80 ( https://nmap.org ) at 2020-06-15 16:26 CET
CONN (0.0385s) TCP localhost > 10.129.2.28:443 => Operation now in progress
CONN (0.0396s) TCP localhost > 10.129.2.28:443 => Connected
Nmap scan report for 10.129.2.28
Host is up, received user-set (0.013s latency).

PORT    STATE SERVICE REASON
443/tcp open  https   syn-ack

Nmap done: 1 IP address (1 host up) scanned in 0.04 seconds
```
### Filtered Ports
* When port is shown as filtered, it can have several reasons
* The packet can either be ``dropped`` or ``rejected``
  * When``dropped``, Nmap receives no response from our target
    * By default, the retry rate (``--max-retries``) is set to ``10``
  * Means that Nmap will resend the request to the target port to determine if the previous packet was accidentally mishandled or not
###### Example
* The firewall ``drops`` the TCP packets we send for the port sccan
* We sccan the TCP port **139**, which was already shown as filtered
  * To be able to track how our sent packets are handled, we deactivate the ICMP echo requests (``-Pn``), DNS resolution (``-n``), and ARP ping scan (``--disable-arp-ping``)
```
$ sudo nmap 10.129.2.28 -p 139 --packet-trace -n --disable-arp-ping -Pn

Starting Nmap 7.80 ( https://nmap.org ) at 2020-06-15 15:45 CEST
SENT (0.0381s) TCP 10.10.14.2:60277 > 10.129.2.28:139 S ttl=47 id=14523 iplen=44  seq=4175236769 win=1024 <mss 1460>
SENT (1.0411s) TCP 10.10.14.2:60278 > 10.129.2.28:139 S ttl=45 id=7372 iplen=44  seq=4175171232 win=1024 <mss 1460>
Nmap scan report for 10.129.2.28
Host is up.

PORT    STATE    SERVICE
139/tcp filtered netbios-ssn
MAC Address: DE:AD:00:00:BE:EF (Intel Corporate)

Nmap done: 1 IP address (1 host up) scanned in 2.06 seconds
```
}Scanning Options|Desccribtion|
|---|---|
|``10.129.2.28``|Scans the specified target|
|``-p 139``|Scans only the specified port|
|``--packet-trace``|Shows all packets sent and received|
|``-n``|Disables DNS resolution|
|``--disable-arp-ping``|Disables ARP ping|
|``-Pn``|Disables ICMP Echo requests|
* The last scan sent two packets with the SYN flag
  * By the duration (``2.06s``) of the scan, we can recognize that it tool much longer than the previous ones (``0.05s``)
  * The casse is different if the firewall rejects the packets
* **We will look at TCP port ``445``,  which is handled accordingly by such a rule of the firewall**
```
$ sudo nmap 10.129.2.28 -p 445 --packet-trace -n --disable-arp-ping -Pn

Starting Nmap 7.80 ( https://nmap.org ) at 2020-06-15 15:55 CEST
SENT (0.0388s) TCP 10.129.2.28:52472 > 10.129.2.28:445 S ttl=49 id=21763 iplen=44  seq=1418633433 win=1024 <mss 1460>
RCVD (0.0487s) ICMP [10.129.2.28 > 10.129.2.28 Port 445 unreachable (type=3/code=3) ] IP [ttl=64 id=20998 iplen=72 ]
Nmap scan report for 10.129.2.28
Host is up (0.0099s latency).

PORT    STATE    SERVICE
445/tcp filtered microsoft-ds
MAC Address: DE:AD:00:00:BE:EF (Intel Corporate)

Nmap done: 1 IP address (1 host up) scanned in 0.05 seconds
```
|Scanning Options|Descriptions|
|---|---|
|``10.129.2.28``|Scans the specified target|
|``-p 445``|Scans only the specified port|
|``--packet-trace``|Shows all packets sent and received|
|``-n``|Disables DNS resolution|
|``--disable-arp-ping``|Disable ARP ping|
|``-Pn``|Disable ICMP Echo requests|
* As a response, we received an ``ICMP`` REPLY WITH ``type 3`` and ``error code 3``, which indicates that the desired port is unreachable
* If we know that the host is alive, we can strongly assume that the firewall on this port is rejecting the packets, and we will have to take a closer look at this port later
### Discovered Open UDP Ports
* ***UDP** is a <ins>stateless protocol</ins> and does not require a three-way handshake
  * Do not receive any acknowledgement
  * The timeout is much longer, making the whole *UDP scan* (``-sU``) much slower than the *TCP scan* (``-sS``)
#### UDP Port Scan
```
$ sudo nmap 10.129.2.28 -F -sU

Starting Nmap 7.80 ( https://nmap.org ) at 2020-06-15 16:01 CEST
Nmap scan report for 10.129.2.28
Host is up (0.059s latency).
Not shown: 95 closed ports
PORT     STATE         SERVICE
68/udp   open|filtered dhcpc
137/udp  open          netbios-ns
138/udp  open|filtered netbios-dgm
631/udp  open|filtered ipp
5353/udp open          zeroconf
MAC Address: DE:AD:00:00:BE:EF (Intel Corporate)

Nmap done: 1 IP address (1 host up) scanned in 98.07 seconds
```
|Scanning Options|Descriptions|
|---|---|
|``10.129.2.28``|Scan the specified target|
|``-F``|Scans the top 100 ports|
|``-sU``|Performs a UDP scan|
* **Another disadvantages that we often do not get a response back because Nmap sends empty datagrams to the scanned UDP ports, and we do not receive any response
  * Cannot determine if the UDP packet has arrived at all or not
  * If the UDP port is open, we only get a response if the application is configured to do so
```
$ sudo nmap 10.129.2.28 -sU -Pn -n --disable-arp-ping --packet-trace -p 137 --reason 

Starting Nmap 7.80 ( https://nmap.org ) at 2020-06-15 16:15 CEST
SENT (0.0367s) UDP 10.10.14.2:55478 > 10.129.2.28:137 ttl=57 id=9122 iplen=78
RCVD (0.0398s) UDP 10.129.2.28:137 > 10.10.14.2:55478 ttl=64 id=13222 iplen=257
Nmap scan report for 10.129.2.28
Host is up, received user-set (0.0031s latency).

PORT    STATE SERVICE    REASON
137/udp open  netbios-ns udp-response ttl 64
MAC Address: DE:AD:00:00:BE:EF (Intel Corporate)

Nmap done: 1 IP address (1 host up) scanned in 0.04 seconds
```
|Scanning Options|Descriptions|
|---|---|
|``10.129.2.28``|Scans the specified target|
|``-sU``|Performs a UDP scan|
|``-Pn``|Disables ICMP Echo requests|
|``-n``|Disables DNS resolution|
|``--disable-arp-ping``|Disables ARP ping|
|``--packet-trace``|Showws all packets sent and received 
|``-p 137``|Scans only the specified port|
|``--reason``|Displays the reason a port is in a particular state|
* **If we get an ICMP response with ``error code 3`` (port unreachable), we know that the port is indeed ``closed``**
```
$ sudo nmap 10.129.2.28 -sU -Pn -n --disable-arp-ping --packet-trace -p 100 --reason 

Starting Nmap 7.80 ( https://nmap.org ) at 2020-06-15 16:25 CEST
SENT (0.0445s) UDP 10.10.14.2:63825 > 10.129.2.28:100 ttl=57 id=29925 iplen=28
RCVD (0.1498s) ICMP [10.129.2.28 > 10.10.14.2 Port unreachable (type=3/code=3) ] IP [ttl=64 id=11903 iplen=56 ]
Nmap scan report for 10.129.2.28
Host is up, received user-set (0.11s latency).

PORT    STATE  SERVICE REASON
100/udp closed unknown port-unreach ttl 64
MAC Address: DE:AD:00:00:BE:EF (Intel Corporate)

Nmap done: 1 IP address (1 host up) scanned in  0.15 seconds
```
* **For all other ICMP responses, the scanned ports are marked as (``open|filtered``)**
```
$ sudo nmap 10.129.2.28 -sU -Pn -n --disable-arp-ping --packet-trace -p 100 --reason 

Starting Nmap 7.80 ( https://nmap.org ) at 2020-06-15 16:25 CEST
SENT (0.0445s) UDP 10.10.14.2:63825 > 10.129.2.28:100 ttl=57 id=29925 iplen=28
RCVD (0.1498s) ICMP [10.129.2.28 > 10.10.14.2 Port unreachable (type=3/code=3) ] IP [ttl=64 id=11903 iplen=56 ]
Nmap scan report for 10.129.2.28
Host is up, received user-set (0.11s latency).

PORT    STATE  SERVICE REASON
100/udp closed unknown port-unreach ttl 64
MAC Address: DE:AD:00:00:BE:EF (Intel Corporate)

Nmap done: 1 IP address (1 host up) scanned in  0.15 seconds
```
#### Version Scan
* The ``-sV`` option can be used to get additional available information from the open ports
   * Can identify versions, names, and details about the target
```
$ sudo nmap 10.129.2.28 -Pn -n --disable-arp-ping --packet-trace -p 445 --reason  -sV

Starting Nmap 7.80 ( https://nmap.org ) at 2022-11-04 11:10 GMT
SENT (0.3426s) TCP 10.10.14.2:44641 > 10.129.2.28:445 S ttl=55 id=43401 iplen=44  seq=3589068008 win=1024 <mss 1460>
RCVD (0.3556s) TCP 10.129.2.28:445 > 10.10.14.2:44641 SA ttl=63 id=0 iplen=44  seq=2881527699 win=29200 <mss 1337>
NSOCK INFO [0.4980s] nsock_iod_new2(): nsock_iod_new (IOD #1)
NSOCK INFO [0.4980s] nsock_connect_tcp(): TCP connection requested to 10.129.2.28:445 (IOD #1) EID 8
NSOCK INFO [0.5130s] nsock_trace_handler_callback(): Callback: CONNECT SUCCESS for EID 8 [10.129.2.28:445]
Service scan sending probe NULL to 10.129.2.28:445 (tcp)
NSOCK INFO [0.5130s] nsock_read(): Read request from IOD #1 [10.129.2.28:445] (timeout: 6000ms) EID 18
NSOCK INFO [6.5190s] nsock_trace_handler_callback(): Callback: READ TIMEOUT for EID 18 [10.129.2.28:445]
Service scan sending probe SMBProgNeg to 10.129.2.28:445 (tcp)
NSOCK INFO [6.5190s] nsock_write(): Write request for 168 bytes to IOD #1 EID 27 [10.129.2.28:445]
NSOCK INFO [6.5190s] nsock_read(): Read request from IOD #1 [10.129.2.28:445] (timeout: 5000ms) EID 34
NSOCK INFO [6.5190s] nsock_trace_handler_callback(): Callback: WRITE SUCCESS for EID 27 [10.129.2.28:445]
NSOCK INFO [6.5320s] nsock_trace_handler_callback(): Callback: READ SUCCESS for EID 34 [10.129.2.28:445] (135 bytes)
Service scan match (Probe SMBProgNeg matched with SMBProgNeg line 13836): 10.129.2.28:445 is netbios-ssn.  Version: |Samba smbd|3.X - 4.X|workgroup: WORKGROUP|
NSOCK INFO [6.5320s] nsock_iod_delete(): nsock_iod_delete (IOD #1)
Nmap scan report for 10.129.2.28
Host is up, received user-set (0.013s latency).

PORT    STATE SERVICE     REASON         VERSION
445/tcp open  netbios-ssn syn-ack ttl 63 Samba smbd 3.X - 4.X (workgroup: WORKGROUP)
Service Info: Host: Ubuntu

Service detection performed. Please report any incorrect results at https://nmap.org/submit/ .
Nmap done: 1 IP address (1 host up) scanned in 6.55 seconds
```

## Saving the Results
## Service Enumeration
## Nmap Scripting Engine
## Perfirmance

# Bypass Security Measures
## Firewall and IDS/IPS Evasion
## Labs
### Easy 
### Medium
### Hard
