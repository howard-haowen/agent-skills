---
name: haowen-opencli-wikipedia
description: Query Wikipedia articles, summaries, search results, random articles, and yesterday's trending pages from the terminal using `opencli wikipedia`. Use when the user asks to look up Wikipedia topics, search Wikipedia, get article summaries or full plain-text extracts, check trending Wikipedia articles, or fetch Wikipedia content in a specific language.
---

# Opencli Wikipedia

Query Wikipedia from the CLI without a browser (`browser: false`, all subcommands are read-only).

## Subcommands

| Subcommand | Usage | Key Options | Output Columns |
| --- | --- | --- | --- |
| `search` | `opencli wikipedia search <query> [options]` | `--limit <int>` (default `10`), `--lang <str>` (default `en`) | `title`, `snippet`, `url` |
| `summary` | `opencli wikipedia summary <title> [options]` | `--lang <str>` (default `en`) | `title`, `description`, `extract`, `url` |
| `page` | `opencli wikipedia page <title> [options]` | `--lang <str>` (default `en`), `--paragraphs <int>` (default `0` = full) | `title`, `description`, `pageId`, `paragraphs`, `extract`, `url` |
| `random` | `opencli wikipedia random [options]` | `--lang <str>` (default `en`) | `title`, `description`, `extract`, `url` |
| `trending` | `opencli wikipedia trending [options]` | `--limit <int>` (default `10`), `--lang <str>` (default `en`) | `rank`, `title`, `description`, `views` |

## Common Options

- `-f, --format <fmt>`: `table` (default), `plain`, `json`, `yaml`, `md`, `csv`
- `--trace <mode>`: `off` (default), `on`, `retain-on-failure`
- `-v, --verbose`: Debug output
- `-h, --help`: Show help (combine with `-f yaml` for structured schema)

## Workflow & Examples

1. **Search first** when the exact article title is unknown, then pass the returned `title` to `summary` or `page`:

```sh
opencli wikipedia search "AI agents" -f md
```

1. **Get a concise summary** for quick context:

```sh
opencli wikipedia summary "AI agent" -f md
```

1. **Fetch full or capped article text** (quote titles with spaces or parentheses):

```sh
opencli wikipedia page "Transformer (machine learning model)" --paragraphs 5 -f md
```

1. **Query another language edition** with `--lang` (`en`, `zh`, `ja`, `de`, ...):

```sh
opencli wikipedia summary "人工智慧" --lang zh -f json
```

1. **Check yesterday's most-read articles** or pick a random article:

```sh
opencli wikipedia trending --limit 10 -f md
opencli wikipedia random -f yaml
```

## Notes

- Prefer `-f json` or `-f yaml` when piping output to scripts or `jq`/`yq`, and `-f md` when presenting tables or extracts directly.
- If `opencli` help is needed for a specific subcommand, run `opencli wikipedia <command> --help -f yaml`.
