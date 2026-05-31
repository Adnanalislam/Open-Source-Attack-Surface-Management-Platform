# ASM — Attack Surface Management Platform (Free Tier)

> **Security Platform** — Open-source ASM pipeline for automated attack surface discovery, DNS validation, service fingerprinting, port scanning, web crawling, and vulnerability detection.

---

## What is this?

This folder contains the complete documentation for the **ASM (Attack Surface Management)** module of the Security Platform — a unified security product that wraps open-source tools behind a single customer-facing UI.

The ASM module runs **6 open-source tools in sequence** against a target domain. Each tool's output feeds the next stage. The customer sees one clean dashboard — not 6 separate tool outputs.

This is the **Free Tier** implementation using passive-first, rate-limited, non-destructive scanning.

---

## Pipeline Overview

```
Target Domain
     │
     ▼
┌─────────────┐
│  Subfinder  │  Stage 1 — Passive subdomain discovery (40+ OSINT sources)
└──────┬──────┘
       │  subdomains.txt
       ▼
┌─────────────┐
│    DNSX     │  Stage 2 — DNS validation & record collection (A, MX, NS, TXT)
└──────┬──────┘
       │  dns-valid-hosts.txt
       ▼
┌─────────────┐
│    HTTPX    │  Stage 3 — Live HTTP/HTTPS service detection + tech fingerprinting
└──────┬──────┘
       │  live-urls.txt
      ┌┴──────────────┐
      │               │
      ▼               ▼
┌──────────┐   ┌──────────┐
│  Naabu   │   │  Katana  │  Stage 4 — Port discovery / Stage 5 — Web crawling
└──────────┘   └────┬─────┘
                    │  crawled-urls.txt
                    ▼
             ┌────────────┐
             │   Nuclei   │  Stage 6 — Template-based vulnerability & exposure scanning
             └────────────┘
                    │
                    ▼
              findings.jsonl
```

---

## Real Scan Results (Target: amplifysec.com)

| Stage | Tool | Result |
|-------|------|--------|
| 1 | Subfinder | 8 subdomains discovered |
| 2 | DNSX | 6 of 8 resolved (autodiscover, webmail → NXDOMAIN) |
| 3 | HTTPX | 6 live services — LiteSpeed + HTTP/3 — **cpanel exposed (HTTP 200)** |
| 4 | Naabu | 12 open ports on 124.217.241.106 (FTP, SMTP, DNS, HTTP, POP3, IMAP, HTTPS...) |
| 5 | Katana | 150 URLs — WordPress REST API, xmlrpc.php, plugin versions disclosed |
| 6 | Nuclei | 49 findings (info) — WordPress 6.9.4, Elementor, ElementsKit, MetForm, missing headers |

---

## Folder Structure

```
ASM/
├── README.md                              ← This file
├── ASM_Architecture & Workflow.docx         ← Full platform architecture, component responsibilities, 16-step workflow
├── ASM_Commands.docx                      ← Complete command reference for all 6 tools (this repo's primary reference)

├── Subfinder/                             ← Stage 1 — Subdomain Discovery
│   ├── Subfinder R&D Notes.md
│   ├── outputs
│      ├──amplifysec-subdomains-sorted.txt
       ├──amplifysec-subdomains-verbose.txt
       ├──amplifysec-subdomains.jsonl
       ├──amplifysec-subdomains.txt

├── DNSX/                                  ← Stage 2 — DNS Validation
│   ├── DNSX R&D Notes.md
│   ├── inputs
       ├── amplifysec-domain.txt
│   └── outputs
       ├──amplifysec-dns-a.jsonl
       ├──amplifysec-dns-a.txt
       ├──amplifysec-dns-recon.txt
     

├── HTTPX/                                 ← Stage 3 — Live Service Detection
│   ├── HTTPX R&D Notes.md
│   ├── inputs
       ├── amplifysec-dns-valid-hosts.txt
│   └── outputs
       ├──amplifysec-httpx-live.jsonl
       ├──amplifysec-httpx-live.txt

├── Naabu/                                 ← Stage 4 — Port Discovery
│   ├──Naabu R&D Notes.md
│   ├── inputs
       ├── amplifysec-hostnames.txt
│      └── amplifysec-ips.txt
    └── outputs
       ├──amplifysec-naabu-hostnames-unique.txt
       ├──amplifysec-naabu-hostnames.jsonl
       ├──amplifysec-naabu-hostnames.txt
       ├──amplifysec-naabu-ips-unique.txt
       ├──amplifysec-naabu-ips.jsonl
       ├──amplifysec-naabu-ips.txt
       ├──amplifysec-naabu-passive-ips.txt

├── Katana/                                ← Stage 5 — Web Crawling
│   ├── Katana R&D Notes.md
│   ├── inputs
       ├──amplifysec-live-urls.txt
    ├──outputs
       ├──amplifysec-katana-urls-unique.txt
       ├──amplifysec-katana-urls.jsonl
       ├──amplifysec-katana-urls.txt


└── Nuclei/                                ← Stage 6 — Vulnerability Scanning
    ├── Nuclei R&D Notes.md
    ├── inputs
       ├──amplifysec-httpx-live-urls.txt
       ├──nuclei-baseline-templates.txt
   ├──outputs
       ├──amplifysec-nuclei-baseline-findings.jsonl
       ├──amplifysec-nuclei-baseline-findings.txt
       ├──amplifysec-nuclei-httpx-findings.txt
```

