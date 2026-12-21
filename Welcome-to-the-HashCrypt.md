# HashCrypt Documentation

**HashCrypt 2.5.8**

HashCrypt is a Python-based hash identification and password-auditing toolkit with an experimental native Rust backend. It is designed for authorized security assessments, educational coursework, and controlled laboratory environments.

HashCrypt combines hash identification, dictionary and brute-force candidate searches, mixed-algorithm hashlist processing, mutation rules, asynchronous jobs, a command-line interface, and a modern Astro + React dashboard served locally through Flask.

It also provides SQLite-based audit history, analytics, CSV/JSON exports, optional encrypted plaintext retention, and Python/Rust audit compatibility.

**HashCrypt does not decrypt hashes.** It hashes candidate values and compares the resulting digests against supplied targets.

---

## What's New in v2.5.8

HashCrypt 2.5.8 is a maintenance and frontend-dependency release for Windows x64 and Linux x86_64. It updates the Astro dashboard dependencies, reconciles the frontend lockfile, and preserves the existing dependency override required for the frontend dependency tree.

### Frontend Dependency Updates

- Updates Astro to **7.5.2**.
- Updates Lucide React to **1.94.0**.
- Reconciles the frontend package lockfile with the updated dependency versions.
- Preserves the `css-what` dependency override in the frontend manifest and lockfile.
- Keeps the existing separation between the Python package, Astro frontend, and Rust crate versioning.

### v2.5.8 Release Verification

- Windows x64 portable build completed successfully.
- Linux x86_64 portable build completed successfully.
- Windows clean-runner verification completed successfully.
- Linux clean-runner verification completed successfully.
- SHA-256 checksums and build-provenance files were generated and attached.
- The portable release workflow completed successfully with **5/5 jobs**.
- The full release-source CI run included additional integration testing; consult the linked workflow for its final job status rather than treating the portable release result as a substitute for the full CI suite.

**Official release:** [[HashCrypt v2.5.8](https://github.com/abdelrhman-elmsawy/HashCrypt/releases/tag/v2.5.8)](https://github.com/abdelrhman-elmsawy/HashCrypt/releases/tag/v2.5.8)

**Release source commit:** [[8d70482](https://github.com/abdelrhman-elmsawy/HashCrypt/commit/8d70482060da81c39cdaa42dfa3cf0a76234ad9a)](https://github.com/abdelrhman-elmsawy/HashCrypt/commit/8d70482060da81c39cdaa42dfa3cf0a76234ad9a)

**Portable release workflow:** [5/5 jobs successful](https://github.com/abdelrhman-elmsawy/HashCrypt/actions/runs/50765212075)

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
| Async Jobs | Provides the Python single-worker job lifecycle and the separate Rust multi-job asynchronous lifecycle |
| Pause / Resume | Provides backend-specific job controls and checkpoint-based recovery, with same-backend resume only |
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
- Python Jobs API workflows and experimental Rust asynchronous jobs.
- Dictionary and brute-force configuration.
- Mixed-format hashlist workflows.
- Wordlist management and dictionary mutation.
- Live progress, execution speed, and ETA.
- Python job creation, listing, per-job detail, pause, resume, and cancellation through stable job IDs.
- Backend-specific checkpoint inspection, recovery, validation, and supported discard actions.
- A compatibility bridge for older Python servers that expose list-only Jobs capabilities; stable-ID detail actions are disabled on that legacy path.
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

Python remains the default full-featured application and now exposes its own ID-based Jobs API while retaining one current worker per process. Rust is experimental, supports multiple asynchronous jobs, and does not replace the Python application.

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

Recovered plaintext is not stored by default. Job snapshots and checkpoint metadata are redacted and do not expose recovered plaintext or candidate data.

Optional encrypted retention uses AES-256-GCM with PBKDF2-HMAC-SHA256 key derivation. Encrypted values remain hidden until explicitly unlocked through a valid unlock session.

Python and Rust support compatible HCPT v1 encrypted-audit data.

Treat audit databases and exported records as sensitive information.

## Portable Releases

Prebuilt Windows and Linux applications are distributed through GitHub Releases.

**Target documentation version: v2.5.8**

The official **v2.5.8** release was published on **December 21, 2026**. The portable release workflow completed its Windows x64 and Linux x86_64 builds, clean-runner verification, checksum/provenance generation, and publication successfully.

Release assets:

- [[Windows x64 portable ZIP](https://github.com/abdelrhman-elmsawy/HashCrypt/releases/download/v2.5.8/hashcrypt-2.5.8-windows-x64.zip)](https://github.com/abdelrhman-elmsawy/HashCrypt/releases/download/v2.5.8/hashcrypt-2.5.8-windows-x64.zip).
- [[Linux x86_64 portable TAR.GZ](https://github.com/abdelrhman-elmsawy/HashCrypt/releases/download/v2.5.8/hashcrypt-2.5.8-linux-x86_64.tar.gz)](https://github.com/abdelrhman-elmsawy/HashCrypt/releases/download/v2.5.8/hashcrypt-2.5.8-linux-x86_64.tar.gz).
- [[SHA-256 checksums](https://github.com/abdelrhman-elmsawy/HashCrypt/releases/download/v2.5.8/SHA256SUMS.txt)](https://github.com/abdelrhman-elmsawy/HashCrypt/releases/download/v2.5.8/SHA256SUMS.txt).
- [[Build provenance](https://github.com/abdelrhman-elmsawy/HashCrypt/releases/download/v2.5.8/BUILD-PROVENANCE.txt)](https://github.com/abdelrhman-elmsawy/HashCrypt/releases/download/v2.5.8/BUILD-PROVENANCE.txt).

[[View all HashCrypt releases](https://github.com/abdelrhman-elmsawy/HashCrypt/releases)](https://github.com/abdelrhman-elmsawy/HashCrypt/releases) · [[Download latest release](https://github.com/abdelrhman-elmsawy/HashCrypt/releases/latest)](https://github.com/abdelrhman-elmsawy/HashCrypt/releases/latest)

These are portable console applications with a browser-based local dashboard, not native desktop GUI installers.

The Windows executable is not code-signed. Linux binaries target x86_64 systems with compatible glibc.

---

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

For repository-level technical documentation, see the project README and the `docs/` directory, especially:

- [API Contract](https://github.com/abdelrhman-elmsawy/HashCrypt/blob/main/docs/API-CONTRACT.md)
- [Flask to Astro behavior parity](https://github.com/abdelrhman-elmsawy/HashCrypt/blob/main/docs/ASTRO-FLASK-PARITY.md)
- [Launch readiness roadmap](https://github.com/abdelrhman-elmsawy/HashCrypt/blob/main/docs/LAUNCH-READINESS-ROADMAP.md)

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
| Documentation Version | 2.5.8 |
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