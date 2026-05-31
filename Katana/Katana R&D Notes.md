# Katana R&D Notes

Target domain:

```text
amplifysec.com
```

Input:

```text
ASM/Katana/inputs/amplifysec-live-urls.txt
```

Tool:

```text
Katana v1.6.1
```

Purpose:

```text
Crawl confirmed live web services to collect URLs, paths, static assets, API endpoints, and application routes.
```

## Scope Decision

Katana should run after HTTPX, not directly after Subfinder or DNSX.

```text
Subfinder -> DNSX -> HTTPX -> Katana
```

Reason:

```text
Katana should crawl only confirmed live HTTP/HTTPS services.
```

For this R&D run, crawling was kept shallow and rate-limited for a free-tier ASM baseline.

## Commands Run

Prepare Katana input from HTTPX live service output:

```bash
awk '{print $1}' ASM/HTTPX/outputs/amplifysec-httpx-live.txt > ASM/Katana/inputs/amplifysec-live-urls.txt
```

Human-readable shallow crawl:

```bash
katana -u ASM/Katana/inputs/amplifysec-live-urls.txt \
  -d 2 \
  -rl 20 \
  -c 5 \
  -p 2 \
  -mdp 50 \
  -silent \
  -o ASM/Katana/outputs/amplifysec-katana-urls.txt
```

Backend-friendly JSONL crawl with additional noise reduction:

```bash
katana -u ASM/Katana/inputs/amplifysec-live-urls.txt \
  -d 2 \
  -rl 20 \
  -c 5 \
  -p 2 \
  -mdp 30 \
  -iqp \
  -fsu \
  -silent \
  -j \
  -ob \
  -or \
  -o ASM/Katana/outputs/amplifysec-katana-urls.jsonl
```

Deduplicate URL output:

```bash
sort -u ASM/Katana/outputs/amplifysec-katana-urls.txt > ASM/Katana/outputs/amplifysec-katana-urls-unique.txt
```

## Results

Live URLs received from HTTPX:

```text
6
```

Raw text crawl URLs:

```text
1412
```

Unique text crawl URLs:

```text
150
```

JSONL crawl records:

```text
119
```

Unique JSONL endpoints:

```text
98
```

Observed status codes in JSONL crawl:

```text
200 -> 27
401 -> 2
403 -> 1
404 -> 1
```

Top hosts observed:

```text
amplifysec.com           -> 61 records
cpanel.amplifysec.com    -> 51 records
go.cpanel.net            -> 2 records
cpcalendars.amplifysec.com -> 1 record
webdisk.amplifysec.com     -> 1 record
cpcontacts.amplifysec.com  -> 1 record
mail.amplifysec.com        -> 1 record
www.amplifysec.com         -> 1 record
```

Key findings from crawl:

```text
WordPress application structure detected.
WordPress REST API endpoint discovered: /wp-json/
WordPress page API endpoint discovered: /wp-json/wp/v2/pages/114
xmlrpc.php reference discovered and returned 403.
Elementor, Elementor Pro, ElementsKit, MetForm, and Gutenify theme assets observed.
cPanel login paths and reset password route discovered.
```

Notable URLs:

```text
https://amplifysec.com/wp-json/
https://amplifysec.com/wp-json/wp/v2/pages/114
https://amplifysec.com/xmlrpc.php?rsd
https://cpanel.amplifysec.com
https://cpanel.amplifysec.com/resetpass?start=1
https://cpanel.amplifysec.com/cPanel_magic_revision_1750097814/unprotected/cpanel/style_v2_optimized.css
https://amplifysec.com/wp-content/plugins/elementor-pro/assets/js/frontend.min.js?ver=3.19.2
https://amplifysec.com/wp-content/plugins/elementor/assets/js/frontend.min.js?ver=3.35.7
https://amplifysec.com/wp-content/plugins/elementskit-lite/widgets/init/assets/js/widget-scripts.js?ver=3.8.1
https://amplifysec.com/wp-content/plugins/metform/public/assets/lib/cute-alert/cute-alert.js?ver=4.1.3
```

## Notes

- Katana output can be noisy, especially on login portals with locale links.
- `-iqp` and `-fsu` help reduce duplicate query-parameter and similar-path noise.
- TXT output is useful for manual review and demo reporting.
- JSONL output is preferred for backend parsing.
- Katana does not confirm vulnerabilities by itself; it expands the URL/endpoint inventory for Nuclei.
- The next ASM pipeline step should be Nuclei against:
  - HTTPX live URLs
  - selected Katana-discovered URLs
  - optionally Naabu host:port output