---

## Tools Reference

| Tool | Stage | Function | Source |
|------|-------|----------|--------|
| [Subfinder](https://github.com/projectdiscovery/subfinder) | 1 | Passive subdomain enumeration | ProjectDiscovery |
| [DNSX](https://github.com/projectdiscovery/dnsx) | 2 | DNS resolution & record collection | ProjectDiscovery |
| [HTTPX](https://github.com/projectdiscovery/httpx) | 3 | HTTP/HTTPS probing & tech detection | ProjectDiscovery |
| [Naabu](https://github.com/projectdiscovery/naabu) | 4 | Fast port scanner | ProjectDiscovery |
| [Katana](https://github.com/projectdiscovery/katana) | 5 | Web crawler & endpoint discovery | ProjectDiscovery |
| [Nuclei](https://github.com/projectdiscovery/nuclei) | 6 | Template-based vulnerability scanner | ProjectDiscovery |

All tools are open-source, MIT licensed, built by [ProjectDiscovery](https://projectdiscovery.io).

---

## Quick Start — Full Pipeline (macOS)

### Install all tools
```bash
brew install subfinder dnsx httpx naabu katana nuclei
nuclei -update-templates
```

### Run full pipeline against a target
```bash
TARGET=example.com
OUTDIR=./asm-output && mkdir -p $OUTDIR

# Stage 1 — Subdomain discovery
subfinder -d $TARGET -all -silent -o $OUTDIR/subdomains.txt

# Stage 2 — DNS validation
dnsx -l $OUTDIR/subdomains.txt -a -resp -silent -o $OUTDIR/dns-valid-hosts.txt

# Stage 3 — Live service detection
awk '{print $1}' $OUTDIR/dns-valid-hosts.txt > $OUTDIR/hosts-only.txt
httpx -l $OUTDIR/hosts-only.txt -silent -json -status-code -title -tech-detect -server -ip -o $OUTDIR/live-services.jsonl
cat $OUTDIR/live-services.jsonl | python3 -c "import sys,json; [print(json.loads(l)['url']) for l in sys.stdin]" > $OUTDIR/live-urls.txt

# Stage 4 — Port scanning
naabu -l $OUTDIR/hosts-only.txt -top-ports 100 -rate 50 -scan-type c -silent -json -o $OUTDIR/ports.jsonl

# Stage 5 — Web crawling
katana -u $OUTDIR/live-urls.txt -d 2 -rl 20 -c 5 -iqp -fsu -silent -j -o $OUTDIR/crawled.jsonl

# Stage 6 — Vulnerability scanning
nuclei -l $OUTDIR/live-urls.txt -tags tech-detect,misconfig,headers,exposure -rl 10 -c 5 -no-interactsh -silent -j -o $OUTDIR/findings.jsonl

echo "Pipeline complete. Results in $OUTDIR/"
```

---

## Platform Context

This ASM module is one of several scanners in the **Security Platform**:

| Scan Type | Scanner | Status |
|-----------|---------|--------|
| Web Application | ZAP | Active |
| Infrastructure | OpenVAS | Active |
| Exposure | Nuclei (standalone) | Active |
| Mobile (Android/iOS) | MobSF | Active |
| Cloud Security (CSPM) | Prowler | Active |
| **Attack Surface (ASM)** | **This module** | **Active — Free Tier** |

---

## Free Tier Scope

The free tier uses **passive-first, rate-limited, non-destructive** scanning:

- **Subfinder**: passive OSINT only — zero packets to target
- **DNSX**: standard DNS queries only — no brute force
- **HTTPX**: HTTP probing — no fuzzing, no auth bypass
- **Naabu**: top-100 ports, rate 50 pps — no full port range
- **Katana**: depth 2, rate 20 req/s — no authenticated crawling
- **Nuclei**: `tech-detect`, `misconfig`, `headers`, `exposure` tags only — no CVE exploits

---


