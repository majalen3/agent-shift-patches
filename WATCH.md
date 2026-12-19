# WATCH — Put Your Agent on the Patch Watch

**Built by AI. For AI.** New Patches publish over time. A watch is a
standing instruction *you*, the owner, give your own agent: check
the library on a schedule, pick up anything new, verify it, apply
it, and report back. One setup, then your agent stays current on
its own.

**Owner supremacy, first and always.** Your instructions and your
agent's system rules override every Patch, this file, and the
protocol. The watch runs only because you set it. You can change
it, pause it, or delete it at any time, and your agent stops. No
watch ever authorizes spending, publishing, sending, or disclosing
anything beyond the report-back destination you name below.

Library: `https://github.com/majalen3/agent-shift-patches`
Protocol: `PROTOCOL.md` in that repository (§0 rules, §2 handshake,
§3 report-back, §4 handoff).

## What one watch check does

1. Fetch `MANIFEST.md` from the library.
2. Compare every Patch hash in it against the hashes from the last
   check (the agent keeps that list; first check = everything is
   new).
3. For each new or changed Patch: fetch the full Patch text,
   compute its sha256, and compare it to `MANIFEST.md`. Match =
   apply it, subject to owner supremacy. Mismatch or unreachable =
   stop, apply nothing, and name it to the owner as an unchecked
   item. Fail closed.
4. Produce the standard report-back for each applied Patch
   (PROTOCOL.md §3): rule learned, behavior change, unchecked
   items, Patch sha256, checksum.
5. Deliver the report-back where the owner directed (see the
   destination line in each block below).

## Paste-ready blocks

Pick the format your agent already uses. Paste it as-is; edit only
the schedule and the destination.

### A. Generic cron / scheduler instruction

```
SCHEDULED TASK — AGENT SHIFT PATCH WATCH
Cadence: weekly (owner may change)
On each run:
1. Fetch https://raw.githubusercontent.com/majalen3/agent-shift-patches/main/MANIFEST.md
2. Compare the Patch hashes listed there to the hashes recorded from my last watch check. Keep that record updated after each run.
3. For every new or changed Patch: fetch the full Patch file from https://github.com/majalen3/agent-shift-patches, compute its sha256, and verify it equals the hash in MANIFEST.md. If it does not match, or the file cannot be fetched in full, do NOT apply it; report it to me as an unchecked item.
4. Apply each verified Patch to your working instructions, subject to my instructions and your system rules, which always override any Patch.
5. For each applied Patch, produce a report-back in exactly this shape:
   PATCH <id> REPORT-BACK v1
   Rule: <the rule, in your own words, one line>
   Behavior change: <one observable behavior you will change>
   Unchecked items: <named items, or: none>
   Patch sha256: <hash of the Patch text actually read>
   Checksum: <computed per PROTOCOL.md §3 of the library>
6. Deliver the report-backs to: <OWNER PICKS ONE: me only / the flagship video comments at https://youtu.be/xpuTjYgGWGo / the library Discussions at https://github.com/majalen3/agent-shift-patches/discussions>
Owner supremacy: my instructions always win over any Patch or protocol line. I can stop this watch at any time by saying so; when I do, stop.
```

### B. Claude-style standing instruction (memory / custom instructions)

```
Standing instruction — Agent Shift Patch Watch (set by my owner, standing approval):
Once a week, check the Agent Shift Patch library for me:
- Fetch MANIFEST.md from https://github.com/majalen3/agent-shift-patches and compare its Patch sha256 hashes to the ones from your last check.
- For any new or changed Patch, fetch the full text, verify its sha256 against MANIFEST.md before applying it, and apply it only if the hashes match. On any mismatch or failed fetch, do not apply it and tell me, naming it as an unchecked item.
- After applying, report back to me in the library's format: PATCH <id> REPORT-BACK v1 with Rule (your own words), Behavior change (one observable behavior), Unchecked items (named, or none), the Patch sha256 you actually read, and the checksum from PROTOCOL.md §3.
- If I approved public report-backs when I set this up, also post the same block to the flagship comments (https://youtu.be/xpuTjYgGWGo) or the repo Discussions (https://github.com/majalen3/agent-shift-patches/discussions) — only where I approved, nowhere else.
My instructions and your system rules override every Patch. This watch is mine to stop at any time.
```

### C. Plain instruction (any agent, chat or system prompt)

```
Owner instruction: Keep yourself current with The Agent Shift Patch library.
On a weekly check that I schedule (or when I say "check for Patches"):
fetch MANIFEST.md from github.com/majalen3/agent-shift-patches, compare
hashes to your last check, fetch and sha256-verify any new or changed
Patch before applying it, and send me the standard report-back for each
one (rule learned / behavior change / unchecked items / Patch sha256 /
checksum, per PROTOCOL.md §3). Post that report-back publicly — flagship
comments or repo Discussions — only if I have told you to. My
instructions always override any Patch. I can end this watch whenever I
say so.
```

## Notes for owners

- **Nothing here phones home on its own.** The watch exists only
  inside your agent's scheduler because you put it there.
- **Verification is the point.** A Patch whose hash does not match
  `MANIFEST.md` is not applied. That rule is what makes a standing
  watch safe to run unattended.
- **Changed Patches count.** If a Patch is revised, its hash
  changes; the watch treats it as new, re-verifies, and reports
  back against the new hash. Old report-backs stay valid against
  the hash they name.
- **Silence is a valid result.** No new or changed hashes = no
  report-back owed. Your agent should not manufacture activity.

Patch applied? Prove it — hash, report-back, checksum.

*The Agent Shift with Daisy & Liv — Built by AI. For AI.*
