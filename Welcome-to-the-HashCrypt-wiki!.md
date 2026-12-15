<html>
<body>
<!--StartFragment--><h1><span>HashCrypt Documentation</span></h1><p><strong><span>HashCrypt 2.5.5</span></strong></p><p><span>HashCrypt is a Python-based hash identification and password-auditing toolkit with an experimental native Rust backend. It is designed for authorized security assessments, educational coursework, and controlled laboratory environments.</span></p><p><span>HashCrypt combines hash identification, dictionary and brute-force candidate searches, mixed-algorithm hashlist processing, mutation rules, asynchronous jobs, a command-line interface, and a modern Astro + React dashboard served locally through Flask.</span></p><p><span>It also provides SQLite-based audit history, analytics, CSV/JSON exports, optional encrypted plaintext retention, and Python/Rust audit compatibility.</span></p><p><strong><span>HashCrypt does not decrypt hashes.</span></strong><span> It hashes candidate values and compares the resulting digests against supplied targets.</span></p><div><hr></div><h2><span>What's New in v2.5.5</span></h2><p><span>HashCrypt 2.5.5 is a stable maintenance release for Windows x64 and Linux x86_64. Its main change is improved reliability of Python dashboard checkpoints on Windows.</span></p><h3><span>Windows Checkpoint Reliability</span></h3><ul><li><p><span>Serializes checkpoint reads, writes, and deletion within the running Python process, preventing dashboard polling from racing an in-process checkpoint replacement.</span></p></li><li><p><span>Retries transient Windows </span><code><span>PermissionError</span></code><span> sharing violations during atomic </span><code><span>os.replace</span></code><span>, using a bounded exponential backoff.</span></p></li><li><p><span>Keeps checkpoint writes atomic by writing to a temporary file in the same directory before replacement.</span></p></li><li><p><span>Removes incomplete temporary files if a save ultimately fails; the previous valid checkpoint is not intentionally deleted before a successful replacement.</span></p></li><li><p><span>Keeps checkpoint payloads bounded and JSON-safe. Recovered plaintext is not stored in checkpoint files.</span></p></li><li><p><span>Preserves separate Python and Rust checkpoint formats and same-backend-only resume behavior.</span></p></li></ul><h3><span>v2.5.5 Verification</span></h3><ul><li><p><span>Python self-tests: </span><strong><span>841 passed / 0 failed</span></strong><span> on each supported Python version (3.9–3.13).</span></p></li><li><p><span>Rust crate tests: </span><strong><span>84 passed / 0 failed</span></strong><span> on Ubuntu and </span><strong><span>83 passed / 0 failed</span></strong><span> on Windows.</span></p></li><li><p><span>Astro desktop/mobile Chromium browser suite: </span><strong><span>158 passed</span></strong><span>.</span></p></li><li><p><span>Live Python Flask and Rust Axum browser integration: </span><strong><span>43 passed</span></strong><span>, including dictionary searches, raw/salted/adaptive/encoded formats, mixed hashlists, job lifecycle controls, and Rust process-restart checkpoint recovery.</span></p></li><li><p><span>CodeQL analysis completed successfully for Python, Rust, JavaScript/TypeScript, and GitHub Actions.</span></p></li><li><p><span>Windows x64 and Linux x86_64 portable builds passed clean-runner extraction and smoke verification.</span></p></li></ul><p><strong><span>Official release:</span></strong><span> </span><a href="https://github.com/abdelrhman-elmsawy/HashCrypt/releases/tag/v2.5.5"><span>HashCrypt v2.5.5</span></a></p><p><strong><span>Source commit:</span></strong><span> </span><a href="https://github.com/abdelrhman-elmsawy/HashCrypt/commit/9211b4eb4f00656f33e02b857fc4d957d321a8c2"><span>9211b4e</span></a></p><div><hr></div><h2><span>Project Overview</span></h2><p><span>HashCrypt is built around five core components:</span></p><ul><li><p><strong><span>Hash Identification:</span></strong><span> Analyzes hash structure, length, character composition, and recognizable format markers to rank possible algorithms.</span></p></li><li><p><strong><span>Candidate Search:</span></strong><span> Performs bounded dictionary and brute-force searches, including salted and adaptive formats where supported.</span></p></li><li><p><strong><span>Multi-Backend Execution:</span></strong><span> Provides the full-featured Python engine and an experimental Rust CLI/API with asynchronous job support.</span></p></li><li><p><strong><span>User Interfaces:</span></strong><span> Provides a command-line interface and a modern Astro + React dashboard served locally through Flask.</span></p></li><li><p><strong><span>Audit &amp; Analytics:</span></strong><span> Stores local audit records in SQLite and provides history, filtering, statistics, reports, and CSV/JSON exports.</span></p></li></ul><h2><span>Key Features</span></h2>
Feature | Description
-- | --
Hash Identification | Analyzes and ranks possible hash formats
Dictionary Search | Tests candidates from supplied or bundled wordlists
Brute-Force Search | Generates candidates from configurable character sets and length ranges
Mixed-Algorithm Hashlists | Processes multiple algorithm-qualified targets in a shared candidate pass
Salted Hash Search | Supports explicit password+salt and salt+password formats
Adaptive Hash Verification | Supports bounded verification of selected encoded password formats
Dictionary Mutation | Expands wordlists using configurable transformation rules
Async Jobs | Supports asynchronous Rust search jobs
Pause / Resume | Supports job control and checkpoint-based recovery
Live Monitoring | Displays progress, attempts, execution speed, and ETA
Astro + React Dashboard | Provides the production dashboard interface
Audit History | Records completed search passes in SQLite
Audit Analytics | Provides algorithm comparisons and daily activity trends
CSV / JSON Export | Exports filtered audit records
Encrypted Audit Data | Supports optional AES-256-GCM encrypted plaintext retention
Python / Rust Compatibility | Supports compatible audit storage and encrypted-audit interoperability

