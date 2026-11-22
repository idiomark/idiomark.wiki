# Packages

The Idiomark implementation is a pnpm monorepo at [`idiomark/idiomark`](https://github.com/idiomark/idiomark), published as `@idiomark/*` packages on npm.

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
