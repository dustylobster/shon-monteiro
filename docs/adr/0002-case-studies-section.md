# 0002. Case studies section ("How it's made")

- **Date:** 2026-12-01
- **Status:** accepted

## Context
Shon is applying for AI-video / creative-technologist roles. The site showed finished work but not how it is made,
and hiring managers for those roles want to see the process and the judgement in it (which take, why, what was checked).

## Decision
A "How it's made" section between Work and About, driven by `cases` in `site/content.js`. Each case = kicker, title,
summary, meta pairs, and numbered steps (text plus an optional code excerpt or media row). Video steps loop silently
while on screen and open the existing player with sound on click. Only `publish: true` cases render; with none, the
section and its nav link ("Process") are removed. Media for a case lives in `site/media/case-<id>/`.

## Consequences
- Client case studies can be written ahead as hidden drafts (`publish: false`), so nothing shows before the client OKs it.
  Drafts that wait on a client's OK are kept in the local, gitignored `docs/case-studies/` folder, not in `site/`,
  because the repo is public and anything in `site/content.js` can be read even when hidden.
- Every claim in a case must be checkable from Shon's own files (numbers measured, picks explained), because the page
  is meant to be read by people who know the tools.
- Adds ~2.6 MB of media for the first case.
