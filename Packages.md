# Packages

The Idiomark implementation is a pnpm monorepo at [`idiomark/idiomark`](https://github.com/idiomark/idiomark), published as `@idiomark/*` packages on npm. All six packages are published; current line is **0.1.x**.

## Install

```bash
# Core library (schema, loader, reader, validator, generator)
npm install @idiomark/core

# CLI — global install or use via npx
npm install -g @idiomark/cli
npx idiomark --help
```

| Package | npm |
|---------|-----|
| `@idiomark/core` | [`npmjs.com/package/@idiomark/core`](https://www.npmjs.com/package/@idiomark/core) |
| `@idiomark/sdk` | [`npmjs.com/package/@idiomark/sdk`](https://www.npmjs.com/package/@idiomark/sdk) |
| `@idiomark/cli` | [`npmjs.com/package/@idiomark/cli`](https://www.npmjs.com/package/@idiomark/cli) |
| `@idiomark/inference` | [`npmjs.com/package/@idiomark/inference`](https://www.npmjs.com/package/@idiomark/inference) |
| `@idiomark/mcp` | [`npmjs.com/package/@idiomark/mcp`](https://www.npmjs.com/package/@idiomark/mcp) |
| `@idiomark/projectors` | [`npmjs.com/package/@idiomark/projectors`](https://www.npmjs.com/package/@idiomark/projectors) |

## CLI quickstart

| Command | What it does |
|---------|--------------|
| `idiomark clone @user -t -o user.idiomark` | Clone a personality from Twitter (`-g` for GitHub, URL also works) |
| `idiomark become user.idiomark` | Become a personality (interactive chat) |
| `idiomark diff me.idiomark you.idiomark` | Compare two personalities side-by-side |
| `idiomark whoami user.idiomark` | Quick identity dump |
| `idiomark doctor user.idiomark` | Health check a personality file |
| `idiomark validate user.idiomark` | Validate against the schema |
| `idiomark serve user.idiomark` | Start a local inference server |
| `idiomark merge a.idiomark b.idiomark -o hybrid.idiomark` | Merge personalities |

Full command reference: [`packages/cli/README.md`](https://github.com/idiomark/idiomark/blob/main/packages/cli/README.md). `become`/`serve` need an LLM provider key (`ANTHROPIC_API_KEY` or `OPENAI_API_KEY`).

| Package | Path | What it does |
|---------|------|--------------|
| `@idiomark/core` | [`packages/core`](https://github.com/idiomark/idiomark/tree/main/packages/core) | Schema, loader, reader, validator, generator — extraction from platforms (GitHub, Twitter, Reddit, raw text), validation, personality-injected response generation, inference server, v2 experimental dimensions |
| `@idiomark/sdk` | [`packages/sdk`](https://github.com/idiomark/idiomark/tree/main/packages/sdk) | High-level API for consuming profiles |
| `@idiomark/cli` | [`packages/cli`](https://github.com/idiomark/idiomark/tree/main/packages/cli) | `idiomark` command-line tool |
| `@idiomark/inference` | [`packages/inference`](https://github.com/idiomark/idiomark/tree/main/packages/inference) | Apply a profile to AI responses |
| `@idiomark/mcp` | [`packages/mcp`](https://github.com/idiomark/idiomark/tree/main/packages/mcp) | MCP server exposing profiles to agents |
| `@idiomark/projectors` | [`packages/projectors`](https://github.com/idiomark/idiomark/tree/main/packages/projectors) | Project a profile onto tasks |

## Building locally

```bash
pnpm install
pnpm build
node packages/cli/dist/index.js --help
```

Run `pnpm test` before any PR — see the repo's [CONTRIBUTING.md](https://github.com/idiomark/idiomark/blob/main/CONTRIBUTING.md).
