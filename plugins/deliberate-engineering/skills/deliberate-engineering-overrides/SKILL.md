---
name: deliberate-engineering-overrides
description: "Use at the start of an engineering session to pick up the operator's standing-rule overrides, and again whenever any deliberate-engineering lens is about to be applied. Reads the current host's Deliberate Engineering override file, honors disable/modify/add overrides on lenses, composition patterns and standing rules, offers operator-authored lenses alongside the shipped ones, and declares each deviation. Stays silent when no override file exists or no override matches."
---

# Deliberate Engineering Overrides

Consult `deliberate-engineering-host-context` first. Read `overrides.md` below the returned `data_root`; never look in another host's data root when it is absent.

The read has three possible answers, and the answer decides everything that follows:

- **Absent.** There are no overrides. Do nothing, say nothing, and do not open `protocol.md`. Override is opt-in.
- **Unreadable.** The session cannot access the current host's data root, or the read fails for any other reason, so there may be overrides you cannot see. Say so out loud, hold every shipped rule in force including Rule 1, and record that the calibration was unavailable rather than absent, so a resumed session does not inherit the silence as a clean read.
- **Present.** Read `protocol.md` in this directory before applying anything, and apply it in full. It holds who reads which entries and when, the file format, the three operations, the declaration protocol (including the elevated-autonomy acknowledgement for any entry that loosens Rule 1 or Rule 2), and what to do with an ambiguous or conflicting entry.

This skill only reads and applies overrides; `deliberate-engineering-capture` writes them.

**Why the protocol lives in another file.** Every skill that applies a numbered lens consults this one, often more than once per session, and most sessions have no override file. Kept here, the full protocol was loaded into context on every consult to arrive at silence. Kept in `protocol.md`, a session without overrides reads only this page.
