# The Amplified Engineer

The Amplified Engineer builds a pragmatic toolset for software engineers that uses coding agents. Our main project is Playbook, a toolkit for Claude Code. It adds skills, slash commands and subagents for planning, review and memory, plus a small `playbook` binary that runs safety guards and hooks.

## Repos

| Repo | What it does |
|---|---|
| [playbook](https://github.com/amplifiedengineer/playbook) | The Claude Code plugin, the `playbook` binary and the docs. |
| [aetop](https://github.com/amplifiedengineer/aetop) | AE Agent Budget Dashboard: a terminal dashboard of Claude Code and Codex token use, cost and plan limits. It replaces `pbtop`. |
| [marketplace](https://github.com/amplifiedengineer/marketplace) | The Claude Code plugin marketplace that lists the playbook plugin. |
| [homebrew-tap](https://github.com/amplifiedengineer/homebrew-tap) | Homebrew formulas for `playbook` and `aetop`. |
| [nix](https://github.com/amplifiedengineer/nix) | Nix flake for `playbook` and `aetop`. |

## Install Playbook

Homebrew:

```sh
brew install amplifiedengineer/tap/playbook
playbook setup
```

Install script, if you have no Homebrew:

```sh
curl -fsSL https://raw.githubusercontent.com/amplifiedengineer/playbook/main/install.sh | bash
```

Nix:

```sh
nix profile install github:amplifiedengineer/nix#playbook
```

Claude Code plugin only, with no binary or hooks:

```sh
claude plugin marketplace add amplifiedengineer/marketplace
claude plugin install playbook@amplifiedengineer
```

Read the [playbook README](https://github.com/amplifiedengineer/playbook#readme) and the [docs](https://github.com/amplifiedengineer/playbook/blob/main/docs/README.md) to get started.

## Community

Read the [contributing guide](https://github.com/amplifiedengineer/.github/blob/main/CONTRIBUTING.md), the [security policy](https://github.com/amplifiedengineer/.github/blob/main/SECURITY.md) and the [support page](https://github.com/amplifiedengineer/.github/blob/main/SUPPORT.md).
