# GruCloud Agent Skills

Reusable agent skills for Antigravity, Claude Code, Codex, Cursor, and any tool supporting the [Agent Skills](https://skills.sh/) standard (`.agents/skills`).

## Skills

- [`rubico`](./skills/rubico/SKILL.md) — Write and review JavaScript built with [Rubico](https://rubico.land/) pipelines (`pipe`, `all`, `assign`, `switchCase`, `tryCatch`, `map`, `filter`, `rubico/x`).

## Install

```bash
npx skills add grucloud/skills
```

Or clone and symlink directly into your global skills directory:

```bash
git clone https://github.com/grucloud/skills.git ~/skills
ln -s ~/skills/skills/rubico ~/.agents/skills/rubico
ln -s ~/skills/skills/rubico ~/.claude/skills/rubico
```

## License

MIT
