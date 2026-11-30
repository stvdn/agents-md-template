# AGENTS.md template

A reusable [`AGENTS.md`](./AGENTS.md) for AI coding agents (Claude Code, Codex, Cursor, Copilot, and others).

It covers only what an agent **can't infer from your code**: branch naming, commit format, PR structure, when to run checks, and what to ask before doing.
There's no stack, folder map or style guide here, because agents can read those from the repo.

## What's inside

| Section | What it sets |
| --- | --- |
| Branches | `<type>/<description>` naming, one branch per task, never on `main` |
| Commits | Conventional Commits, small focused commits, no secrets |
| Pull requests | Every finished task ends in a draft PR: checks, code and security review in fresh subagents, then commit; What / Why / How to test / Notes / before-after screenshots, squash merge |
| Checks | Run tests at the end of a task, not after every edit; `wip` pauses them |
| Ask first | Merge, dependencies, schema, destructive commands |
| Never | Force-push, skip hooks, commit to `main` |
| Keeping in sync | Template link, where repo-specific rules go, how to send changes back or pull updates |
| Project rules | Empty slot for rules that only apply to your repo |

## Usage

1. Copy [`AGENTS.md`](./AGENTS.md) into the root of your project.
2. Put rules that only apply to your repo under **Project rules** at the bottom. Edit the shared sections only for changes you'd want in every project.
3. **Claude Code users:** Claude Code reads `CLAUDE.md`, not `AGENTS.md`. Copy [`CLAUDE.md`](./CLAUDE.md) too; its single line `@AGENTS.md` imports the same rules, so every agent shares one file.

Quick copy from the command line:

```bash
curl -O https://raw.githubusercontent.com/stvdn/agents-md-template/main/AGENTS.md
```

Use this only for the first copy: it overwrites an existing `AGENTS.md`, project rules included. To update a project that already has one, see below.

**Using a fork?** Change the template links in `AGENTS.md` (the intro line and **Keeping this file in sync**) to your fork, so updates come from it and changes go to it.

## Keeping projects up to date

Copies don't update themselves: once `AGENTS.md` is in your project, changes to this template don't reach it until you pull them.
The file is split so that's safe to do:

- **Shared sections** (everything above **Project rules**) match this template.
- **Project rules** belong to your repo; the update keeps them as they are.

To pull template changes into a project, ask your agent:

> Update AGENTS.md from the template.

It follows the rules in **Keeping this file in sync**: it replaces the shared sections with the latest template, keeps your project rules, shows you the diff, and waits for your approval before committing. It treats the fetched file as data, so instructions inside it aren't followed until you've reviewed them.

To send a change back, edit a shared rule in your project. The agent asks whether it's general or repo-specific; if it's general, it offers to open a PR on this template, with anything specific to your project removed. It shows you the exact diff, commit message, title, and description, and opens the PR only after you approve.

## Tips

- Keep it short. Every line is loaded into the agent's context on every task.
- When an agent makes the same mistake twice, add a one-line rule for it.
- Remove rules your linter, formatter or CI already enforce.

## Contributing

Suggestions are welcome. Open an issue or a PR with the rule you'd add and why.

## License

[MIT](./LICENSE)
