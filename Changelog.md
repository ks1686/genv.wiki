# Changelog

The full history is [CHANGELOG.md](https://github.com/ks1686/genv/blob/main/CHANGELOG.md) in the repository. This page only marks the current line so the wiki is not read as the v2.0 notes that used to live here.

## v4.7.2 — 2026-10-10

`genv clean` no longer fails when another uv process holds the cache lock, and an empty pip cache is reported as already empty.

## v4.7.1 — 2026-10-09

`genv service restart <name>`. Package version constraints and spec/lock reads are bounded. The published JSON Schemas match the managers genv actually accepts.

## v4.7.0 — 2026-10-08

Schema v10: local module composition and verified, dependency-aware service changes.

## v4.6.0 — 2026-10-01

Declarative Windows Task Scheduler services (`services.*.scheduled_task`).
