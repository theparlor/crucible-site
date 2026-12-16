---
title: crucible-site, context
type: index
maturity: draft
created: 2026-12-16
purpose: One line per file and folder of the crucible-site repo, and the declaration of what kind of repo it is
product: crucible
exposure: E1
loss: L3
label: public
product_class: document-shaped
baseline_compliance:
  tdd: partial
  observability: waivered
  distributed_tracing: waivered
  operational_dashboards: waivered
  rationale: This repo holds one static HTML page with no script, job, hook or model call, so the only checks that fit are the lint and leak checks run on the documents at commit and push, and there is no running process to report, trace or chart.
---
# crucible-site, context

This repo is the rendered page for the product Crucible, and nothing else. The product itself (its
definition, its engine and its tests) lives in the private product repo, `Core/products/crucible/`.
A change to what Crucible is or claims is made there first; this repo only shows it.

The page is served by GitHub Pages from the root of `main`. It is a v0 for pressure-testing: the page
carries `noindex, nofollow` and `robots.txt` turns every crawler away. Everything committed here is
public, so nothing internal, personal or client-related belongs in this repo.

| Path | What it holds |
|---|---|
| `index.html` | The page: one HTML file with inline styles and no script; its two typefaces load from Google Fonts. The only thing a visitor sees |
| `robots.txt` | Tells every crawler to stay out |
| `.nojekyll` | Empty file that makes GitHub Pages serve the files as they are |
| `README.md` | Two lines on what the repo is and where its source lives |
| `CONTEXT.md` | This index, and the declaration of the repo's class in the frontmatter above |
| `AGENTS.md` | Instructions for coding agents: one worktree per session, never edit the primary checkout |
| `.gitignore` | Session worktrees and per-machine session logs, which are never repo content |
| `.agents/` | The session kit that the rule in `AGENTS.md` runs on: its scripts, git hooks, task records and handoffs. Installed and updated by the kit's installer, never edited by hand |
| `.intent/retirements/` | The retirement ledger: every branch or worktree deliberately discarded from this repo, with the tag that still holds it |

## What the class declaration means

`document-shaped` says this repo ships documents, not running code. A test suite, event reporting and
dashboards are therefore not missing here; they do not apply. If a script, a build step or a scheduled
job is ever added, change `product_class` and the `baseline_compliance` block in the same commit, and
add the tests and the reporting that the new class calls for.