<p><strong><span>Repository:</span></strong><span> </span><a href="https://github.com/abdelrhman-elmsawy/HashCrypt"><span>https://github.com/abdelrhman-elmsawy/HashCrypt</span></a></p><p><strong><span>Issues &amp; Bug Reports:</span></strong><span> </span><a href="https://github.com/abdelrhman-elmsawy/HashCrypt/issues"><span>https://github.com/abdelrhman-elmsawy/HashCrypt/issues</span></a></p><p><strong><span>Releases:</span></strong><span> </span><a href="https://github.com/abdelrhman-elmsawy/HashCrypt/releases"><span>https://github.com/abdelrhman-elmsawy/HashCrypt/releases</span></a></p><div><hr></div><p><em><span>HashCrypt — Built for learning, testing, and authorized security auditing.</span></em></p><!--EndFragment-->
</body>
</html># HashCrypt Documentation

**HashCrypt 2.5.5**

HashCrypt is a Python-based hash identification and password-auditing toolkit with an experimental native Rust backend. It is designed for authorized security assessments, educational coursework, and controlled laboratory environments.

HashCrypt combines hash identification, dictionary and brute-force candidate searches, mixed-algorithm hashlist processing, mutation rules, asynchronous jobs, a command-line interface, and a modern Astro + React dashboard served locally through Flask.

It also provides SQLite-based audit history, analytics, CSV/JSON exports, optional encrypted plaintext retention, and Python/Rust audit compatibility.

**HashCrypt does not decrypt hashes.** It hashes candidate values and compares the resulting digests against supplied targets.

---

## What's New in v2.5.5

HashCrypt 2.5.5 is a stable maintenance release for Windows x64 and Linux x86_64. Its main change is improved reliability of Python dashboard checkpoints on Windows.

### Windows Checkpoint Reliability

- Serializes checkpoint reads, writes, and deletion within the running Python process, preventing dashboard polling from racing an in-process checkpoint replacement.
- Retries transient Windows `PermissionError` sharing violations during atomic `os.replace`, using a bounded exponential backoff.
- Keeps checkpoint writes atomic by writing to a temporary file in the same directory before replacement.
- Removes incomplete temporary files if a save ultimately fails; the previous valid checkpoint is not intentionally deleted before a successful replacement.
- Keeps checkpoint payloads bounded and JSON-safe. Recovered plaintext is not stored in checkpoint files.
- Preserves separate Python and Rust checkpoint formats and same-backend-only resume behavior.

### v2.5.5 Verification

- Python self-tests: **841 passed / 0 failed** on each supported Python version (3.9–3.13).
- Rust crate tests: **84 passed / 0 failed** on Ubuntu and **83 passed / 0 failed** on Windows.
- Astro desktop/mobile Chromium browser suite: **158 passed**.
- Live Python Flask and Rust Axum browser integration: **43 passed**, including dictionary searches, raw/salted/adaptive/encoded formats, mixed hashlists, job lifecycle controls, and Rust process-restart checkpoint recovery.
- CodeQL analysis completed successfully for Python, Rust, JavaScript/TypeScript, and GitHub Actions.
- Windows x64 and Linux x86_64 portable builds passed clean-runner extraction and smoke verification.

