# Magic Table Finder

Goose drives this repo, running on Claude: planning, building, review and release (Craig, 2026-12-29). These rules hold for whatever model Goose is running. Older docs, specs and design packets that name Cursor, Grok, Codex, Fizz or Claude Code as owner, or that pin a model, are history, not instructions.

This file is the one rulebook. `CLAUDE.md` only points here. Product and ops detail is in `PRODUCT.md`.

## The product

Craig and Jessica get owner-scoped alerts on **new** matching Walt Disney World dining openings. It is not a dashboard of every open time. Live at magictablefinder.com.

## Protect the Disney session above everything else

The browser profile on the server is the only living Disney login. **Read `.claude/rules/disney-session-protection.md` before any work on the worker, the server or login.** Claude Code loads it on its own; anything else must open it.

## Non-negotiables

1. **Merging to `main` deploys the website** through Netlify. Do it only when Craig says merge or deploy.
2. **The server needs its own go-ahead.** A merge does not update the worker. Read-only health checks are fine. Restarting, reseeding, syncing code or changing `.env` needs Craig's word.
3. **Never clear** `open_slots.json` or `seen_slots.json`, or change Gist state, unless Craig asks for alert repair.
4. **Never change** `DISNEY_HEADLESS`, the recovery cooldown, navigate-per-restaurant or refresh-failure handling unless Craig asks.
5. **Never run `disney_bot.py`, `seed_disney_session.py` or `playwright install` on the Mac or in CI.** The worker lives on the server only.
6. **No real texts** from a test. Leave no fake watches behind.
7. **Never print or commit secrets,** phone numbers, tokens or `.env` contents.

Auth, Stripe, Twilio, Netlify settings and variables, the server, the Gist, the Disney session and destructive git always need Craig's explicit go-ahead first.

Public copy is locked in `CONSUMER-EPIC.md` (US-4.2) and checked by `tests/test_landing_contract.py`.

## How work ships

1. Branch from `origin/main` as `goose/<topic>`. Never commit to `main`, never force-push.
2. Build it, with tests for new behaviour. For consumer features, `CONSUMER-EPIC.md` sets the scope: one slice per pull request.
3. Run the checks below.
4. For anything beyond a typo or single-file fix, have a fresh reviewer that did not write the code try to refute it. Give it the diff and the claim, not your reasoning.
5. Open a pull request and stop. Craig merges or tells you to.
6. After a website merge, smoke-test the live site. For worker changes, follow "Deploy and verify" in `TROUBLESHOOTING.md`, every step.

## Checks

```bash
python3 -m unittest discover -s tests -p 'test_*.py'
for f in tests/test_*.js; do node "$f"; done
node --check netlify/functions/api.js
```

- For `public/index.html`, also extract the inline script and run `node --check` on it. CI does this too.
- After a deploy: `python3 scripts/smoke_test_api.py --user-id craig`. It uses a fake future watch on the live site and cleans it up.

## Where it runs

| Piece | Where |
|---|---|
| Website and API | Netlify, deployed from `main` |
| Watches, status and alert history | GitHub Gist |
| Worker | DigitalOcean server, systemd timer every 10 minutes, on a detached checkout of a `main` commit |
| Alerts | See `PRODUCT.md` and `notify.py` for the current channel |

## Skills

| Skill | Use when |
|---|---|
| `magic-table-reliability` | Polling, alerts, dedupe, server health |
| `magic-table-qa` | Testing the product end to end |
| `world-class-ux` | Improving the interface |

## Key docs

| What | Where |
|---|---|
| Product and ops brief | `PRODUCT.md` |
| Consumer epic and user stories | `CONSUMER-EPIC.md` |
| Server setup | `VPS_DEPLOYMENT.md` |
| Troubleshooting | `TROUBLESHOOTING.md` |
