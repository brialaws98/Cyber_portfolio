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
## Host and Port Discovery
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
