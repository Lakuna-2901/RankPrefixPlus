# Changelog

Changes introduced by this revival port. The original project's own history lives in the original repository ([TheBusyBiscuit-plugin-archive/RankPrefixPlus](https://github.com/TheBusyBiscuit-plugin-archive/RankPrefixPlus)) and in this fork's git history.

## [2.0-lakuna.1] — 2026-12-03

Unofficial port of [TheBusyBiscuit-plugin-archive/RankPrefixPlus](https://github.com/TheBusyBiscuit-plugin-archive/RankPrefixPlus) to Paper 1.21.1 / Java 21. License: MIT (unchanged from the original).

### Port changes
- Paper API 1.21.1; Java 21; PlaceholderAPI 2.11.6; Lombok 1.18.34; CS-CoreLib2 used as in the original.
- The bundled config's auto-update now defaults to false.
- Fixed an original bug: the chat layout tokens {PREFIX} {PLAYER} {SUFFIX} {MESSAGE} were never replaced anywhere, so the raw layout string appeared in chat. Token replacement is now implemented.

### Verification
- Built successfully and verified running on a Paper 1.21.1 test server (survival2).
