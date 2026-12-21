---
tool: "claude-code-expert-bounty"
build-system: "none"
upstream: "https://github.com/masriyan/claude-code-expert-bounty"
recipe: "upstream"
version: "git (2026-12-18)"
license: "Proprietary"
---

# Installing claude-code-expert-bounty

> Claude Code skill for structured bug bounty case management.

Source: kitploit directory; upstream [`masriyan/claude-code-expert-bounty`](https://github.com/masriyan/claude-code-expert-bounty).

## Personal skill (recommended)

```bash
git clone https://github.com/Masriyan/claude-code-expert-bounty.git
mkdir -p ~/.claude/skills
cp -R claude-code-expert-bounty/plugins/expert-bounty/skills/bountyexpert ~/.claude/skills/
```

Open a fresh Claude Code session and invoke with `/bountyexpert`. For project-only use, copy the folder into `.claude/skills/` in the project directory instead.

## Plugin marketplace

```
/plugin marketplace add Masriyan/claude-code-expert-bounty
/plugin install expert-bounty@expert-bounty-marketplace
/reload-plugins
```

Then invoke with `/expert-bounty:bountyexpert`.

## Not yet packaged

No distro packages this tool yet (checked 2026-12-21).

Backlinks: [[ai]] · [[claude-code-expert-bounty]]
