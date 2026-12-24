---
id: ea58e39e-3346-4c73-9159-8579c8810c0c
created: 2026-04-22T02:37:40
---

# Index
- [[nmap]]
- [[File Transfers]]
- [[metasploit|Metasploit]]
- [[shells payloads]]
- [[footprinting]]
- [[info gathering]]
- [[vulnerability assessment]]
- [[password attacks]]
- [[Attacking Common Services]]
- [[Pivoting, Tunneling, Port Fwding]]
- [[Active directory]]

> fileless attacks run the payload directly in memory or leverage legitimate system tools to run malicious code without having to drop executable files on the disk

# Prep
## Project Struct
```bash
Projects/
└── Acme Company
    ├── EPT
    │   ├── evidence
    │   │   ├── credentials
    │   │   ├── data
    │   │   └── screenshots
    │   ├── logs
    │   ├── scans
    │   ├── scope
    │   └── tools
    └── IPT
        ├── evidence
        │   ├── credentials
        │   ├── data
        │   └── screenshots
        ├── logs
        ├── scans
        ├── scope
        └── tools
```

# Extras
- Certutil -> Decoding
- regsvr32 -> loading decoded DLL
- `base64 -w 0` -> creates only one line

## CURL
### flags
`-L` -> follow HTTP redirects
`-X` -> request (POST, PUT, DELETE)
`-H` -> header
`-d` -> specs data (sets method -> `POST`)
`-k` -> insecure
`-T` -> upload local file to remote server

## IPPSEC blogs
- [IPPSEC](https://ippsec.rocks/?#)

## OWASP TOP 10
- [GitHub](https://github.com/boomcamp/django-security)

## Crunch
- custom wordlists

## Papers
- [Certified Pre-Owned](https://www.specterops.io/assets/resources/Certified_Pre-Owned.pdf) -> describes `ESC8`
