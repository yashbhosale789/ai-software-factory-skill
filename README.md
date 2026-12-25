# AI Software Factory

A Claude Code skill that takes a software task through a team of agents: research, a brief you approve, test-first coding, independent checks, and a READY or NOT READY verdict.

It is for solo developers who have nobody to question the plan or review the code. It is not a replacement for a team.

![Architecture](docs/architecture.svg)

Download [docs/architecture.html](docs/architecture.html) and open it in a browser for the interactive version. Its source is [docs/architecture.json](docs/architecture.json).

## Install

macOS, Linux or Git Bash:

```bash
mkdir -p ~/.claude/skills
cp -r ai-software-factory ~/.claude/skills/
```

PowerShell:

```powershell
New-Item -ItemType Directory -Force "$HOME\.claude\skills" | Out-Null
Copy-Item ai-software-factory "$HOME\.claude\skills\" -Recurse -Force
```

If the command does not appear, run `/reload-skills`. Run the copy again after each change to `ai-software-factory/SKILL.md`.

## Use

1. In the repository you want to change, type `/ai-software-factory <task>`.
2. Read the brief. No files are written before you approve it (except with `--auto`, below).
3. Type `/model sonnet`, then `/effort medium`, so the build does not run on Opus.
4. Reply `approve`, or `approve with outside tools`.

Ask for a branch, push or pull request in the task if you want one. The factory never merges or deploys.

### Without approval: `--auto`

```text
/ai-software-factory --auto <task>
```

`--auto` must come first. Instead of waiting for you, a separate agent checks the brief against your request, then the factory builds it on a new local branch. The report lists every assumption it made.

- It needs a Git repository with a clean working tree.
- It still stops and asks about deleting data, migrations, money, new dependencies, weaker security, breaking a public contract, live services or an unclear goal.
- It stops if the brief check does not pass.
- Changes stay uncommitted on the branch unless you ask for delivery.
- Claude Code can still ask for permission to run commands, so allow your test commands first.
- Opus coordinates the whole run, so it costs more than approving the brief and switching to Sonnet.

## Models

| Work | Model |
|---|---|
| Plan, brief and hard decisions | Opus 5.6 |
| Research | Haiku 5.5 or Sonnet 5.6 |
| Coordinating and QA | Sonnet 5.6 |
| Coding | Haiku 5.5 or Sonnet 5.6, by difficulty |
| Final review | Sonnet 5.6, or Opus 5.6 for risky tasks |

## Outside tools (optional)

These reduce Claude usage. They are off by default because they **send your code to other companies**.

| Tool | Work |
|---|---|
| Antigravity CLI (`agy`) | Routine and standard coding |
| Codex CLI | One code review per run |
| Copilot CLI | Backup for small coding jobs |
| OpenCode | Pull request text, public repositories only |

Install and sign in to the ones you want. If one is missing, fails or hits its limit, Claude does that work. To allow them for a whole project, add this line to its `CLAUDE.md`:

```text
Outside tools are allowed for the AI software factory.
```

## Status

Tested on Windows with full runs on small Python projects: with approval, with outside tools, and with `--auto`. Not yet tested in a full run: `--auto` together with outside tools, pull requests, a NOT READY verdict, and resuming an interrupted run.

## Next steps

A possible next step is a desktop app for this workflow. Nothing is built yet. Ideas so far:

- Read, change and approve briefs
- Watch the agents work in real time
- Choose the model for each step
- Track cost and test evidence in one place

## Licence

[MIT](LICENSE)
