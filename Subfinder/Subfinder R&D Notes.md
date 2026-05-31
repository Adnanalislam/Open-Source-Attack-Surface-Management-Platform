# Subfinder R&D Notes

Target domain:

```text
amplifysec.com
```

Tool:

```text
Subfinder v2.11.0
```

Purpose:

```text
Discover subdomains from passive OSINT sources.
```

## Commands Run

Basic passive discovery:

```bash
subfinder -d amplifysec.com -silent -o ASM/Subfinder/outputs/amplifysec-subdomains.txt
```

JSONL output with source attribution:

```bash
subfinder -d amplifysec.com -silent -oJ -cs -o ASM/Subfinder/outputs/amplifysec-subdomains.jsonl
```

Sort and deduplicate:

```bash
sort -u ASM/Subfinder/outputs/amplifysec-subdomains.txt -o ASM/Subfinder/outputs/amplifysec-subdomains-sorted.txt
```

## Results

Total discovered subdomains:

```text
8
```

Discovered subdomains:

```text
autodiscover.amplifysec.com
cpanel.amplifysec.com
cpcalendars.amplifysec.com
cpcontacts.amplifysec.com
mail.amplifysec.com
webdisk.amplifysec.com
webmail.amplifysec.com
www.amplifysec.com
```

Sources observed in JSONL output:

```text
crtsh
hackertarget
```

## Notes

- This was a passive scan, suitable for a free-tier ASM demo workflow.
- No active probing was performed by Subfinder.
- Many Subfinder sources require API keys, so this baseline result uses only freely accessible sources available without provider configuration.
- The next ASM pipeline step should pass this output to DNSX for DNS validation.
