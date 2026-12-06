<html>
<body>
<!--StartFragment--><h1><span>HashCrypt Documentation</span></h1><p><strong><span>HashCrypt 2.2.0 — Beta</span></strong></p><p><span>HashCrypt is a Python-based hash identification and password-auditing toolkit designed for authorized security assessments, educational coursework, and controlled lab environments.</span></p><p><span>It combines hash analysis, dictionary and brute-force candidate searches, a command-line interface, an optional local web dashboard, and SQLite-based audit logging.</span></p><p><strong><span>HashCrypt does not decrypt hashes.</span></strong><span> It hashes candidate values and compares the resulting digests against the supplied target.</span></p><div><hr></div><h2><span>Project Overview</span></h2><p><span>HashCrypt is built around four core components:</span></p><ul><li><p><strong><span>Hash Identification:</span></strong><span> Analyzes hash structure, length, character composition, and recognizable format markers to rank possible algorithms.</span></p></li><li><p><strong><span>Candidate Search:</span></strong><span> Performs dictionary-based and brute-force searches using configurable parameters.</span></p></li><li><p><strong><span>User Interfaces:</span></strong><span> Provides a command-line interface and an optional Flask web dashboard.</span></p></li><li><p><strong><span>Audit &amp; Analytics:</span></strong><span> Stores local audit records in SQLite and provides statistics, filtering, reports, and CSV export.</span></p></li></ul><h2><span>Key Features</span></h2>
Feature | Description
-- | --
Hash Identification | Detects and ranks possible hash formats
Dictionary Search | Tests candidates from a supplied wordlist
Brute-Force Search | Generates candidates from a configurable character set
Multi-Algorithm Mode | Tests compatible algorithms when the format is ambiguous
Multiprocessing | Supports process-based execution
Live Monitoring | Displays progress, attempts, and execution speed
Web Dashboard | Provides a local browser-based interface
Audit History | Records completed search passes in SQLite
Audit Analytics | Provides algorithm comparisons and activity trends
CSV Export | Exports filtered audit records

<p><strong><span>Repository:</span></strong><span> </span><a href="https://github.com/abdelrhman-elmsawy/HashCrypt"><span>https://github.com/abdelrhman-elmsawy/HashCrypt</span></a></p><p><strong><span>Issues &amp; Bug Reports:</span></strong><span> </span><a href="https://github.com/abdelrhman-elmsawy/HashCrypt/issues"><span>https://github.com/abdelrhman-elmsawy/HashCrypt/issues</span></a></p><p><strong><span>License:</span></strong><span> MIT License</span></p><div><hr></div><p><em><span>HashCrypt — Built for learning, testing, and authorized security auditing.</span></em></p><!--EndFragment-->
</body>
</html># HashCrypt Documentation

**HashCrypt 2.2.0 — Beta**

HashCrypt is a Python-based hash identification and password-auditing toolkit designed for authorized security assessments, educational coursework, and controlled lab environments.

It combines hash analysis, dictionary and brute-force candidate searches, a command-line interface, an optional local web dashboard, and SQLite-based audit logging.

**HashCrypt does not decrypt hashes.** It hashes candidate values and compares the resulting digests against the supplied target.

---

## Project Overview

HashCrypt is built around four core components:

- **Hash Identification:** Analyzes hash structure, length, character composition, and recognizable format markers to rank possible algorithms.
- **Candidate Search:** Performs dictionary-based and brute-force searches using configurable parameters.
- **User Interfaces:** Provides a command-line interface and an optional Flask web dashboard.
- **Audit & Analytics:** Stores local audit records in SQLite and provides statistics, filtering, reports, and CSV export.

## Key Features

