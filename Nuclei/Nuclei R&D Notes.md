# Nuclei R&D Notes

Target domain:

```text
amplifysec.com
```

Input:

```text
ASM/Nuclei/inputs/amplifysec-httpx-live-urls.txt
```

Tool:

```text
Nuclei v3.6.1
Nuclei templates v10.3.5
```

Purpose:

```text
Run template-based vulnerability, exposure, misconfiguration, and technology checks against confirmed live web services.
```

## Scope Decision

Nuclei should run after HTTPX and Katana.

```text
Subfinder -> DNSX -> HTTPX -> Naabu -> Katana -> Nuclei
```

For the free-tier ASM baseline, Nuclei should not run a huge broad scan by default. A broad tag-based scan was tested and found to be too slow/noisy for this tier.

Recommended baseline approach:

```text
Use exact, curated templates based on evidence from HTTPX and Katana.
Avoid fuzzing, DoS, brute-force, intrusive, and OAST/interactsh templates by default.
```

## Commands Run

Prepare Nuclei input from HTTPX live URLs:

```bash
cp ASM/Katana/inputs/amplifysec-live-urls.txt ASM/Nuclei/inputs/amplifysec-httpx-live-urls.txt
```

Curated baseline template list:

```text
ASM/Nuclei/inputs/nuclei-baseline-templates.txt
```

Human-readable baseline scan:

```bash
nuclei -l ASM/Nuclei/inputs/amplifysec-httpx-live-urls.txt \
  -t ASM/Nuclei/inputs/nuclei-baseline-templates.txt \
  -rl 10 \
  -c 5 \
  -bs 5 \
  -retries 1 \
  -timeout 8 \
  -no-interactsh \
  -silent \
  -o ASM/Nuclei/outputs/amplifysec-nuclei-baseline-findings.txt
```

Backend-friendly JSONL baseline scan:

```bash
nuclei -l ASM/Nuclei/inputs/amplifysec-httpx-live-urls.txt \
  -t ASM/Nuclei/inputs/nuclei-baseline-templates.txt \
  -rl 10 \
  -c 5 \
  -bs 5 \
  -retries 1 \
  -timeout 8 \
  -no-interactsh \
  -silent \
  -j \
  -or \
  -ot \
  -o ASM/Nuclei/outputs/amplifysec-nuclei-baseline-findings.jsonl
```

## Results

Input live URLs:

```text
6
```

Findings generated:

```text
49
```

Severity distribution:

```text
info -> 49
```

Template match summary:

```text
wordpress-detect                  -> 2
wordpress-passive-detection       -> 4
wordpress-login                   -> 2
robots-txt                        -> 2
sitemap-detect                    -> 1
http-missing-security-headers     -> 38
```

Detected WordPress version:

```text
6.9.4
```

Detected WordPress plugins:

```text
elementor
elementor-pro
elementskit-lite
header-footer-elementor
metform
```

Detected WordPress theme:

```text
gutenify-infi
```

Detected exposed/login-related URLs:

```text
https://www.amplifysec.com/wp-login.php
https://mail.amplifysec.com/wp-login.php
https://cpanel.amplifysec.com/robots.txt
https://mail.amplifysec.com/robots.txt
https://mail.amplifysec.com/sitemap.xml
```

Missing security header observations were reported on:

```text
webdisk.amplifysec.com
cpcontacts.amplifysec.com
cpanel.amplifysec.com
cpcalendars.amplifysec.com
```

Common missing headers observed:

```text
Content-Security-Policy
Permissions-Policy
X-Permitted-Cross-Domain-Policies
Cross-Origin-Embedder-Policy
Cross-Origin-Opener-Policy
Cross-Origin-Resource-Policy
Strict-Transport-Security
Referrer-Policy
X-Frame-Options
X-Content-Type-Options
```

## Notes

- All findings from this baseline were informational.
- No high/critical vulnerability was confirmed by the curated baseline scan.
- Missing security headers should be treated as posture/hardening findings, not exploitable vulnerabilities by themselves.
- WordPress plugin/theme/version detection is useful for customer-facing ASM inventory and later CVE correlation.
- The broad tag-based scan was intentionally avoided for default usage because it is slower and noisier.
- For an advanced/paid tier, Nuclei can support deeper template profiles, CVE-specific scans, authenticated scans, and controlled DAST/fuzzing.
