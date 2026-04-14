# mone

> *"Eda mone, what should I do now?"*

A personal AI assistant for your terminal. MIT licensed. Built for developers who think in CLI and want their tools to stay out of the browser.

**GitHub**: [github.com/thili-ai/mone](https://github.com/thili-ai/mone)

---

## Why we built it

We kept adding tasks to various apps and forgetting about them. The problem wasn't the tools — it was that none of them could tell you what to work on *right now*, given everything you have on your plate. And none of them could go figure things out on their own.

So we built mone. You describe tasks in plain English, it parses them. You ask what to do next, it reasons over the list and tells you. You say "think about this task", it breaks it down, does background research, updates your wiki, and comes back with a plan.

The name comes from the Malayalam word *mone* (മോനേ) — used affectionately like "son" or "buddy". As in: *eda mone, do this work*.

---

## Install

```bash
pipx install mone

# With voice and recording support
pip install "mone[speech]"
```

---

## What it does

### Task management in plain English

```bash
mone add "finish the auth PR by Friday, about 2 hours"
# AI extracts: title, due date, estimate, priority, tags
# Shows parsed result, asks you to confirm

mone list
mone next                  # AI picks the best next task and explains why
mone next --hours 1        # fit a task to the time you have
mone start 3
mone done 3
```

### Intelligent task breakdown

```bash
mone add "prepare for system design interview next week" --think
```

The agent kicks off:

1. Breaks the task into concrete subtasks
2. Fetches relevant web pages and arXiv papers
3. Saves research notes to your personal wiki
4. Reports back with a plan

```bash
mone think 5       # run the agent on an existing task
mone subtasks 5    # see the breakdown and progress
```

`mone next` surfaces subtasks automatically — it won't point you at a parent task when there are real steps to take.

### Fetch and summarize anything

```bash
mone fetch web https://example.com --do "make a tutorial from this"
mone fetch arxiv 1706.03762 --do "explain the methodology simply"
mone fetch arxiv "search:retrieval augmented generation"
mone fetch github https://github.com/owner/repo
mone fetch confluence 12345 --do "extract action items" --as-tasks

# Save to your personal wiki
mone fetch arxiv 1706.03762 --save
```

### Personal wiki

Everything you save with `--save`, every meeting summary, every research note the agent finds — stored locally in SQLite, searchable by keyword.

```bash
mone wiki list
mone wiki search "RAG"
mone wiki show 4
mone wiki add "always use uv for Python projects" --tags "python,tooling"
```

### Meeting recorder

Records mic or system audio, transcribes live with [faster-whisper](https://github.com/SYSTRAN/faster-whisper) (fully local, no cloud), then Claude writes meeting notes and extracts action items.

```bash
mone record --system --summarize --action-items --title "Product standup"
# Live rolling transcript while recording
# Ctrl+C → AI writes notes → saved to wiki
# Action items → added to mone list
```

System audio on macOS via [BlackHole](https://github.com/ExistentialAudio/BlackHole):
```bash
brew install blackhole-2ch
```

### Voice control

```bash
mone listen          # speak a command, mone acts
mone wake            # always-on daemon, say "eda mone" to trigger
```

Uses faster-whisper locally. No audio leaves your machine.

---

## Architecture

- **CLI**: Typer + Rich
- **Storage**: SQLite via SQLModel (local, zero setup)
- **AI extraction**: Claude Haiku with forced tool use — reliable, cheap
- **AI reasoning**: Claude Sonnet for `next`, `think`, `fetch`, recording summaries
- **Speech**: faster-whisper (local) + sounddevice
- **Plugins**: web, GitHub, arXiv, Confluence

Two AI touchpoints:

1. `mone add` — forced tool use extracts structure from natural language
2. `mone next` / `mone think` / `mone fetch` / `mone record --summarize` — Claude reasons over content

Everything else is offline.

---

## Configuration

```bash
export ANTHROPIC_API_KEY=sk-ant-...

mone config set extract_model claude-haiku-4-5      # fast, cheap
mone config set priority_model claude-sonnet-4-6    # reasoning quality
mone config set github_token ghp_...                # for private repos
```

Config: `~/.config/mone/config.toml`  
Data: `~/.local/share/mone/mone.db`

---

## Contributing

```bash
git clone https://github.com/thili-ai/mone
cd mone
uv sync --extra dev
uv run pytest
uv run mone --help
```

Issues and PRs welcome. If you have a plugin idea or a fetch source you'd like to see supported, open an issue.

---

MIT License · Built by [Thili.ai](https://thili.ai)
