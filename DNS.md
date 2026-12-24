---
id: c2ffc2ba-cd64-4ab0-ac44-2ac61a240f4e
created: 2026-07-02T19:36:08
---

# TOC
- [[#Attacking DNS|Attacking DNS]]
  - [[#DNS Zone Transfer|DNS Zone Transfer]]
    - [[#DIG|DIG]]
    - [[#Fierce|Fierce]]
  - [[#Domain Takeovers & Subdomain Enumeration|Domain Takeovers & Subdomain Enumeration]]
    - [[#Domain Takeover|Domain Takeover]]
    - [[#Subdomain Enumeration|Subdomain Enumeration]]
  - [[#DNS Spoofing|DNS Spoofing]]
    - [[#Local DNS Cache Poisoning|Local DNS Cache Poisoning]]

# Attacking DNS
- `UDP/53` & `TCP/53` (UDP default, TCP when packet size larger)

## DNS Zone Transfer
- [[info gathering#DNS Zone Transfers|DNS Zone Transfers]]
- DNS servers util DNS zone transfers to copy portion of DB to another DNS server
- unless DNS server configured correctly (limit what iP can perform zone transfer), anyone can ask DNS server for copy of zone info (DNS zone Transfer doesnt require auth)

### DIG
`dig AXFR @ns1.inlanefreight.htb inlanefreight.htb`

### Fierce
`fierce --domain zonetransfer.me`

## Domain Takeovers & Subdomain Enumeration
### Domain Takeover
- [Can I Take Over xyz](https://github.com/EdOverflow/can-i-take-over-xyz)
- registering non-existent domain name to gain control over another domain
  * finding expired domain and claiming it to host malcontent etc

### Subdomain Enumeration
- enumerate subdomains for target domain using tools `subfinder` (scrape subdomains from open sources (`DNSdumpster`) or `sublist3r` (brute-force subdomains by supplying a pre gen wordlist)
- `./subfinder -d inlanefreight.com -v`

#### Subbrute
- self-defined resolvers to perform pure DNS brute-forcing attacks on hosts that do not have internet access
- <https://github.com/TheRook/subbrute>
```bash
biscuitrescue@htb[/htb]$ echo "ns1.inlanefreight.com" > ./resolvers.txt
biscuitrescue@htb[/htb]$ ./subbrute.py inlanefreight.com -s ./names.txt -r ./resolvers.txt

Warning: Fewer than 16 resolvers per process, consider adding more nameservers to resolvers.txt.
inlanefreight.com
ns2.inlanefreight.com
www.inlanefreight.com
ms1.inlanefreight.com
support.inlanefreight.com

<SNIP>
```

- sometimes internal physical connections are poorly secured (upload tools from USB)
- reached internal host through pivoting

## DNS Spoofing
- DNS cache poisoning
- alter legit DNS records w false info to redirect traffic to fraudulent website

### Local DNS Cache Poisoning
- MITM Tools (`Ettercap` / `Bettercap`)

#### Ettercap
- `/etc/ettercap/etter.dns` -> include target domain name to spoof & attacker IP addr
```bash
biscuitrescue@htb[/htb]# cat /etc/ettercap/etter.dns

inlanefreight.com      A   192.168.225.110
*.inlanefreight.com    A   192.168.225.110
```
