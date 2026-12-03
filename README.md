# RankPrefixPlus

Shows rank prefixes and suffixes in chat based on permissions, with a configurable chat layout.
---

## Revival port — Paper 1.21.1

This repository is an unofficial revival fork of [TheBusyBiscuit-plugin-archive/RankPrefixPlus](https://github.com/TheBusyBiscuit-plugin-archive/RankPrefixPlus). The original project is no longer maintained for current servers, so it has been ported to **Paper 1.21.1** (Java 21). All credit for the original plugin goes to its original author(s). The original license and copyright notices are preserved unchanged — see `LICENSE` in this repository (license: MIT).

Current port version: **2.0-lakuna.1** — see [CHANGELOG.md](CHANGELOG.md) for the port's change history.

What changed in the port:
- Paper API 1.21.1; Java 21; PlaceholderAPI 2.11.6; Lombok 1.18.34; CS-CoreLib2 used as in the original.
- The bundled config's auto-update now defaults to false.
- Fixed an original bug: the chat layout tokens {PREFIX} {PLAYER} {SUFFIX} {MESSAGE} were never replaced anywhere, so the raw layout string appeared in chat. Token replacement is now implemented.
