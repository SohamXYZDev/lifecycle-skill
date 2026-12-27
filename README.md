# lifecycle-skill

An Agent Skill that turns coding agents into a continuous, high-EV execution loop for developers, indie builders, and operators — without letting them spam people, trip platform bans, or silently submit broken forms.

Built and open-sourced by [Soham Mitra (`SohamXYZ`)](https://www.sohamxyz.com).

## What it does

Most autonomous agent prompts fail in one of two ways: they stop every two steps asking "what would you like me to do next?", or they run unchecked and embarrass you with an unreviewed post, a wrong form field, or a banned Reddit account.

`lifecycle` splits the difference cleanly:

- **Continuous work loop:** Keeps moving through safe, high-EV work (bug fixes, telemetry cleanup, SEO audits, lead research, grant pre-staging, open-source PRs) without idle stalling.
- **Structured approval gates:** Requires a prompt showing the exact title, recipient, body, or form fields before any outbound DM, email, public post, grant submission, or spend.
- **CAPTCHA & login escalation:** Never tries to bypass bot checks and never silently drops the task — pauses, points to the exact tab, and resumes after you clear it.
- **Anti-ban discipline:** Checks subreddit/community rules, posting windows, flair requirements, and rate limits before drafting.
- **Ground-truth reporting:** Separates real browser traffic and conversions from scrapers, spoofed user-agents, and your own IP.

## Install

### Using `skills` CLI (Claude Code, Cursor, Codex, Antigravity, etc.)
```bash
npx skills add SohamXYZDev/lifecycle-skill
```

### Claude Code (manual)
```bash
git clone https://github.com/SohamXYZDev/lifecycle-skill.git ~/.claude/skills/lifecycle
```

### Antigravity
```bash
git clone https://github.com/SohamXYZDev/lifecycle-skill.git ~/.gemini/config/skills/lifecycle
```

### Cursor / Codex / Other Agents
Copy `SKILL.md` into your agent's skills directory, or clone this repo there so updates stay a `git pull` away.

## Usage

Invoke `/lifecycle` (or reference `SKILL.md`) when you want an agent to work across a product or portfolio autonomously while keeping you as the final approval gate on anything public or irreversible.

## Works great with

- [oss-contributor-skill](https://github.com/SohamXYZDev/oss-contributor-skill) — strict pre-flight vetting workflow for open-source PRs via `gh` CLI (collision checks, policy vetting, surgical diffs, and PR template integrity).

## License

MIT — see [LICENSE](LICENSE).
