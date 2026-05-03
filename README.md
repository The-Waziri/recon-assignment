The objective of this assignment is to perform reconnaissance on a demo site using WHOIS and nslookup, and to scan a local virtual machine using Nmap.

Tools Used
WHOIS
nslookup
Nmap
Kali Linux
Virtual Machine
1. WHOIS Reconnaissance
Command Used
whois nmap.org 
Result

The WHOIS lookup for nmap.org provided domain registration details such as the registrar, registration dates, and authoritative name servers. This information helps identify ownership and DNS infrastructure associated with the target domain.
Domain Name: nmap.org
Registry Domain ID: REDACTED 
Registrar WHOIS Server: whois.dynadot.com
Registrar URL: http://www.dynadot.com
Updated Date: 2026-04-10T17:35:09Z
Creation Date: 1999-01-18T05:00:00Z
Registry Expiry Date: 2029-01-18T05:00:00Z
Registrar: Dynadot Inc
Registrar IANA ID: 472
Registrar Abuse Contact Email: abuse@dynadot.com
Registrar Abuse Contact Phone: +1.6502620100
Domain Status: clientTransferProhibited https://icann.org/epp#clientTransferProhibited
Name Server: ns1.linode.com
Name Server: ns2.linode.com
Name Server: ns3.linode.com
Name Server: ns4.linode.com
Name Server: ns5.linode.com
DNSSEC: unsigned
2. nslookup
Command Used
nslookup nmap.org
Result

The nslookup command resolved the domain name into its IP address and displayed DNS server information.
Server:         192.168.0.1
Address:        192.168.0.1#53
3. nmap
Nmap scan report for localhost (127.0.0.1)
Host is up (0.0000030s latency).
All 1000 scanned ports on localhost (127.0.0.1) are in ignored states.
Not shown: 1000 closed tcp ports (reset)

