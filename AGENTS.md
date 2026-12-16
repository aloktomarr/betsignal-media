# AGENTS.md

Shared rules for any agent (Claude Code, Codex) working in this repo.

## What this repo is
Public hosting for finished BetSignal (betsignal.com) social media, so posts can attach the files. It is a media store, not a code project.

## This repo is PUBLIC
Never commit anything client-private: client names or contact details, emails, pricing, contracts, internal feedback, analytics, credentials, tokens, or raw source data that is not meant for publication. Keep private notes outside this repo.

## Start of work
1. Read this file, then `docs/agent-context/STATE.md`, then the top ~5 entries of `docs/agent-context/HANDOFF_LOG.md`.
2. Check `git log -5` and open PRs.

## Before you stop
1. Update `STATE.md` (replace stale lines; no history there).
2. Add one entry to the top of `HANDOFF_LOG.md`: `## YYYY-MM-DD HH:MM IST · Claude|Codex · branch`, then what changed, what is verified, what is NOT verified, next step, open questions.
3. Commit and push. Never leave work unpushed.

## File conventions
- `videos/YYYY-MM-DD_<slug>[_<variant>].mp4`. Explainers are `_9x16`; game sims use `_sim_full`, `_sim_cut80`, `_clip60`, or `_16x9`. Re-edits add `_v2`, `_v5`, etc.
- `images/YYYY-MM-DD_<card-type>_<n>.png`. Card types so far: nugget, swing, trends, soclose, meme, weird, list, moves, product-reel slides.
- `demo/YYYY-MM-DD/` holds product walkthroughs and screenshots.
- Date = the content/game date, not the commit date.
- Commit messages are short and plain, e.g. "Dec 14 soclose + swing cards".

## Size limit
GitHub rejects any single file over 100 MiB (104,857,600 bytes). Several full sims are already 96-102 MB. Check size before committing and re-encode if it is close.

## Compliance
Every published video and image keeps the responsible gambling line: 21+ only. Gambling problem? Call 1-800-GAMBLER. X post text is exempt from Dec 16 (Alok): the X bio carries it. No guaranteed-win claims.

## Approvals
Posting, scheduling, or messaging the client needs Alok's go-ahead unless a task says otherwise.
