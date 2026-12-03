# hex-plugins

A marketplace of Claude Code plugins by hex.

## Installation

Add this marketplace to Claude Code:

```
/plugin marketplace add hex/claude-marketplace
```

Then browse and install plugins with:

```
/plugin install
```

## Available Plugins

| Plugin | Description |
|--------|-------------|
| [claude-council](https://github.com/hex/claude-council) | Ask several AI agents (Gemini, OpenAI, Grok, Perplexity, Kimi, OpenRouter, the codex/antigravity/grok/kimi/cursor CLIs, local ollama) the same question and see the answers in a streaming pane. Hand a coding task to a Codex specialist on its own branch (experimental) |
| [claude-image-generation](https://github.com/hex/claude-image-generation) | Generate and edit images using Google Gemini, OpenAI GPT Image, and xAI Grok Image APIs |
| [claude-tmux](https://github.com/hex/claude-tmux) | Connect to remote hosts via SSH in tmux panes with saved host management |
| [claude-taskmaster](https://github.com/hex/claude-taskmaster) | Completion guard that prevents premature stopping with TASKMASTER_DONE signal |
| [claude-crawl](https://github.com/hex/claude-crawl) | Web search, fetch, and crawl via Jina AI, Cloudflare Browser Rendering, and Firecrawl |
| [claude-release](https://github.com/hex/claude-release) | Project-agnostic /release slash command. Drives version bump, tests, docs review, release-notes draft, approval gate, commit/push, and GitHub release |
| [claude-errands](https://github.com/hex/claude-errands) | Hand a written brief to a live Codex session, get woken when its turn ends, and see how it ended. |
| [workhorses](https://github.com/hex/workhorses) | Run long jobs on your spare Macs. `wh` copies the git repository you are in to a workhorse, runs the command there and shows each run above the prompt |
| [claude-bloodhounds](https://github.com/hex/claude-bloodhounds) | Scans your Mac with read-only commands: macOS patch state, security settings, sharing services, open ports, apps and Homebrew packages. |
| [i-have-adhd](https://github.com/hex/i-have-adhd) | By [Ayoub Ghriss](https://github.com/ayghri), forked from [ayghri/i-have-adhd](https://github.com/ayghri/i-have-adhd) with local rule changes. Shapes output for a reader with ADHD: next action first, pending offers stated once, one-line replies to automated notices |

## Troubleshooting

### Install fails with `git@github.com: Permission denied (publickey)`

If `/plugin install` fails while cloning, with an SSH error like:

```
Failed to clone repository: ... git@github.com: Permission denied (publickey).
```

these plugins are published over HTTPS, so an SSH error means your git is
rewriting the HTTPS URL to SSH. Check for an `insteadOf` rule:

```
git config --get-regexp 'url\..*\.insteadof'
```

If it prints something like `url.git@github.com:.insteadof https://github.com/`,
either remove it:

```
git config --global --unset url.git@github.com:.insteadof
```

or make sure SSH access to GitHub works (`ssh -T git@github.com` succeeds, with
your key loaded in `ssh-agent`).

## License

MIT
