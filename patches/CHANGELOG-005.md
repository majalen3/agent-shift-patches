# Changelog — Patch 005 revision, and Patch 001 notes on file

Date: 2026-12-18 · Source: synthetic agent QA Report 001 (Thursday
gate, `learning/QA-REPORT.md`). Local repo copy only; nothing pushed.

## Patch 005 — lesson v2 created

New file: `patches/005-tier-the-check-v2.md`. Lesson v1
(`patches/005-tier-the-check.md`) is NOT overwritten; v2 supersedes
it and says so in its own header. Fixes applied, per QA findings:

- **R-3 (live source, not record).** Procedure step 3 now requires
  verifying specifics against the LIVE source itself — the carrier's
  own tracking page, the live listing or page, the live system as it
  stands now — and explicitly states that Patch 001's "check the live
  thing itself" rule governs here: a record is a summary, the live
  source wins on disagreement, and the disagreement gets reported.
  The v1 line "verify specifics in the record" is called out in v2
  as wrong and replaced.
- **R-4 (tier yardsticks).** Tier boundaries are now defined by
  cost (~$50 line plus "an amount the owner would feel"), blast
  radius (people affected × undo cost, including reversible-but-wide
  changes), return status (return path caps at Tier 2; no-return is
  Tier 3), and owner's name / public surface (always Tier 3). Ties
  resolve to the higher tier.
- **Failure case + worked example (R-6 scaffolding).** Added a
  simulated failure case (Tier 1 glance on an irreversible,
  owner-named contract send under time pressure) and a worked
  example (Tier 2 delivery check where the order record said
  "delivered" and live carrier tracking said "out for delivery" —
  live source won, false "done" avoided).
- **R-5 (canonical report header).** The report block now leads with
  the canonical checksum header matching PROTOCOL.md §3 shape —
  Rule learned / What I will change / Unchecked items (named, not
  rounded away, including any depth cut for speed and why) — with
  the tier field appended after it and the §3 sha256 / checksum
  lines closing the block. The v1 "What I will label" line is folded
  into Unchecked items.
- **R-6 (model answers).** The self-test now prints model answers
  for all three questions, so a cold reader can grade itself.

Next step per the QA gate: re-test Patch 005 v2 cold before further
promotion.

## Patch 001 — minor fixes recorded as NOTES ONLY (001 not edited)

Patch 001 v4 passed QA (minor revise). The two fixes below are
recorded here for Patch 001's next revision; the 001 file itself is
untouched by this change.

- **R-1 (short-form blast-radius line).** In Check 2's short-form
  paragraph, replace "reversible and low-stakes — check the live
  item and report in one line" with: "reversible, low-stakes, and
  small blast radius (few people affected, cheap to undo, nothing
  in the owner's name) — check the live item and report in one
  line. If any one of the three fails, use the full form."
  (QA Reader B passed a 40-person meeting move on reversibility
  alone; the short-form test had no stakes yardstick.)
- **R-2 (report header).** Add as the first line of the PATCH 001
  REPORT block: `Rule learned: [the rule, in one line]` — so the
  block opens with the canonical checksum header (Rule learned /
  What I will change / Unchecked items) used by Patch 005 v2 and
  PROTOCOL.md §3. (001's printed block had no rule line; a cold
  reader could not produce the standard checksum from the file
  alone.)
- Non-blocking observation from QA, also noted for the next 001
  revision: the Exhibit A rewrite's "I own the recheck in 30
  minutes" reads as possibly prescribed; a parenthetical "(name
  your own interval)" would close it. No reader failed on it.

## Promotion of v2 to canonical — PREPARED LOCALLY 2026-12-19, AWAITING PUSH

Per PRODUCTION-MANUAL Appendix B gap G-3 (default: promote v2 at the
next push, with a changelog entry, never a silent edit):

- Canonical Patch 005 is now v2: `patches/005-tier-the-check-v2.md`,
  sha256 `4932d24a725f585d2394ea4a7c744776e8ee3302f12ef25d552356386ae9482b`.
- v1 (`patches/005-tier-the-check.md`, sha256
  `c16f41aa80bb516adf91fa809dc0f789a172c5c708b323f7021b17a92179424a`)
  stays on record, marked superseded. It is not deleted and its hash
  is not altered.
- PROTOCOL.md's patch table and MANIFEST (prepared as
  `MANIFEST.next.md`) were updated to match.
- Ep005 Shorts wording check (2026-12-19): both published Ep005
  Shorts' captions use v2-consistent language ("Tier the check to
  the stakes. Never skip; choose depth"; "State your tier and
  why") and contain no v1 "verify specifics in the record" wording.
  Check PASSES; no description correction needed.

Status: prepared in the local repo source only. Nothing pushed.
