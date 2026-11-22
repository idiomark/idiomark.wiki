# Idiomark Wiki

> **The personality format for AI.**

[Idiomark](https://github.com/idiomark/idiomark) is an open (MIT) file format + SDK that captures how a specific person speaks and thinks — voice, tone, writing patterns, values, cognitive style — into a portable `.idiomark` file, so AI systems can sound like that person and understand them, instead of sounding generic.

## What a .idiomark file is

A `.idiomark` file is a JSON document (validated against a published JSON Schema) containing a personality profile: how the person's voice reads, what their writing patterns look like statistically, what domains they know, what values they express, and what terminology they use. Conceptually:

```ini
[voice]
tone        = direct, dry
hedging     = low
[writing]
sentence    = short. fragments welcome.
emoji       = never
[values]
candor      = core
brevity     = core
```

The on-disk format is JSON — see [Format](Format) for the real schema.

## Why

AI models generate beige responses by default. Prompting for a persona every time doesn't scale and doesn't travel — what works on one model drifts on another. A `.idiomark` file is a durable, versioned, portable personality profile that any system can consume.

## Pages

- **[Format](Format)** — spec overview: file structure, core sections, validation, versioning
- **[Packages](Packages)** — the `@idiomark/*` monorepo packages
- **[FAQ](FAQ)** — common questions, answered from the spec and docs

## Links

- Spec: [`spec/v1`](https://github.com/idiomark/idiomark/tree/main/spec/v1) (stable) · [`spec/v2`](https://github.com/idiomark/idiomark/tree/main/spec/v2) (draft)
- Packages: `@idiomark/*` on npm
- Website: [idiomark.org](https://idiomark.org)
- Issues: [github.com/idiomark/idiomark/issues](https://github.com/idiomark/idiomark/issues)
- Contributing: [CONTRIBUTING.md](https://github.com/idiomark/idiomark/blob/main/CONTRIBUTING.md)
- License: [MIT](https://github.com/idiomark/idiomark/blob/main/LICENSE) © Jordan Newell

## Status

Pre-1.0. The format is in active development; breaking changes are possible before v1 is locked. Spec v1 is the stable surface; spec v2 is experimental.
