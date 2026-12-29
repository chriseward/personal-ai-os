# Personal AI OS

A simple pattern for working with AI that doesn't reset every time you open a new chat or switch tools.

> **The AI doesn't learn. Your files do.**
> Treat every AI like a new assistant who reads your files before every task. It looks up the facts, follows the rules, and adds what it learned back to the files.

People need to shift from being operators of computers to orchestrators of them. An operating system for your own AI work is a way to get started.

## The problems it solves

1. **Vendor context jail.** Your context lives in one vendor's database. Switch tools and you start over.
2. **Task repetition.** The model doesn't learn from you, and it ignores rules you've already written down unless something makes it check them first.
3. **You're the glue.** You copy and paste between apps to connect work that should already be connected.
4. **You have to ask the right way.** The model knows the world from its training, but it only knows your world from its context. You connect your own experience intuitively; the model can't, unless that experience is in front of it. You end up translating your intuition into the perfect prompt.
5. **Model drift.** Models change underneath you. Build on your rules, not on a model's personality. If your system depends on what's written in your files and checked by tests, a model change is an upgrade to test, not a crisis to recover from.

## Building block 1: local files

Your context (who you are, how you like things done, your rules and your project state) lives as plain files you own, not in a vendor's database. Any AI can read them, so switching vendors loses nothing.

```
personal-ai-os/
├── context/
│   ├── profile.md        who you are, at the level that stays true for months
│   └── preferences.md    how you want the AI to behave and format work
├── rules/
│   └── writing.md        written rules for one kind of task
├── templates/
│   └── handoff.md        what a session summary should hold
└── commands.md           short codes for tasks you repeat
```

The files here are examples. Swap in your own.

## Building block 2: commands

Two or three characters replace a paragraph of instructions you'd otherwise retype every time. See [commands.md](commands.md).

| Code | What it does |
|---|---|
| `GD` | Format the input and save it as a Google Doc |
| `DL` | Fetch a file from Drive to Downloads, or list recent files to pick from |
| `SUM` | Summarize the session into a handoff note for a fresh context window |

Start with one task you repeat every week. Write down the rules for it and give it a code.

## How to use it

1. Put the folder somewhere every AI tool you use can reach (a synced drive, a repo, or a project's knowledge files).
2. Tell the AI, once per project or in its custom instructions: *Before every task, read `context/` and any file in `rules/` that applies. Follow `commands.md` when a message starts with a code. When you learn something durable, propose an edit to the right file.*
3. Review the edits it proposes. The files only get better if you keep them true.
