# Decisions

Newest entry last. One entry per decision. Status is open, settled or
superseded.

## 2026-12-14 — Keep session state in five Markdown files

**Decision:** Every session keeps its state in `AGENTS.md` plus the four files
under `state/`.

**Why:** A session must not depend on chat history. The rules, the current step,
the log and the stable facts need one home that git tracks.

**Rejected:** Relying on `README.md` and chat history alone (it loses the current
step and the failed attempts). One long notes file (it mixes rules, log and
facts, so readers cannot tell what is current).

**Status:** settled
