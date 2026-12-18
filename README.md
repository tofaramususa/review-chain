# review-chain

A [Claude Code](https://code.claude.com) skill that runs **three reviews of the same change, one after another**, then reconciles them into a single report.

Most review tools give you one pass. A chain is stronger because each reviewer works from a different altitude, and — crucially — each one investigates *before* it sees the others' conclusions, so it can't just agree with them.

## How it works

review-chain is a coordinator. It doesn't review the diff itself. It runs three stages, each in its own fresh subagent:

1. **code-reviewer** — a line-level bug hunt; every finding verified against the code.
2. **staff-engineer** — the ticket, system and production view.
3. **requesting-code-review** — a fresh senior reviewer that checks the work against its requirements.

Each stage runs in two turns. First it investigates on its own, not knowing the earlier reports exist. Only then does the coordinator hand it the earlier reports, so it can **confirm, dispute, or follow up** each earlier finding through its own lens. The coordinator merges the three reports into one severity-ranked list, settling any disagreements, and tells you which findings one stage raised and another independently confirmed — the strongest signal the chain gives.

It is read-only: no edits, commits, pushes, PR comments or ticket changes unless you ask.

## Requirements

review-chain **orchestrates three other skills** — it does not include them. Install the three you want before using it (the skill will tell you if one is missing and offer to skip that stage):

| Stage skill | Where to get it |
|---|---|
| `code-reviewer` | [claude-code-templates](https://github.com/davila7/claude-code-templates) (MIT) |
| `staff-engineer` | [`tofaramususa/staff-engineer`](https://github.com/tofaramususa/staff-engineer) |
| `requesting-code-review` | Anthropic's [superpowers](https://github.com/anthropics/skills) plugin |

review-chain looks for each one in the usual places, first match wins: your repo's `.claude/skills/<name>/`, your personal `~/.claude/skills/<name>/`, then installed plugin caches. So installing any of them as a plugin, or copying it into `~/.claude/skills/`, is enough.

It also uses `glab` (GitLab) or `gh` (GitHub) to read the target branch or MR/PR, when you point it at one.

## Install

### As a plugin (recommended)

```
/plugin marketplace add tofaramususa/review-chain
/plugin install review-chain@review-chain
```

Or from your shell:

```sh
claude plugin marketplace add tofaramususa/review-chain
claude plugin install review-chain@review-chain
```

### Manually

```sh
git clone https://github.com/tofaramususa/review-chain
cp -r review-chain/skills/review-chain ~/.claude/skills/    # every project
# or
cp -r review-chain/skills/review-chain .claude/skills/      # this project only
```

## Usage

Ask in plain words, for example:

- "Run a review chain on this branch"
- "Full review of PR 142 before I merge"
- "Three-stage review of my staged changes"

You can also run it directly with `/review-chain` (or `/review-chain:review-chain` when it's installed as a plugin).

## Layout

```
.claude-plugin/
  plugin.json          plugin manifest
  marketplace.json     lets this repo act as a one-plugin marketplace
skills/review-chain/
  SKILL.md             the skill
```

## License

[MIT](LICENSE). The three stage skills it orchestrates are each covered by their own licenses, linked above; this repo does not redistribute them.
