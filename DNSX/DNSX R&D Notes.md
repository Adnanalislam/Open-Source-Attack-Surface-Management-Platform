# DNSX R&D Notes

Target domain:

```text
amplifysec.com
```

Input:

```text
ASM/Subfinder/outputs/amplifysec-subdomains-sorted.txt
```

Tool:

```text
DNSX v1.2.3
```

Purpose:

```text
Validate DNS resolution for discovered subdomains and collect useful DNS records for ASM enrichment.
```

## Commands Run

A-record validation for Subfinder output:

```bash
dnsx -l ASM/Subfinder/outputs/amplifysec-subdomains-sorted.txt -a -resp -silent -o ASM/DNSX/outputs/amplifysec-dns-a.txt
```

Backend-friendly JSONL output:

```bash
dnsx -l ASM/Subfinder/outputs/amplifysec-subdomains-sorted.txt -a -resp -j -omit-raw -silent -o ASM/DNSX/outputs/amplifysec-dns-a.jsonl
```

Apex domain DNS recon:

```bash
dnsx -l ASM/DNSX/inputs/amplifysec-domain.txt -all -resp -silent -o ASM/DNSX/outputs/amplifysec-dns-recon.txt
```

## Results

Subdomains received from Subfinder:

```text
8
```

Subdomains with valid A records:

```text
6
```

Resolved subdomains:

```text
cpanel.amplifysec.com       -> 124.217.241.106
webdisk.amplifysec.com      -> 124.217.241.106
mail.amplifysec.com         -> 124.217.241.106
www.amplifysec.com          -> 124.217.241.106
cpcalendars.amplifysec.com  -> 124.217.241.106
cpcontacts.amplifysec.com   -> 124.217.241.106
```

Subdomains discovered by Subfinder but not resolving in A-record validation:

```text
autodiscover.amplifysec.com
webmail.amplifysec.com
```

Apex DNS records observed:

```text
A    -> 124.217.241.106
MX   -> mx1.larksuite.com, mx2.larksuite.com, mx3.larksuite.com
NS   -> bryce.ns.cloudflare.com, nelly.ns.cloudflare.com
TXT  -> SPF record present for LarkSuite and mail.amplifysec.com
```

## Notes

- DNSX is the validation layer after Subfinder.
- Subfinder discovers possible assets; DNSX confirms which ones currently resolve.
- JSONL output is preferred for backend parsing.
- The next ASM pipeline step should pass DNS-valid subdomains to HTTPX to identify live web services.
