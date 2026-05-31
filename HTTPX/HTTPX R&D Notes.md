# HTTPX R&D Notes

Target domain:

```text
amplifysec.com
```

Input:

```text
ASM/HTTPX/inputs/amplifysec-dns-valid-hosts.txt
```

Tool:

```text
HTTPX v1.7.4
```

Purpose:

```text
Probe DNS-valid hosts and identify live HTTP/HTTPS web services.
```

## Commands Run

Prepare HTTPX input from DNSX output:

```bash
awk '{print $1}' ASM/DNSX/outputs/amplifysec-dns-a.txt > ASM/HTTPX/inputs/amplifysec-dns-valid-hosts.txt
```

Human-readable live web service probing:

```bash
httpx -l ASM/HTTPX/inputs/amplifysec-dns-valid-hosts.txt \
  -silent \
  -status-code \
  -title \
  -tech-detect \
  -server \
  -ip \
  -cname \
  -cdn \
  -content-length \
  -content-type \
  -response-time \
  -o ASM/HTTPX/outputs/amplifysec-httpx-live.txt
```

Backend-friendly JSONL output:

```bash
httpx -l ASM/HTTPX/inputs/amplifysec-dns-valid-hosts.txt \
  -silent \
  -json \
  -status-code \
  -title \
  -tech-detect \
  -server \
  -ip \
  -cname \
  -cdn \
  -content-length \
  -content-type \
  -response-time \
  -o ASM/HTTPX/outputs/amplifysec-httpx-live.jsonl
```

## Results

DNS-valid hosts received from DNSX:

```text
6
```

Live web services identified:

```text
6
```

Observed live services:

```text
https://cpcalendars.amplifysec.com  401  LiteSpeed  Basic, HTTP/3, LiteSpeed
https://webdisk.amplifysec.com      401  LiteSpeed  Basic, HTTP/3, LiteSpeed
https://cpcontacts.amplifysec.com   401  LiteSpeed  Basic, HTTP/3, LiteSpeed
https://cpanel.amplifysec.com       200  LiteSpeed  HTTP/3, LiteSpeed, cPanel
https://mail.amplifysec.com         301  LiteSpeed  HTTP/3, LiteSpeed, PHP
https://www.amplifysec.com          301  LiteSpeed  HTTP/3, LiteSpeed, PHP
```

Shared IP observed:

```text
124.217.241.106
```

Key observations:

```text
cpanel.amplifysec.com exposes a cPanel login page.
cpcalendars, cpcontacts, and webdisk return HTTP 401 basic-auth style responses.
mail and www redirect to https://amplifysec.com/.
LiteSpeed and HTTP/3 are detected across the live web services.
```

## Notes

- HTTPX is the live web service detection layer after DNSX.
- TXT output is useful for human/demo reporting.
- JSONL output is preferred for backend parsing and Fusion ASM integration.
- Screenshot collection was intentionally skipped for this free-tier baseline to keep the workflow lightweight.
- The next ASM pipeline step can be Naabu for port discovery or Katana for crawling the HTTPX-discovered URLs.
