# Naabu R&D Notes

Target domain:

```text
amplifysec.com
```

Inputs:

```text
ASM/Naabu/inputs/amplifysec-hostnames.txt
ASM/Naabu/inputs/amplifysec-ips.txt
```

Tool:

```text
Naabu v2.6.1
```

Purpose:

```text
Discover open TCP ports on DNS-valid hostnames and resolved IPs.
```

## Scope Decision

For the ASM free-tier workflow, Naabu should support two modes:

```text
Passive mode      -> uses external passive data sources, no direct port scan against target
Light active mode -> scans a small top-port set at low rate against authorized targets
```

For this R&D run, light active probing was performed only against the company-owned target assets for `amplifysec.com`.

## Commands Run

Prepare hostname input:

```bash
cp ASM/HTTPX/inputs/amplifysec-dns-valid-hosts.txt ASM/Naabu/inputs/amplifysec-hostnames.txt
```

Prepare unique IP input from DNSX JSONL:

```bash
python3 -c "import json; ips=set();
for line in open('ASM/DNSX/outputs/amplifysec-dns-a.jsonl'):
    obj=json.loads(line)
    for ip in obj.get('a',[]): ips.add(ip)
open('ASM/Naabu/inputs/amplifysec-ips.txt','w').write('\n'.join(sorted(ips))+'\n')"
```

Light active scan against hostnames:

```bash
naabu -l ASM/Naabu/inputs/amplifysec-hostnames.txt \
  -top-ports 100 \
  -rate 50 \
  -scan-type c \
  -silent \
  -o ASM/Naabu/outputs/amplifysec-naabu-hostnames.txt
```

Light active scan against IPs:

```bash
naabu -l ASM/Naabu/inputs/amplifysec-ips.txt \
  -top-ports 100 \
  -rate 50 \
  -scan-type c \
  -silent \
  -o ASM/Naabu/outputs/amplifysec-naabu-ips.txt
```

Backend-friendly JSONL output for hostnames:

```bash
naabu -l ASM/Naabu/inputs/amplifysec-hostnames.txt \
  -top-ports 100 \
  -rate 50 \
  -scan-type c \
  -silent \
  -json \
  -o ASM/Naabu/outputs/amplifysec-naabu-hostnames.jsonl
```

Backend-friendly JSONL output for IPs:

```bash
naabu -l ASM/Naabu/inputs/amplifysec-ips.txt \
  -top-ports 100 \
  -rate 50 \
  -scan-type c \
  -silent \
  -json \
  -o ASM/Naabu/outputs/amplifysec-naabu-ips.jsonl
```

Passive port discovery against IPs:

```bash
naabu -l ASM/Naabu/inputs/amplifysec-ips.txt \
  -passive \
  -silent \
  -o ASM/Naabu/outputs/amplifysec-naabu-passive-ips.txt
```

Deduplicate text output:

```bash
sort -u ASM/Naabu/outputs/amplifysec-naabu-hostnames.txt > ASM/Naabu/outputs/amplifysec-naabu-hostnames-unique.txt
sort -u ASM/Naabu/outputs/amplifysec-naabu-ips.txt > ASM/Naabu/outputs/amplifysec-naabu-ips-unique.txt
```

## Results

Hostname input count:

```text
6
```

Unique IP input count:

```text
1
```

Resolved IP:

```text
124.217.241.106
```

Light active IP scan found 12 open ports:

```text
21    FTP
25    SMTP
26    Alternate SMTP
53    DNS
80    HTTP
110   POP3
143   IMAP
443   HTTPS
465   SMTPS
587   SMTP submission
993   IMAPS
995   POP3S
```

Passive IP lookup found 7 ports:

```text
80
111
443
465
2082
2083
2087
```

Hostname scan output produced 72 unique host:port pairs because all 6 hostnames resolve to the same IP and share the same detected open ports.

## Notes

- Hostname-based scanning is useful for mapping hostnames to exposed ports.
- IP-based scanning is cleaner for infrastructure-level exposure summary.
- Passive mode is useful for low-risk demos but may be incomplete or stale.
- Light active mode gives fresher results but should require explicit authorization for customer domains.
- The next ASM pipeline step can be Katana crawling against HTTPX live URLs, followed by Nuclei vulnerability scanning.
