<p align="center"><img src="assets/banner.svg" alt="workbench: a workbench drawn as a blueprint, with a caliper and two squares on it" width="280"></p>

# workbench

**A workbench for AI coding agents: tooling that makes them ship like an engineer.**

<div align="center">

[![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/workbench-agents/workbench/badge)](https://scorecard.dev/viewer/?uri=github.com/workbench-agents/workbench) ![macOS](https://img.shields.io/badge/macOS-supported-success?logo=apple) ![Linux](https://img.shields.io/badge/Linux-supported-success?logo=linux)<br>
[![License](https://img.shields.io/github/license/workbench-agents/workbench)](LICENSE) [![Buy Me a Coffee](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-support-FFDD00?logo=buymeacoffee&logoColor=black)](https://buymeacoffee.com/dimalurie)

</div>

## Try it

1. **Add the marketplace.** Paste into [Claude Code](https://code.claude.com/docs/en/overview):

   ```
   /plugin marketplace add workbench-agents/workbench
   ```

2. **Install the plugins.** Any of them:

   ```
   /plugin install caliper@workbench
   /plugin install blueprint@workbench
   /plugin install level@workbench
   ```

3. **Set up your repo.** Open it in Claude Code and run:

   ```
   /caliper:init
   /blueprint:init
   /level:init
   ```

   Each walks you through its steps, one at a time.

You now have:

- **With caliper:** a board, issue forms, git hooks, CI checks, a protected `main` and a release workflow. Your agent works issue by issue, through reviewed PRs.
- **With Blueprint:** a tree of design records in `blueprint/`. Each decision, with its why, sits next to the code. *(Work in progress: the record commands work, the lifecycle skills do not exist yet.)*
- **With level:** the way-of-working rules your agent follows, loaded into every session and subagent: how it decides with you, reviews and splits work.

Needs macOS or Linux, and [uv](https://docs.astral.sh/uv/).

## The plugins

| Plugin | What it gives you | Start with | Repo |
|---|---|---|---|
| `caliper` | A repo's tooling for work with an AI agent: issues, a board, commits, releases and a Python gate. | `/caliper:init` | [workbench-agents/caliper](https://github.com/workbench-agents/caliper) |
| `blueprint` | A design-record system: what a system should do, and why, kept next to the code. | `/blueprint:init` | [workbench-agents/blueprint](https://github.com/workbench-agents/blueprint) |
| `level` | The way-of-working rules for an AI coding agent, kept apart from the tooling that runs them. | `/level:init` | [workbench-agents/level](https://github.com/workbench-agents/level) |

## How it works

- **It only lists.** Each plugin lives in a repo of its own, with its code, issues and releases.
- **Releases only.** A plugin installs from its repo's `release` branch, never from `main`.
- **Checked.** CI holds each entry against the plugin's own manifest on that branch.

## More

- Each plugin's README says what it does and how to start: [caliper](https://github.com/workbench-agents/caliper#readme), [Blueprint](https://github.com/workbench-agents/blueprint#readme), [level](https://github.com/workbench-agents/level#readme).
- This repo takes no issues. Report a problem or propose something in the plugin's own repo: [CONTRIBUTING.md](CONTRIBUTING.md).
- Report a vulnerability privately: [SECURITY.md](SECURITY.md).

## License

Apache-2.0.
