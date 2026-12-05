# High-Standard-Operator-Skill

A Claude skill that sets a working standard for any project or session. It keeps project context from getting lost, keeps token use low, and holds code, security, performance and design to a high bar.

The skill is one file: [`SKILL.md`](SKILL.md).

## The eight areas

1. **Context first** — read and maintain `claude_context.md`; write a handoff before stopping.
2. **Self-updating instructions** — lasting preferences go into project instructions immediately.
3. **Usage and speed** — cheapest fitting model, no wasted re-reads or scope.
4. **Code standard** — simple, tested, verified, honestly reported.
5. **Security** — input, auth, secrets, supply chain, regulated-domain basics.
6. **Performance** — measure first; avoid N+1, unbounded and blocking paths.
7. **Design** — follow the design system, accessibility, RTL, no generic AI look.
8. **Delivery** — outcome first, confirm before irreversible actions.

Short notes on each area are in [`docs/`](docs/).

## Install

**Claude Code, all projects**

```sh
mkdir -p ~/.claude/skills/high-standard-operator
curl -fsSL https://raw.githubusercontent.com/Wasfi-abutaleb/High-Standard-Operator-Skill/main/SKILL.md \
  -o ~/.claude/skills/high-standard-operator/SKILL.md
```

**Claude Code, one project**: put the file at `.claude/skills/high-standard-operator/SKILL.md` in the repo.

**claude.ai**: zip the folder containing `SKILL.md` and upload it under Settings, Capabilities, Skills.

## Customize

Edit `SKILL.md` directly. Keep the `name` and `description` frontmatter; the description decides when the skill loads. Typical changes: name your own model tiers in section 3, add your design system in section 7, or add regulated-domain rules in section 5.

## License

MIT. See [LICENSE](LICENSE).
