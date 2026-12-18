# AGENTS.md

## 1. Repository purpose

This repository is the source of truth for global AI agent skills shared across agents. It is intended to live directly at `~/.agents/skills` and should be treated as the global skills directory, not a project-scoped skills folder.

## 2. Directory conventions

- Each direct child directory or directory symlink is a skill; list entries in this repo or run `npx skills ls -g --json` to determine which skills are installed.
- Each skill should resolve to a `SKILL.md` file. Use symlink-aware checks such as `find -L . -maxdepth 2 -name SKILL.md` when validating.
- Custom skills must use folder names starting with `haowen-`.
- Public/upstream skills may keep their original names.
- The global lock file is `~/.agents/.skill-lock.json`, outside this repo root.
- Generated files and lock files should not be hand-edited unless necessary; prefer tool-managed updates.

## 3. Skill authoring rules

- Custom skills must start with `haowen-`.
- Each custom skill must have a clear `SKILL.md`.
- `SKILL.md` should include frontmatter with `name` and `description` when appropriate.
- Keep instructions specific, operational, and testable.
- Do not include secrets, private tokens, or machine-specific paths unless absolutely necessary.
- Prefer reusable procedures over one-off notes.

## 4. Public skill rules

- Do not casually edit upstream-installed skills.
- If behavior needs customization, prefer creating a `haowen-*` wrapper or companion skill.
- Review diffs after syncing upstream skills.
- Whenever new skills are installed, update `README.md` to reflect the current installed skills.
- Do not overwrite local custom skills during sync.

## 5. `npx skills` commands

Known global-scope command:

```bash
npx skills update -g
```

This updates all public/upstream global skills, may modify skill folders under `~/.agents/skills`, and updates the global lock file at `~/.agents/.skill-lock.json`.

Other useful commands observed from `npx skills --help` examples; verify behavior before using on important changes:

```bash
npx skills ls -g --json                 # list global skills
npx skills add <package> -g             # add a public skill package globally
npx skills add <package> -g --skill <skill-name>
npx skills init <name>                  # initialize a skill skeleton
cat ~/.agents/.skill-lock.json          # inspect the global lock file
```

Avoid project-scoped assumptions such as `./skills-lock.json` unless such a file actually exists in this repo.

The `quarkdown` skill is installed as a symlink to the skill bundled with the Homebrew `quarkdown` package. If it needs to be recreated, use the global skills directory path:

```bash
ln -sfn "$(quarkdown doctor get agent-skill)" ~/.agents/skills/quarkdown
```

The symlink target contains the Homebrew version number, so it dangles after `brew upgrade quarkdown`; rerun the command above to repair it. Because it is an absolute machine-specific path, do not commit the `quarkdown` symlink to the public remote.

## 6. README maintenance

- Whenever a user asks an AI agent to update `README.md`, always rerun:

```bash
uvx skillsaw tree
```

- Update the `README.md` Skills tree output block with the fresh command output.
- If the command errors, do not silently paste stale output; report the error and suggest concrete fixes, such as checking the command spelling, installing/repairing `uv` or the `skillsaw` package, and rerunning from `~/.agents/skills`.

## 7. Git workflow

- Commit changes to custom skills normally.
- After running `npx skills update -g`, review `git diff` inside `~/.agents/skills`.
- Also check whether `~/.agents/.skill-lock.json` changed.
- Because `~/.agents/.skill-lock.json` is outside the repo root, mention it explicitly in commit or sync notes if it is not tracked.
- Never use git to track Node.js artifacts such as `node_modules/`; this applies to the repository root and every skill folder.
- Do not commit secrets, local caches, or large generated artifacts.

## 8. Validation checklist

Before finishing any change:

- Confirm every changed skill has a valid `SKILL.md`.
- Confirm custom skill folders start with `haowen-`.
- If skills were added or removed, list direct child folders and update `README.md` accordingly.
- Run available validation/listing commands if present, such as `npx skills ls -g --json`.
- Show changed files with `git status --short`.
- Mention whether `~/.agents/.skill-lock.json` changed.
- Summarize assumptions and any uncertain commands.

<!-- BEGIN zotero-cli skill (managed by `zotero-mcp install-skill`) -->

## Zotero library access

Read and write a Zotero library from the shell with the `zotero-cli` command - search papers by keyword or meaning, read PDF full text and page ranges, get and set metadata, manage collections, tags, notes and annotations, add items by DOI/URL/ISBN, and export bibliographies. Use whenever the user asks about their Zotero library, references, citations, papers they have saved, or their reading notes.

Read `zotero-cli/SKILL.md` before using it. Prefer it over the Zotero MCP server when you have shell access: the MCP tool schemas cost ~13k tokens of context on every request, this costs only what you run.

Quick check that it is set up: `zotero-cli config`. Pass `--json` whenever you will parse the output.

<!-- END zotero-cli skill -->
