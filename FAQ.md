# FAQ

Answers drawn from the repo README, spec docs, and site. Where the docs are the authority, they are linked.

## What is a `.idiomark` file?

A portable JSON file capturing how a specific person speaks and thinks — voice, tone, writing patterns, values, cognitive style — validated against a published JSON Schema, so AI systems can sound like that person and understand them. See [Format](Format).

## Is the format stable?

Pre-1.0 overall. [`spec/v1`](https://github.com/idiomark/idiomark/tree/main/spec/v1) is the stable surface with a backward-compatibility promise; [`spec/v2`](https://github.com/idiomark/idiomark/tree/main/spec/v2) is experimental. Breaking v1 changes are rejected in PRs — breaking ideas go to v2.

## What entity types can a profile describe?

`human`, `brand`, `bot`, or `fictional` — set in `metadata.entity.type`.

## Are v1 files forward-compatible with v2?

Yes. V2 is a superset of v1: all v1 files are valid v2 files; v2 adds optional experimental fields.

## How does versioning work?

Meta-style: v2 features ship experimentally alongside stable v1 without breaking readers. V1 versions follow `1.MAJOR.PATCH[-PRERELEASE]`. See [Format](Format#versioning).

## Where do I get the SDK?

The `@idiomark/*` packages on npm — `core`, `sdk`, `cli`, `inference`, `mcp`, `projectors`. See [Packages](Packages).

## How do I contribute?

Read [CONTRIBUTING.md](https://github.com/idiomark/idiomark/blob/main/CONTRIBUTING.md). Schema feedback is the highest-value contribution right now (the format is pre-1.0). Ground rules: one PR, one concern; spec changes require an issue first; no new runtime dependencies without discussion. Open a [GitHub issue](https://github.com/idiomark/idiomark/issues) to start.

## What license?

[MIT](https://github.com/idiomark/idiomark/blob/main/LICENSE) © Jordan Newell. No lock-in.

## Where is the website?

[idiomark.org](https://idiomark.org), source at [`idiomark/idiomark.github.io`](https://github.com/idiomark/idiomark.github.io).