| Feature | Description |
|---|---|
| Hash Identification | Detects and ranks possible hash formats |
| Dictionary Search | Tests candidates from a supplied wordlist |
| Brute-Force Search | Generates candidates from a configurable character set |
| Multi-Algorithm Mode | Tests compatible algorithms when the format is ambiguous |
| Multiprocessing | Supports process-based execution |
| Live Monitoring | Displays progress, attempts, and execution speed |
| Web Dashboard | Provides a local browser-based interface |
| Audit History | Records completed search passes in SQLite |
| Audit Analytics | Provides algorithm comparisons and activity trends |
| CSV Export | Exports filtered audit records |

## Supported Algorithms

The built-in candidate-search engine supports:

- MD5
- Raw MD4
- NTLM
- SHA-1
- SHA-224, SHA-256, SHA-384, SHA-512
- SHA3-224, SHA3-256, SHA3-384, SHA3-512
- BLAKE2b and BLAKE2s

The identifier also recognizes additional formats, including bcrypt, Argon2, PBKDF2, Unix crypt formats, and selected MySQL formats.

**Important:** Identifying a format does not necessarily mean the built-in search engine supports searching it.

## Quick Start

### Requirements

- Python 3.9 or newer.
- Git.
- Flask 2.3 or newer (only for the optional web dashboard).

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
```

**Linux / Kali Linux**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

Install HashCrypt:

```bash
python -m pip install --upgrade pip
python -m pip install -e .
```

For the optional dashboard:

```bash
python -m pip install -e ".[web]"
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

View audit history and statistics:

```bash
hashcrypt history
hashcrypt stats
```

Launch the web dashboard:

```bash
hashcrypt web --host 127.0.0.1 --port 5000
```

Then open:

http://127.0.0.1:5000/

## Web Dashboard

The optional dashboard provides a visual workspace for running and monitoring auditing jobs.

It includes:

- Hash identification preview.
- Dictionary and brute-force configuration.
- Keyspace estimates before starting brute-force jobs.
- Live job progress and execution statistics.
- Job cancellation.
- Audit history with search and filters.
- CSV export.
- Per-algorithm comparisons.
- Daily activity reports for 7, 30, and 90 days.

The dashboard is restricted to local loopback access. It has no authentication layer and must not be exposed to public or untrusted networks.

## Audit & Reporting

HashCrypt uses SQLite to maintain local audit records.

The audit system supports:

- Successful and unsuccessful search-pass records.
- Attempt counts and execution duration.
- Algorithm-specific statistics.
- Partial hash searches.
- Algorithm and result filters.
- Inclusive UTC date-range filters.
- CSV export of matching records.
- Daily activity trends and aggregate reports.

Recovered plaintext is not stored in the audit database by default. Explicit opt-in is required.

## Documentation

Detailed guides will be added to this Wiki:

- [[Getting Started]]
- [[Installation & Setup]]
- [[CLI Reference]]
- [[Supported Algorithms]]
- [[Web Dashboard]]
- [[Audit History & Reports]]
- [[Security & Privacy]]
- [[Troubleshooting]]
- [[Changelog]]

## Security & Authorized Use

HashCrypt is intended strictly for:

- Educational coursework.
- Controlled laboratory environments.
- Authorized password-security assessments.
- Systems and data that you own or have explicit permission to test.

Never use this software to access accounts, systems, or data without authorization.

Always protect wordlists, audit databases, and any recovered credentials. Treat databases containing explicitly stored plaintext as sensitive information.

## Project Information

| Property | Details |
|---|---|
| Project | HashCrypt |
| Current Version | 2.2.0 |
| Status | Beta |
| Language | Python |
| Supported Python | 3.9 – 3.13 |
| Database | SQLite |
| Dashboard | Flask (Optional) |
| License | MIT |
| Maintainer | Abdelrhman Elmsawy |

**Repository:** https://github.com/abdelrhman-elmsawy/HashCrypt

**Issues & Bug Reports:** https://github.com/abdelrhman-elmsawy/HashCrypt/issues

**License:** MIT License

---

*HashCrypt — Built for learning, testing, and authorized security auditing.*