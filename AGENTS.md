# AGENTS.md — AtlasMoney

**Read first.** The owner's rules for every project (mandatory checklists, synchronisation at the start and end of every session, standing rules) are in `AGENTS-master.md`, in the owner's private repository `agents-rules`, cloned at `~/agents-rules` on each of the owner's computers and loaded automatically by the global `~/.claude/CLAUDE.md`. Apply them before anything else. If they are not in your context, read `~/agents-rules/AGENTS-master.md` first; if you cannot, ask the owner before working. This file only holds what is specific to this project.

## This project

- **What it is**: Atlas Money, a mobile money web application (accounts, transfers, withdrawals, administration fees), first version. **Archived on 2026-12-01 (owner's decision): read-only on GitHub; the current version is `bank.atlas.bk`.** Its security fixes were made there only; this first version keeps its known flaws (SQL injection, plain-text passwords, hard-coded admin account) and must never be deployed.
- **Category**: Personnel; public repository: nothing private may be written in it (no secret, no private matter).
- **Stack**: PHP 8, MySQL, HTML/CSS/JS.
- **Install, run, test**:
  - Local PHP and MySQL (for example XAMPP); import `atlasmoney.sql`; set the database connection in `db_connect.php` on this computer only (never commit real credentials); open `index.php` through the local server.
- **Branches**: work and test on `stg`; `master` is production and only receives work the owner has validated, merged from `stg` on the owner's OK. A push to `master` deploys: nothing.
- **Security scan**: `.github/workflows/security.yml` calls the shared kit `ApollonASM8977/security-kit` (gitleaks on the whole history, OSV-Scanner, Semgrep; read-only, pinned by commit) on every push to `stg` and `master`, every pull request, by hand, and on Mondays once the file is on the default branch; it fails when a secret is found. `.github/dependabot.yml` opens monthly update pull requests to `stg` (active only from the default branch). Report: `docs/agent/SECURITY_REPORT.md`, regenerated with `python security_report.py --only AtlasMoney` from the security-kit folder.
- **Folder**: mini-PC `D:\My Project\Personnel\AtlasMoney`; on another computer, `~/agents-rules/sync-all.cmd` clones it in the same place under that computer's root.
- **Where we are**: `README.md`; create `docs/agent/HANDOFF.md` (and the other traces of the master file) as soon as real work starts here.
- **Rules learned on this project**: none yet.
- **Council** (master section 3D): default experts Sécurité Red Team, Sécurité Blue Team, Finance / business, Juridique / conformité (payments).
