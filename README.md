# 🚧 bb-discovery — Coming Soon

> **Self-hosted bug bounty program discovery pipeline**
> A local-first, SQLite-backed tool that discovers, verifies, and scores
> self-hosted bug bounty and vulnerability disclosure programs across the web.

**Status:** 🔨 In active development — **v5 in private beta**

---

## What is this?

Most bug bounty discovery is trapped behind platforms like HackerOne,
Bugcrowd, Intigriti, and YesWeHack. But thousands of companies run
**self-hosted** programs — published only via `security.txt`, a
`/security-policy` page, or a `responsible-disclosure` document.

`bb-discovery` is a single Python script that:

- **Ingests** public datasets (`disclose/diodb`, self-hosted lists, VDP Atlas)
- **Discovers** new programs via `security.txt` probing, Certificate
  Transparency (crt.sh + live CertStream), Google dorks, urlscan.io, and
  CZDS zone files
- **Verifies** each program by fetching its policy URL (with SSRF guards
  and 429/503 backoff)
- **Scores** programs on monetization, safe harbor language, reachability,
  NDA presence, and more
- **Exports** ranked results to JSON, CSV, or Google Sheets

Everything is stored in a single SQLite file you own. No SaaS, no telemetry,
no account required.

---

## Feature Highlights (v5)

| Capability | Detail |
|---|---|
| 🗄️ **Stateful** | SQLite with full change history (`program_history`) |
| 🔑 **Live status** | Press **Enter** or **Space** during any run for an nmap-style progress snapshot (stage, rate, ETA, current domain) |
| 🛑 **Ctrl+C safe** | Incremental upserts — losing at most ~49 rows, never a whole batch |
| 🛡️ **SSRF-aware** | Policy URLs and probe hosts are validated before any request |
| ⏪ **Resumable** | `probed_domains` table tracks recency so re-runs skip recent work |
| 📊 **Scored** | Transparent, weighted scoring — see `SCORE_*` constants |
| 🔌 **Extensible** | Sources are pluggable functions; add your own in ~20 lines |
| 🖥️ **Cross-platform** | Unix cbreak + Windows `msvcrt` keypress handling |

---

## Planned Roadmap

- [ ] **v5.1** — Configurable scoring weights (CLI + YAML)
- [ ] **v5.2** — Async HTTP rewrite (aiohttp) for 5–10× faster sweeps
- [ ] **v5.3** — Diff mode: report only *new* programs since last run
- [ ] **v5.4** — Pluggable notifiers (Slack, Discord, email digests)
- [ ] **v6.0** — Optional web dashboard (read-only SQLite viewer)
- [ ] **v6.x** — Docker image + scheduled GitHub Actions sweep

---

## Example Output

```json
{
  "domain": "example.com",
  "policy_url": "https://example.com/.well-known/security.txt",
  "contact": "mailto:security@example.com",
  "source": "security_txt",
  "program_type": "BBP",
  "reward": "monetary",
  "safe_harbor": "full",
  "status": "active",
  "score": 14,
  "last_verified": "2026-12-27T10:00:00+00:00"
}
```

---

## Usage Preview

```bash
# Quick sweep against public datasets + security.txt discovery
python bb-discovery.py \
  --sources diodb,selfhosted,security_txt \
  --domains my-domains.txt \
  --limit 5000

# Full "deepest" mode (all sources, high concurrency, recheck everything)
python bb-discovery.py --deepest \
  --czds-user "$CZDS_USER" --czds-pass "$CZDS_PASS" \
  --google-api-key "$GOOGLE_API_KEY" --google-cse-id "$GOOGLE_CSE_ID" \
  --urlscan-api-key "$URLSCAN_API_KEY"
```

Press **Enter** at any time during a run for live status. Press **Ctrl+C**
to stop cleanly — partial progress is committed automatically.

---

## Why self-hosted?

- **You own the data.** The SQLite database is portable and auditable.
- **No rate-limit politics.** You decide concurrency and cadence.
- **Reproducible.** Deterministic scoring; every field change is logged
  in `program_history`.
- **Extensible.** Add a new source by writing a `discover_*` function.

---

## Requirements (v5, when released)

```text
python >= 3.10
requests
certstream      # optional: live CT stream
czds-api        # optional: CZDS zone file access
gspread         # optional: Google Sheets export
google-auth     # optional: Google Sheets export
```

Core pipeline runs with **only `requests`** — the rest are optional
per-source extras.

---

## Stay Tuned

⭐ **Star this repo** to get notified when v5 goes public.

- **Target release:** Q1 2027
- **License:** TBD (likely MIT or Apache-2.0)
- **Contributions:** Not yet open — announcements will be posted here

---

## Responsible Use

This tool is intended for **security researchers and program operators**
discovering publicly published disclosure policies. It respects
`robots.txt`-adjacent norms via conservative concurrency defaults,
implements backoff on 429/503, and never submits findings. Users are
responsible for complying with applicable laws and the terms of any
program they engage with.

---

*Built for the researchers who read the fine print.*