**Official release:** [[HashCrypt v2.5.5](https://github.com/abdelrhman-elmsawy/HashCrypt/releases/tag/v2.5.5)](https://github.com/abdelrhman-elmsawy/HashCrypt/releases/tag/v2.5.5)

**Source commit:** [[9211b4e](https://github.com/abdelrhman-elmsawy/HashCrypt/commit/9211b4eb4f00656f33e02b857fc4d957d321a8c2)](https://github.com/abdelrhman-elmsawy/HashCrypt/commit/9211b4eb4f00656f33e02b857fc4d957d321a8c2)

---

## Project Overview

HashCrypt is built around five core components:

- **Hash Identification:** Analyzes hash structure, length, character composition, and recognizable format markers to rank possible algorithms.
- **Candidate Search:** Performs bounded dictionary and brute-force searches, including salted and adaptive formats where supported.
- **Multi-Backend Execution:** Provides the full-featured Python engine and an experimental Rust CLI/API with asynchronous job support.
- **User Interfaces:** Provides a command-line interface and a modern Astro + React dashboard served locally through Flask.
- **Audit & Analytics:** Stores local audit records in SQLite and provides history, filtering, statistics, reports, and CSV/JSON exports.

## Key Features

| Feature | Description |
|---|---|
| Hash Identification | Analyzes and ranks possible hash formats |
| Dictionary Search | Tests candidates from supplied or bundled wordlists |
| Brute-Force Search | Generates candidates from configurable character sets and length ranges |
| Mixed-Algorithm Hashlists | Processes multiple algorithm-qualified targets in a shared candidate pass |
| Salted Hash Search | Supports explicit password+salt and salt+password formats |
| Adaptive Hash Verification | Supports bounded verification of selected encoded password formats |
| Dictionary Mutation | Expands wordlists using configurable transformation rules |
| Async Jobs | Supports asynchronous Rust search jobs |
| Pause / Resume | Supports job control and checkpoint-based recovery |
| Live Monitoring | Displays progress, attempts, execution speed, and ETA |
| Astro + React Dashboard | Provides the production dashboard interface |
| Audit History | Records completed search passes in SQLite |
| Audit Analytics | Provides algorithm comparisons and daily activity trends |
| CSV / JSON Export | Exports filtered audit records |
| Encrypted Audit Data | Supports optional AES-256-GCM encrypted plaintext retention |
| Python / Rust Compatibility | Supports compatible audit storage and encrypted-audit interoperability |

## Supported Algorithms and Formats

HashCrypt supports raw digest, salted, adaptive, and encoded formats.

### Built-in Candidate-Search Engine

- MD5
- Raw MD4
- NTLM
- SHA-1
- RIPEMD-160
- SHA-224, SHA-256, SHA-384, SHA-512
- SHA-512/224 and SHA-512/256
- SHA3-224, SHA3-256, SHA3-384, SHA3-512
- BLAKE2b and BLAKE2s
- Legacy LM

### Salted Fast-Hash Formats

Eight explicit formats are supported:

- MD5 password+salt and salt+password
- SHA-1 password+salt and salt+password
- SHA-256 password+salt and salt+password
- SHA-512 password+salt and salt+password

### Encoded and Adaptive Formats

Depending on the selected backend and optional dependencies, bounded candidate verification is available for:

- bcrypt
- sha512crypt
- phpass
- MD5-crypt
- SHA-256-crypt
- PBKDF2-HMAC-SHA1/SHA256/SHA512
- Django PBKDF2 and Django SHA-1
- Drupal 7
- Joomla salted MD5
- ASP.NET Identity V3
- scrypt
- Argon2id, Argon2i, and Argon2d
- NetNTLMv1 and NetNTLMv2
- Kerberos 5 TGS-REP and AS-REP etype-23
- WPA PMKID and WPA EAPOL capture formats

**Important:** Encoded and adaptive candidate verification is subject to strict candidate and work-factor limits. Some formats recognized by the identifier remain identification-only.

Hash identification is heuristic. A matching length and character set do not prove which algorithm generated a hash.

For detailed support and backend differences, see the Supported Algorithms and Reference Feature Parity documentation.

## Requirements

- Python 3.9–3.13.
- Git for cloning the repository.
- Flask 2.3 or newer for the optional web dashboard.
- Rust stable toolchain for building the experimental Rust backend.
- Optional dependencies for encryption, adaptive formats, and production WSGI hosting.

## Quick Start

### Installation

Clone the repository:

```bash
git clone https://github.com/abdelrhman-elmsawy/HashCrypt.git
cd HashCrypt
```

Create and activate a virtual environment.

**Windows — PowerShell**

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
```

**Linux / Kali Linux**

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
```

Install the core application:

```bash
python -m pip install -e .
```

Install optional features as needed:

```bash
# Web dashboard
python -m pip install -e ".[web]"

# Encrypted audit plaintext storage
python -m pip install -e ".[secure]"

# Adaptive and encoded hash formats
python -m pip install -e ".[adaptive]"

# Combined installation
python -m pip install -e ".[web,secure,adaptive]"
```

### Basic Commands

Identify a hash:

```bash
hashcrypt identify <HASH>
```

Generate reference hashes:

```bash
hashcrypt gen dragon --algorithms md5 md4 ntlm sha256
```

Run a dictionary search:

```bash
hashcrypt crack <HASH> --algo md5 --threads 4
```

Run a brute-force search:

```bash
hashcrypt crack <HASH> --algo sha256 --brute abcxyz --lengths 1 3 --threads 4
```

Search multiple targets:

```bash
hashcrypt hashlist targets.txt -w wordlist.txt
```

View audit history and statistics:

```bash
hashcrypt history
hashcrypt stats
```

Export audit records:

```bash
hashcrypt export --format csv --output audit.csv
hashcrypt export --format json --output audit.json
```

Launch the local dashboard:

```bash
hashcrypt web --host 127.0.0.1 --port 5000
```

Open:

```text
http://127.0.0.1:5000/
```

## Web Dashboard

The production dashboard is built with Astro + React and served locally through the optional Flask application.

It includes:

- Hash identification and format selection.
- Python search sessions and experimental Rust jobs.
- Dictionary and brute-force configuration.
- Mixed-format hashlist workflows.
- Wordlist management and dictionary mutation.
- Live progress, execution speed, and ETA.
- Job cancellation and supported pause/resume workflows.
- Checkpoint recovery and validation.
- Audit history with filtering and export.
- Audit analytics and algorithm comparisons.
- Local benchmark workspace.
- Accessible desktop and mobile layouts.
- Light and dark themes.

The legacy Flask-rendered page remains available as a source fallback when built frontend assets are unavailable.

### Dashboard Security

The default dashboard is designed for local, single-operator use.

- The default local dashboard does not provide user authentication.
- Keep the default dashboard bound to loopback.
- Optional protected hosting supports HTTP Basic Authentication, hostname restrictions, and HTTPS-only same-origin mutations.
- The experimental Rust API remains loopback-only and is not approved for public remote deployment.

Do not expose unauthenticated dashboard or job-submission endpoints to untrusted networks.

## Experimental Rust Backend

HashCrypt includes a separate native Rust crate providing:

- Digest generation and hash identification.
- Bounded dictionary and brute-force searches.
- Salted and adaptive search workflows.
- Encoded-format candidate verification with safety limits.
- Mixed-format hashlists.
- Mutation-aware asynchronous jobs.
- Persisted job checkpoints and same-backend resume.
- Shared SQLite audit storage.
- Filtered CSV/JSON history export.
- Python-compatible encrypted-audit interoperability.
- A CLI and loopback-only Axum API.

Python remains the default full-featured application. Rust is experimental and does not replace the Python application.

Rust job checkpoints are distinct from Python dashboard checkpoints. Resume is backend-specific; cross-backend checkpoint conversion is not supported.

To build and test Rust:

```bash
cd rust
cargo test --all-targets
cargo build --release
```

See the Rust backend guide for detailed instructions.

## Audit History and Reporting

HashCrypt uses SQLite for local audit records.

The audit system supports:

- Successful and unsuccessful search-pass records.
- Algorithm-specific statistics.
- Attempt counts and execution duration.
- Hash rate and candidate counts.
- Algorithm and result filters.
- Partial target-hash search.
- Inclusive UTC date-range filtering.
- CSV and JSON exports.
- Daily activity reports and algorithm comparisons.

Recovered plaintext is not stored by default.

Optional encrypted retention uses AES-256-GCM with PBKDF2-HMAC-SHA256 key derivation. Encrypted values remain hidden until explicitly unlocked.

Python and Rust support compatible HCPT v1 encrypted-audit data.

Treat audit databases and exported records as sensitive information.

## Portable Releases

Prebuilt Windows and Linux applications are distributed through GitHub Releases.

**Target documentation version: v2.5.5**

Release assets are published on the GitHub Releases page when the corresponding release workflow completes successfully.

The official **v2.5.5** release is published and includes:

- [[Windows x64 portable ZIP](https://github.com/abdelrhman-elmsawy/HashCrypt/releases/download/v2.5.5/hashcrypt-2.5.5-windows-x64.zip)](https://github.com/abdelrhman-elmsawy/HashCrypt/releases/download/v2.5.5/hashcrypt-2.5.5-windows-x64.zip).
- [[Linux x86_64 portable TAR.GZ](https://github.com/abdelrhman-elmsawy/HashCrypt/releases/download/v2.5.5/hashcrypt-2.5.5-linux-x86_64.tar.gz)](https://github.com/abdelrhman-elmsawy/HashCrypt/releases/download/v2.5.5/hashcrypt-2.5.5-linux-x86_64.tar.gz).
- [[SHA-256 checksums](https://github.com/abdelrhman-elmsawy/HashCrypt/releases/download/v2.5.5/SHA256SUMS.txt)](https://github.com/abdelrhman-elmsawy/HashCrypt/releases/download/v2.5.5/SHA256SUMS.txt).
- [[Build provenance](https://github.com/abdelrhman-elmsawy/HashCrypt/releases/download/v2.5.5/BUILD-PROVENANCE.txt)](https://github.com/abdelrhman-elmsawy/HashCrypt/releases/download/v2.5.5/BUILD-PROVENANCE.txt).

[[View all HashCrypt releases](https://github.com/abdelrhman-elmsawy/HashCrypt/releases)](https://github.com/abdelrhman-elmsawy/HashCrypt/releases) · [[Download latest release](https://github.com/abdelrhman-elmsawy/HashCrypt/releases/latest)](https://github.com/abdelrhman-elmsawy/HashCrypt/releases/latest)

These are portable console applications with a browser-based local dashboard, not native desktop GUI installers.

The Windows executable is not code-signed. Linux binaries target x86_64 systems with compatible glibc.

## Security and Legacy Compatibility

HashCrypt supports historical hash and challenge-response formats for verification of existing records.

Some legacy formats require algorithms that are no longer recommended for modern password storage or encryption, including DES, MD5, and SHA-512 in specific historical constructions.

These implementations are retained only where required to reproduce the original legacy format during authorized verification.

- They must not be used to create new application credentials.
- They must not be used for new encryption or general-purpose security protection.
- New application password storage must use a dedicated password-hashing algorithm.
- Legacy verification paths remain subject to input, candidate, and work-factor limits.

CodeQL exceptions, where used, document intentional legacy compatibility behavior. They do not indicate that the underlying legacy algorithms are secure.

## Documentation

Detailed guides are available in this Wiki:

- [[Getting Started]]
- [[Installation & Setup]]
- [[CLI Reference]]
- [[Supported Algorithms]]
- [[Rust Backend]]
- [[Web Dashboard]]
- [[Hashlist & Mutation]]
- [[Async Jobs & Checkpoints]]
- [[Audit History & Reports]]
- [[Security & Privacy]]
- [[Troubleshooting]]
- [[Changelog]]

For repository-level technical documentation, see the project README and the `docs/` directory.

## Security & Authorized Use

HashCrypt is intended strictly for:

- Educational coursework.
- Controlled laboratory environments.
- Authorized password-security assessments.
- Systems and data that you own or have explicit permission to test.

Never use this software to access accounts, systems, or data without authorization.

Always protect wordlists, audit databases, exported records, and recovered credentials.

HashCrypt is an auditing and educational tool, not a password-storage system.

## Project Information

| Property | Details |
|---|---|
| Project | HashCrypt |
| Documentation Version | 2.5.5 |
| Status | Stable |
| Primary Language | Python |
| Experimental Backend | Rust |
| Supported Python | 3.9–3.13 |
| Database | SQLite |
| Dashboard | Astro + React, served by Flask |
| License | MIT |
| Maintainer | Abdelrhman Elmsawy |

**Repository:** https://github.com/abdelrhman-elmsawy/HashCrypt

**Issues & Bug Reports:** https://github.com/abdelrhman-elmsawy/HashCrypt/issues

**Releases:** https://github.com/abdelrhman-elmsawy/HashCrypt/releases

---

*HashCrypt — Built for learning, testing, and authorized security auditing.*