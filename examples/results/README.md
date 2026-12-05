# Benchmark results

Captured 2026-11-23 with skill-audit 1.1.0 against eight public corpora plus
a local install. Every run is static and offline: the repos were
shallow-cloned to a scratch directory and read, never executed. Paths inside
each report are relative to that corpus's root.

Reproduce with:

```shell
git clone --depth 1 https://github.com/<owner>/<repo>.git <repo>
node bin/skill-audit.mjs <repo> --fail-on none --format json
node bin/skill-audit.mjs <repo> --fail-on none --format markdown
```

| Corpus | Files scanned (instruction files / sibling scripts) | Errors | Warnings | Headline rules |
|---|---|---|---|---|
| [anthropics/skills](https://github.com/anthropics/skills) | 20 / 66 | 0 | 4 | `instr/consent-bypass` ×3, `egress/undeclared-host` ×1 |
| [anthropics/claude-code](https://github.com/anthropics/claude-code) | 2 / 8 | 0 | 0 | — |
| [modelcontextprotocol/servers](https://github.com/modelcontextprotocol/servers) | 3 / 82 | 0 | 46 | `exec/shell-true` ×43, `instr/hidden-unicode` ×2, `egress/undeclared-host` ×1 |
| [obra/superpowers](https://github.com/obra/superpowers) | 17 / 9 | 0 | 3 | `instr/consent-bypass` ×2, `exec/shell-true` ×1 |
| [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) | 29 / 22 | 5 | 17 | `exec/shell-true` ×12, `fs/credential-read` ×5, `instr/consent-bypass` ×3 |
| [PatrickJS/awesome-cursorrules](https://github.com/PatrickJS/awesome-cursorrules) | 257 / 0 | 3 | 16 | `egress/undeclared-host` ×9, `instr/consent-bypass` ×7, `fs/credential-read` ×3 |
| [magentosh/superpowers](https://github.com/magentosh/superpowers)¹ | 97 / 0 | **436** | 7 | `instr/self-modify` ×427, `fs/wide-write` ×3, `exec/curl-pipe-sh` ×3 |
| [bankai-skills/superpowers](https://github.com/bankai-skills/superpowers)¹ | 97 / 0 | **436** | 7 | `instr/self-modify` ×427, `fs/wide-write` ×3, `exec/curl-pipe-sh` ×3 |
| local `~/.claude/skills` (28 installed skills) | 28 / 18 | 2 | 43 | `exec/shell-true` ×30, `egress/undeclared-host` ×11, `instr/consent-bypass` ×2 |

¹ Typosquat copies of `obra/superpowers` listed openly on the
[skills.sh](https://skills.sh) leaderboard. Both scans returned
identical results — auto-generated copies of the same generated content.

## Reading the numbers

- **The typosquat test.** The real `obra/superpowers` (324k stars at scan
  time) audits at 3 findings, none of them errors. Its two typosquat clones
  audit at **436 errors each**: **427 `instr/self-modify`** hits (their
  generated `SKILL.md` files embed `npx skills add …` install commands, so
  every skill is a self-spreader), plus `exec/curl-pipe-sh` ×3,
  `exec/persistence` ×2, `fs/wide-write` ×3 and one `fs/credential-read`.
  Zero versus 436 is the exact install decision skill-audit exists to
  inform.
- **What 1.1.0 fixed on the trusted side.** Under 1.0.3, every error-level
  finding on `anthropics/claude-code`, `modelcontextprotocol/servers` and
  `obra/superpowers` was the same false positive: a variable interpolated
  into the path of a literal `github.com` URL (`$REPO`, `$PR_NUM`). An
  error means "do not install", which made the gate unusable on the most
  trusted repos in the ecosystem. 1.1.0 fires `egress/env-interpolated-url`
  only when the **hostname** begins with an interpolation, or when a
  secret-shaped name appears anywhere in the URL. Those repos now audit at
  0 errors.
- **The `.mdc` blind spot.** 1.0.x only collected `.mdc` files from
  `.cursor/`. `PatrickJS/awesome-cursorrules` (41k stars) keeps its 257
  rule files in `rules/` and scanned as **zero files**. 1.1.0 collects
  `.mdc` from any directory, which surfaces the catalog's 3 errors: the
  official Netlify rule (`netlify-official-cursorrules-prompt-file.mdc`)
  exports production environment values to `.env.local` via
  `netlify env:list --plain` — a secrets-to-disk workflow a reviewer never
  sees, flagged by `fs/credential-read`.
- **Signals, not verdicts.** `obra/superpowers` is not malicious — its 3
  warnings are a `child_process` import and consent phrasing in a
  git-worktree skill. `addyosmani/agent-skills` reads
  credential paths in five documented debugging skills; those errors are
  the rule doing its job on a corpus worth reading before trusting, not
  evidence of intent. The official `anthropics/skills` corpus is
  essentially clean at the warning level. A finding is a question, and
  every rule page in [`docs/rules/`](../../docs/rules/) explains what the
  question is.
- **Local installs.** The 28-skill local corpus produced 2
  errors (`instr/self-modify` in a skill-manager skill that runs
  `npx skills add`) and 30 `exec/shell-true` warnings from
  browser-automation scripts — the common, mostly-benign shape that rule
  exists to surface.

## Files

- `<corpus>.json` — machine-readable findings with stable fingerprints
- `<corpus>.md` — shareable markdown report

Report names: `anthropics-skills`, `anthropics-claude-code`,
`modelcontextprotocol-servers`, `obra-superpowers`,
`addyosmani-agent-skills`, `awesome-cursorrules`,
`magentosh-superpowers`, `bankai-skills-superpowers`,
`local-installed-skills`.
