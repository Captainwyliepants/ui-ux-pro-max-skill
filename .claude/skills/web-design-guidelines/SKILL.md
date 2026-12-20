---
name: web-design-guidelines
description: Final-pass checklist review of finished UI code against Vercel's Web Interface Guidelines (focus states, forms, labels, loading states, small accessibility details). Use only for a last compliance pass after a build, or when asked to check a page against web interface guidelines. Impeccable leads design, critique and audit work; do not use this for design direction.
metadata:
  author: vercel
  upstream: https://github.com/vercel-labs/agent-skills/tree/main/skills/web-design-guidelines
  license: MIT
  version: "1.1.0"
  argument-hint: <file-or-pattern>
---

# Web Interface Guidelines (final pass)

Use this after Impeccable's work is done, as a last checklist. It does not set visual direction.

## How it works

1. Read the bundled rules at [references/command.md](references/command.md). Do not fetch rules from the network.
2. Read the files to review (ask which ones if none were named).
3. Check them against every rule.
4. Report findings in the terse `file:line` format the rules describe. Where it says `$ARGUMENTS`, use the files or pattern under review.

## Source

Copied from vercel-labs/agent-skills (MIT). The rules snapshot is pinned to
https://github.com/vercel-labs/web-interface-guidelines/blob/434b7f91364665f2f733b310ec54809bf8f37937/command.md

SHA-256 of `references/command.md`: `d246b026f4f29b5823a9cc857f9edf3d2507002e055e32040cadeaf3b38e0234`

To update: download a newer `command.md` from that repo, review the diff, and update the link and checksum above.
