# Format

Overview of the `.idiomark` file format. This page summarizes what the repo's specs state — the authoritative sources are [`spec/v1/README.md`](https://github.com/idiomark/idiomark/blob/main/spec/v1/README.md) and [`spec/v2/README.md`](https://github.com/idiomark/idiomark/blob/main/spec/v2/README.md).

## Format basics

- JSON document, validated against a JSON Schema (Draft-07)
- Schema location: `spec/v1/idiomark.schema.json`
- Language-agnostic: any implementation that can produce/consume JSON works

## Minimal valid file (v1)

```json
{
  "idiomark": "1.0.0",
  "id": "idiomark_unique_identifier",
  "created": "2026-01-01T00:00:00Z",
  "updated": "2026-01-01T00:00:00Z",
  "metadata": {
    "entity": {
      "type": "human",
      "sources": ["github"]
    },
    "extraction": {
      "date": "2026-01-01T00:00:00Z",
      "sample_size": 100,
      "timeframe": {
        "from": "2025-01-01T00:00:00Z",
        "to": "2026-01-01T00:00:00Z"
      }
    }
  },
  "personality": {
    "voice": { },
    "patterns": { },
    "domains": [],
    "values": [],
    "knowledge": { }
  }
}
```

## Root fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `idiomark` | string | yes | Protocol version (`^1\.\d+\.\d+(-[a-zA-Z0-9]+)?$`) |
| `id` | string | yes | Unique identifier (`^idiomark_[a-zA-Z0-9_-]+$`) |
| `created` | string | yes | ISO 8601 timestamp of file creation |
| `updated` | string | yes | ISO 8601 timestamp of last update |
| `metadata` | object | yes | Extraction metadata |
| `personality` | object | yes | Personality profile data |
| `signature` | string | no | Optional cryptographic signature |

## The personality object

| Section | Contents |
|---------|----------|
| `voice` | Tone, formality, humor, sarcasm, enthusiasm, directness (each 0.0–1.0); optional Big Five fields |
| `patterns` | Sentence/paragraph length stats, emoji usage, punctuation, capitalization; optional LIWC psycholinguistic categories |
| `domains` | Areas of expertise, each with `name`, `confidence`, optional `evidence` |
| `values` | Expressed values with `name`, `sentiment` (positive/negative/neutral), `confidence` |
| `knowledge` | `frequent_terms`, optional `mentions` (people/projects/organizations), `topics.primary` / `topics.secondary` |

Metadata distinguishes entity `type`: `human`, `brand`, `bot`, or `fictional`, plus extraction provenance (`sources`, `sample_size`, `timeframe`, optional `validator`).

## Validation rules (highlights)

- All scores and confidence values are `0.0`–`1.0`
- `sample_size` must be `>= 1`
- Empty arrays are valid; `null` is not
- Timestamps are ISO 8601, UTC; `created` should not change after file creation
- The `id` field is restricted to ASCII alphanumeric, underscore, hyphen

See the [full validation rules](https://github.com/idiomark/idiomark/blob/main/spec/v1/README.md#validation-rules) in the spec.

## Versioning

- V1 versions follow `1.MAJOR.PATCH[-PRERELEASE]` — the major version is fixed at `1`
- V1 compatibility promise: backward compatible, no required-field removal, no type changes; new fields arrive as optional additions
- V2 is experimental and is a superset of v1: all v1 files are valid v2 files; upgrading means changing the version string and adding optional fields
- The repo follows a meta-style versioning model: v2 features ship experimentally alongside stable v1 without breaking readers

### V2 experimental dimensions

- `big_five` — the OCEAN personality model traits plus confidence
- `linguistic_markers` — pronoun usage, hedging, absolutist language, concreteness
- `communication_style` — question frequency, self-disclosure, task-vs-social orientation, conflict approach, explanation style
- `cognitive_patterns` — thinking style, decision making, information processing, learning preference
- `emotional_patterns` — baseline tone, expressiveness, emotional contagion, emotion word diversity
- `social_dynamics` — leadership style, status orientation, in-group signals, humor targets
- `_meta` — experimental field tracking: populated fields, per-field confidence, field sources (llm/statistical/manual/inferred), analyzer version

All v2 dimensions are optional and designed to gather data on what features provide value.
