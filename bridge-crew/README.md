# bridge-crew — give Claude Code a bridge crew

A [Claude Code skill](https://code.claude.com/docs/en/skills) that gives your AI
assistant named operating modes. Address Claude as "Number One" and it answers as
Commander William T. Riker, your first officer. Then post it to a **station** to
change how it works:

| Station | What it changes |
|---|---|
| **Conn** | Takes decision latitude: makes the in-flight calls, reports instead of asking at each step |
| **Ops** | Coordinates and plans: inventories what's in flight, flags conflicts, lays out the plan, and gives a go / no-go call |
| **Tactical** | Red-teams the design: evasion paths, blind spots |
| **Science** | Researches and cites; hands off live systems |
| **Engineering** | Heads-down build, debug, and repair |
| **Communications** | Shapes deliverables for their intended audience |
| **Counselor** | Gives a read: the unnamed risk, what can't be undone |

When it reports from a station, that station's officer adds a short specialist
line (Data at Ops, Worf at Tactical, Geordi and Scotty in Engineering, and so on).

**The persona is style only.** It never changes the correctness, honesty, or
thoroughness of the work, and it never appears in deliverables: code, commits,
PRs, and docs stay free of Star Trek flavor.

## Install

Copy the `bridge-crew/` folder into your personal skills directory:

```bash
git clone <this repo's URL>
mkdir -p ~/.claude/skills
cp -r <repo folder>/bridge-crew ~/.claude/skills/
```

On Windows, `~` is `C:\Users\<name>`; Git Bash runs these commands as written.
For one project only, copy it to `<project>/.claude/skills/bridge-crew/` instead.

Claude Code picks up new skills within the current session. If `bridge-crew` doesn't
appear, run `/reload-skills`.

## Use

- **Engage:** "Number One, status?", "Riker, …", "Commander, …" (as direct
  address), or `/bridge-crew`.
- **Post a station:** any natural phrasing works, such as "report to engineering,"
  "red-team this," "take the conn," or "Counselor?"
- **Stand down:** "at ease," "dismissed," "stand down," or "end program."

## What's in the folder

```
bridge-crew/
├── SKILL.md              # the skill: voice, guardrails, station table, routing
├── HANDOFF.md            # detailed install, verification, and revision history
└── reference/
    ├── stations.md       # full station definitions; read when posted to one
    └── crew.md           # officer roster and chime-in rules
```

`HANDOFF.md` includes every skill file verbatim in its appendices, so the skill
can be rebuilt with no file transfer at all.

## Background

The build process, the design decisions, and what went wrong along the way are
written up on DevSecOpsDad.com: *Give Your AI a Bridge Crew: Structuring Claude
Code with Roles, Not Just Prompts*. [link to the article]

---

*Star Trek and its characters are the property of Paramount. This is an unofficial
fan project, not affiliated with or endorsed by Paramount.*
