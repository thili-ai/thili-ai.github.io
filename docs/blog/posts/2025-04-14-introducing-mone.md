---
date: 2025-04-14
authors:
  - gopi
tags:
  - open-source
  - mone
  - cli
  - productivity
---

# Introducing mone — a personal AI assistant that actually thinks

I've been using task managers for 25 years. Notebooks, Todoist, Things, Notion, plain text files. None of them solved the actual problem: *I have 40 things on my list, I just opened my laptop, and I don't know where to start.*

So I built mone.

<!-- more -->

## What it is

mone is a CLI tool. You add tasks in plain language, and it uses Claude to extract the structure — title, due date, estimate, priority. Then you ask `mone next` and it looks at the whole list and tells you what to work on, with reasoning.

```bash
mone add "finish the auth PR by Friday, about 2 hours"
mone add "review the design doc, low priority, 30 mins"
mone next --hours 1
```

That last command knows you have one hour, looks at urgency, priority, momentum (started tasks), and gives you a recommendation with an explanation. Not a ranked list. One answer.

## The part that surprised me

The feature I didn't plan but that turned out to be the most useful is `--think`.

```bash
mone add "prepare for system design interview next week" --think
```

An agent kicks off. It breaks the task into concrete subtasks. For each subtask that needs background knowledge, it fetches relevant pages and arXiv papers. It saves the research to your local wiki. Then it reports back with a plan.

I tested it with "understand the Raft consensus algorithm". It came back with six subtasks, fetched the original Raft paper summary, found a couple of explainers, saved everything to my wiki, and pointed me at the right subtask to start with. That took about 45 seconds and saved me an hour of figuring out where to begin.

## Design decisions worth explaining

**Offline-first.** Every command except `add` (AI parsing) and `next` (AI reasoning) works with no API key. The tool is useful without Claude — Claude just makes it better.

**Forced tool use for extraction.** When you run `mone add`, Claude doesn't return free text that we parse. It calls a tool with a typed schema. This means the extraction is deterministic and testable with static fixtures. No brittle regex on LLM output.

**Local SQLite.** Your data lives at `~/.local/share/mone/mone.db`. No cloud sync, no account. You own it.

**Faster-whisper for speech.** The `mone wake` daemon listens for "eda mone" and then records your command. It transcribes everything locally with faster-whisper. No audio leaves your machine.

**The wiki.** Everything the agent researches, every meeting summary, every page you fetch with `--save` goes into a local SQLite-backed wiki. `mone wiki search "RAG"` searches it by keyword. Future: vector embeddings for semantic search.

## What's next

Recording meetings is working — `mone record --system` captures system audio on macOS (via BlackHole), transcribes live in 30-second chunks, and runs Claude over the transcript when you stop. Action items come out as mone tasks.

Next up: a `mone recap` command that looks at what you did today and generates a brief — useful if you write daily standups or just want to know where the time went.

## Try it

```bash
pipx install mone
export ANTHROPIC_API_KEY=sk-ant-...
mone add "something you've been putting off" --think
```

The code is on [GitHub](https://github.com/thili-ai/mone). MIT licensed. PRs welcome — especially new `fetch` plugins (Notion, Linear, Jira would be useful).

The name comes from the Malayalam word *mone* (മോനേ) — used affectionately like "buddy" or "son". As in: *eda mone, what should I do now?*

That's the whole pitch.
