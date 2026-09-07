---
"blume": patch
---

Keep the generated sidebar in authored order when loose pages and groups are siblings. Pages outside any group used to be hoisted above every group at the root (and at the top of each tab section), so a numeric prefix or `order` that placed a page after a folder was silently ignored. Flat groups now indent their pages behind the same left rule an open `group` disclosure uses, so a page that sorts after a section reads as its own row instead of the section's last child, and the hoist is gone in every display mode.
