# AGENTS.md — PLM Lite

**Read this before writing any code.** One source of truth for every AI tool and human;
`CLAUDE.md` and `GEMINI.md` just load this file.

## About this project
- PLM Lite: NX/CAD vault and check-in/check-out app (FastAPI web server + desktop GUI +
  local workstation agent). **A separate product from HYPERPLM — never conflate them.**
- **Current version: `02.002.002`** (see `VERSION`). The app header shows it as v2.2.
  Older commits, the `feature/v3.0` branch and old package metadata said "3.0.0" — that number
  was a mistake. Never quote it and never "bump" towards it.
- Branches: `main` = current line (runs at atlas.plm). `master` = the older v1.0 web line
  (runs on VPS 1). The two have separate histories — never merge one into the other unasked.

## Owner rules (same in every kkers42 repo)

These rules apply to every AI session (Claude, Codex, Gemini, Hermes, Ollama-based or any
other local agent) and every human contributor. Follow them exactly.

### 0. Secrets — absolute rule
- Nothing sensitive goes in any commit, file, issue, PR, comment or commit message: no tokens,
  PATs, API keys, passwords, private keys, `.env` contents, database credentials, session
  secrets, or server IPs/SSH details.
- Review the diff for secrets before EVERY commit. Scan external code/config for embedded
  secrets before importing it.
- Secrets live only in git-ignored local files, server-side env/config outside the repo, or
  Docker secrets.
- If a secret lands in a commit (even unpushed): stop, tell the owner, rotate it, and purge it
  from history before anything else.

### 1. Versioning — `MM.mmm.ppp` (major . version . patch)
- Examples: `00.001.000`, `00.001.001`, `02.002.002`.
- The `VERSION` file holds the current version. **Read it — never infer the version from
  commit messages, branch names, package metadata or memory.** If they disagree, `VERSION` wins.
- **Never bump the version on your own.** Stay on the in-progress version across all edits and
  commits until the owner releases it. Do not bump per edit, per commit or per work-step.
- The first working release is `00.001.000`; work before it ships as `00.001.000`
  (bootstrap before any working code is `00.000.xxx`).
- After a release, fixes increment the **last** group (`00.001.001`, …). The next feature
  release increments the **middle** group and resets patch (`00.002.000`). The **major**
  group changes only for a breaking change or major milestone — and only when the owner says so.
- Each version gets one `CHANGELOG.md` entry, extended as work accumulates before release.
- No `VERSION` file? Ask the owner for the current version. Never guess one.

### 2. GitHub — every change is documented
- Every change is committed and pushed to GitHub, from every machine, at the end of every
  session. Never leave work uncommitted on a local machine.
- Work on a branch and open a pull request — never push directly to the default branch.
- Commit messages say what changed and why, and reference the in-progress version.
- Update `CHANGELOG.md` in the same commit as the change it describes.

### 3. Modify, don't rewrite
- Never rewrite the codebase. Find the existing code that already does something similar and
  change that. Preserve working code; refactor incrementally in reviewable steps.
- If a rewrite of any component seems necessary, stop and get explicit approval first.

### 4. Audits and code checks
- Non-trivial changes get a code check before they count as done — by a separate AI session,
  a different AI (e.g. Codex reviewing Claude's work, or vice versa), or the owner.
- The author session does not approve its own work. Record who reviewed in the changelog
  entry or commit message.

### 5. Infrastructure reference
- Hosts, ports, domains and deploy paths are in the owner's infrastructure document
  (`/opt/mcp/infra/port_mapping.txt` on Atlas, served by the `infra` MCP; mirror
  `R:\port_mapping.txt`). Look things up there instead of guessing.
- **Never copy credentials, keys, passwords or IPs from it into this repository.**

### 6. Session checklist
Before ending any working session:
1. Code checked/audited (rule 4)
2. `CHANGELOG.md` updated; `VERSION` changed only if the owner released a version (rule 1)
3. Everything committed and pushed on a branch with a PR (rule 2)
