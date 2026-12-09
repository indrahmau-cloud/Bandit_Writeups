
# OverTheWire: Bandit Writeups (Levels 0–33)

<div align="center">

# OverTheWire: Bandit Writeups (Levels 0–33)

<img src="https://img.shields.io/badge/Platform-OverTheWire-0d1117?style=for-the-badge&logo=linux&logoColor=00ff9c" alt="OverTheWire" />
<img src="https://img.shields.io/badge/Wargame-Bandit%200--33-161b22?style=for-the-badge&logo=gnubash&logoColor=58a6ff" alt="Bandit 0-33" />
<img src="https://img.shields.io/badge/Theme-Dark-090c10?style=for-the-badge&color=1f2428" alt="Dark Theme" />

<br />

`Step-by-step walkthroughs • Linux CLI • Networking & TLS • Cron & Setuid • Git Internals`

</div>

Step-by-step walkthroughs, commands, and troubleshooting notes for **OverTheWire Bandit Levels 0–33**, covering Linux CLI basics, permissions, networking, TLS, cron jobs, shell escapes, and Git internals.

👉 **[Read the Complete Writeups (`OTW_bandit.md`)](./OTW_bandit.md)**

> **Disclaimer:** Per OverTheWire guidelines, no live level passwords or private keys are included. These notes focus strictly on methodology and Linux security concepts.

---

## Sections in `OTW_bandit.md`

* **[Part 1: File Reading, Searching & Text Filtering (Levels 0–9)](./OTW_bandit.md#part-1-file-reading-searching--text-filtering-levels-09)** — `ls`, `cat`, `file`, `find`, `grep`, `sort | uniq`, and `strings`
* **[Part 2: Encoding, Ciphers & Nested Compression (Levels 10–12)](./OTW_bandit.md#part-2-encoding-ciphers--nested-compression-levels-1012)** — Base64, ROT13 (`tr`), hexdumps (`xxd`), and layered archives
* **[Part 3: SSH Keys, Raw Sockets, TLS & Port Scanning (Levels 13–17)](./OTW_bandit.md#part-3-ssh-keys-raw-sockets-tls--port-scanning-levels-1317)** — SSH keys, `nc`, `openssl s_client`, `nmap`, and `diff`
* **[Part 4: Shell Restrictions, Setuid Binaries & Cron Jobs (Levels 18–24)](./OTW_bandit.md#part-4-shell-restrictions-setuid-binaries--cron-jobs-levels-1824)** — Non-interactive SSH, setuid binaries, cron auditing/injection, and PIN brute-forcing
* **[Part 5: Pager Shell Escapes & Setuid Chaining (Levels 25–26)](./OTW_bandit.md#part-5-pager-shell-escapes--setuid-chaining-levels-2526)** — Escaping `more` via `vim` and chaining setuid escalation
* **[Part 6: Git Forensics, Branches, Tags & Hooks (Levels 27–31)](./OTW_bandit.md#part-6-git-forensics-branches-tags--hooks-levels-2731)** — Commit history, hidden branches, tags, `.gitignore` bypasses, and server hooks
* **[Part 7: Restricted Uppercase Shell Escape (Levels 32–33)](./OTW_bandit.md#part-7-restricted-uppercase-shell-escape-levels-3233)** — Positional parameter expansion (`$0`) bypass
* **[Quick Command Cheat Sheet](./OTW_bandit.md#quick-command-cheat-sheet)** — Consolidated Linux & Git command reference

---

## Quick Connection Reference

```bash
ssh bandit<LEVEL>@bandit.labs.overthewire.org -p 2220
```
## Screenshots

### Terminal & Proof-of-Completion Captures

![Screenshot 40](Screenshot%20(40).png)

![Screenshot 2026-12-09 193513](Screenshot%202026-12-09%20193513.png)
