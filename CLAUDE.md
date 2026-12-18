# CLAUDE.md

Columbus, OH event calendar for a household (Ian, Emily, kids). Static site on GitHub Pages
(`iw978599/Columbus-Event-Calendar`); the local folder is still named Event-Calendar-Starter.
Two Claude cloud routines research events and commit to `main`: a Thursday full run (with digest
email) and a Monday mid-week refresh. **`AGENT.md` is their runbook** — read it before touching data.

## Before doing anything
- `git pull --rebase origin main` first. The routines push several times a week, so a local
  checkout is often days behind and its `data/events.json` will look stale or empty.
- The repo is **public**. Never write email addresses, tokens or other private details into any file.

## Layout
- `index.html` — the entire site (no build step). Filters: area, category chips, venue, free-only,
  Kids & adult / Kids only / Adults only (keys off the `family`/`kids` tags), per-person flag modes.
  Area, audience and category choices persist in the viewer's localStorage.
- `data/events.json` — the events (schema in `AGENT.md` §3). Other `data/*.json` are config, people,
  taste profile, flags, venues, sources, areas.
- `scripts/calendar_tool.py` — `validate`, `learn`, `prune`, `ics`, `weekly`, `digest`.

## Running locally (Ian's Windows PC)
- Python is not on PATH: `/c/Users/iw978/AppData/Local/Programs/Python/Python314/python.exe`.
- Set `PYTHONUTF8=1` (cp1252 otherwise crashes on characters like "→").
- After editing events: `python scripts/calendar_tool.py weekly` (validates, prunes, rebuilds `.ics`).
- Preview the site: `python -m http.server` in the repo root, then open http://localhost:8000.

## Rules that are easy to forget
- Never invent dates, times or prices; unknown cost → `"See site"`, `free: null`.
- Every kid-oriented event is tagged `family`; no adult-only event is.
- Sports events set `team` (keys in `TEAMS` in `index.html`).
- **Keep coverage balanced.** Adult categories (music, film, theater, comedy, talks, museum, food,
  nightlife) need as much research as kids events — aim for at least ~5 adult and ~3 kids events per
  day over the next two weeks, and no day in the next six weeks under 3 adult / 1 kids. Check
  density before finishing (see snippet below).
- Routines must open every source in `data/sources.json` each run and list each as used / nothing
  new / refused in their summary; they run on Opus because Sonnet kept stopping after ~2 minutes.
- **Any change to rules, sources, tastes or fields the UI depends on must also go into both
  scheduled routine prompts** (Thursday full run and Monday refresh), or the routines drift.

## Density check
```sh
PYTHONUTF8=1 python -c "
import json,collections
ev=json.load(open('data/events.json',encoding='utf-8'))['events']
k=lambda x:bool(set(x.get('tags',[]))&{'family','kids'})
c=collections.Counter((x['start'][:10],k(x)) for x in ev)
for d in sorted({d for d,_ in c}): print(d,'adult',c[(d,False)],'kids',c[(d,True)])"
```

## Commits
Commit or push only when asked. Routine commits are titled `Scheduled update <date>` /
`Mid-week refresh <date>`.
