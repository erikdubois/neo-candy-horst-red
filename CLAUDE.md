# CLAUDE.md — neo-candy-horst-red

## Project overview

Standalone repo for the **neo-candy-horst-red** folder-icon theme — the places-only folder set extracted
from Mint-Y, re-based onto the neo-candy-icons fallback. Part of the Horst collection.

## Current state

Ships one theme: `usr/share/icons/neo-candy-horst-red/` — folders only. Packaged as `neo-candy-horst-red-icons-git`
(recipe in `~/KIRO-PKG-BUILD-ICONS/neo-candy-horst-red/`), `depends=('neo-candy-icons-git')`.

## Patterns & decisions

- Folders only; everything else inherits neo-candy-icons. `icon-theme.cache` gitignored
  (rebuilt by the pacman hook on install). Theme/repo casing follows the family convention.
