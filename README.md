<p align="center"><img src="assets/banner.svg" alt="workbench: a workbench drawn as a blueprint, with a caliper and two squares on it" width="280"></p>

# workbench

**A workbench for AI coding agents: tooling that makes them ship like an engineer.**

<div align="center">

[![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/workbench-agents/workbench/badge)](https://scorecard.dev/viewer/?uri=github.com/workbench-agents/workbench) ![macOS](https://img.shields.io/badge/macOS-supported-success?logo=apple) ![Linux](https://img.shields.io/badge/Linux-supported-success?logo=linux)<br>
[![License](https://img.shields.io/github/license/workbench-agents/workbench)](LICENSE) [![Buy Me a Coffee](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-support-FFDD00?logo=buymeacoffee&logoColor=black)](https://buymeacoffee.com/dimalurie)

</div>

Three plugins for [Claude Code](https://code.claude.com/docs/en/overview), installed from here. Use one, or all of them.

| Plugin | What it does |
|---|---|
| [**caliper**](https://github.com/workbench-agents/caliper#readme) | Takes each change from an issue to a reviewed PR and a release. For Python projects on GitHub. |
| [**Blueprint**](https://github.com/workbench-agents/blueprint#readme) | Keeps your design decisions, and the reasons for them, next to the code. *Work in progress, not ready for real work: you can try recording decisions and linking them to code.* |
| [**level**](https://github.com/workbench-agents/level#readme) | Sets how the agent works with you: when it decides, when it asks, and how its work is reviewed. |

## Try it

1. **Add the marketplace.** Paste into Claude Code:

   ```
   /plugin marketplace add workbench-agents/workbench
   ```

2. **Install a plugin.** For example, caliper:

   ```
   /plugin install caliper@workbench
   ```

3. **Set up your repo.** Open it in Claude Code and run `/caliper:init`. It walks you through every step.

For the others, put `blueprint` or `level` in place of `caliper`.

Needs macOS or Linux, [uv](https://docs.astral.sh/uv/) and git; caliper also needs the GitHub CLI.

## More

- This repo only lists the plugins. Each has a repo of its own, and installs from its latest release.
- Report a problem or propose something in the plugin's own repo: [CONTRIBUTING.md](CONTRIBUTING.md). Report a vulnerability privately: [SECURITY.md](SECURITY.md).

## License

Apache-2.0.
