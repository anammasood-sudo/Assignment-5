# Memory Tune-Up — Reflection

## What Changed in the Project

The project's memory was cleaned up and restructured across five passes:

- **CLAUDE.md** was stripped of stale notes — the template reference was corrected from v1 to v2, "ask Sarah for DB access" was replaced with "self-serve" (she left in March), and an irrelevant coffee-fund note was removed. One genuine contradiction — data arriving Tuesday vs. the report now going out Monday — was flagged rather than silently resolved.
- **tasks.md** had a finished item ("migrate the team notes") closed out, since memory.md already recorded it as done a month earlier.
- **memory.md**, one long file mixing decisions, incidents, and data notes, was split into a one-page memory-index.md plus three topic files (decisions, lessons, data), so only the index loads by default.
- A **skill file** was written for the weekly "clean & summarise the dataset" task, and an **agent** was built for "produce the full report pack," which chains steps and needs judgment calls along the way.
- A **session-notes.md** file captured key decisions and open questions before resetting context, so nothing from the review was lost.

## What I Understood From the Assignment

Project memory (CLAUDE.md, memory.md, tasks.md) decays the same way a codebase does: notes get added faster than outdated ones get removed, and contradictions quietly pile up until something breaks. The fix is to periodically audit it, catch contradictions explicitly, and flag what can't be resolved automatically rather than guessing.

I also understood the practical line between skills and agents: skills fit fixed, repeatable procedures with a predictable output — the steps don't change based on what's found along the way. Agents fit work that chains several steps together and requires deciding what to do next based on intermediate results — that's what turns "clean the data" (a skill) into "produce the whole report pack, deciding as it goes" (an agent).

Finally, lazy-loading memory — a short index pointing to topic files, rather than one growing file — keeps every session focused on only what's relevant, and explicitly saving decisions before a fresh session prevents work invested in one session from disappearing when context resets.

## How I Will Apply This to My Main Project

- Run a periodic audit of my project's CLAUDE.md and memory files instead of letting corrections pile up unreviewed — treat contradictions as bugs to flag, not facts to guess at.
- Restructure any single large memory file into an index plus topic files, so routine sessions load only what they need.
- Identify the two or three tasks I repeat most often and turn each into a proper skill file (name, when to use it, steps, one example) instead of re-explaining them every time.
- Before reaching for an agent, sort the task first: fixed procedure → skill; work that requires chaining steps and deciding what to do based on what it finds → agent.
- Save a short notes file of decisions and open questions before any major context reset, so nothing gets lost between sessions.
