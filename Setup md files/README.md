# Claude Code setup — Claude as your thought partner (Fable 5 workflow)

These files don't describe the workflow to *you* — they instruct *Claude* to
run it by default: interviewing you before specs, proposing directions with
mockups, driving work with /goal + workflows, and reporting deviations. Once
installed, you shouldn't need the magic prompts from the video; Claude is told
to behave that way unprompted.

## Where each file goes

| File                                  | Destination                                  | Loads when           |
|---------------------------------------|----------------------------------------------|----------------------|
| `CLAUDE.md`                           | project repo root                            | every session, full  |
| `global/CLAUDE.md`                    | `~/.claude/CLAUDE.md`                         | every session, full  |
| `memory/MEMORY.md`                    | auto memory dir (see note below)             | session start (~200 lines) |
| `memory/user.md`, `project.md`, `reference.md` | same auto memory dir                | on demand            |
| `.claude/skills/thought-partner/SKILL.md` | project `.claude/skills/`                | on demand            |

## Install

```bash
# from your project root
cp CLAUDE.md ./CLAUDE.md
mkdir -p .claude/skills/thought-partner
cp .claude/skills/thought-partner/SKILL.md .claude/skills/thought-partner/

# personal global file
cp global/CLAUDE.md ~/.claude/CLAUDE.md
```

### Seeding the memory files

Auto memory normally lives at `~/.claude/projects/<project>/memory/`, but you
can't pick that `<project>` folder name yourself — Claude Code derives it from
the git repository. The clean way to seed it deterministically is to point auto
memory at a folder you control via `autoMemoryDirectory` in
`.claude/settings.json`:

```json
{
  "autoMemoryDirectory": "~/my-project-memory"
}
```

Then drop the files in that folder:

```bash
mkdir -p ~/my-project-memory
cp memory/*.md ~/my-project-memory/
```

(The value must be an absolute path or start with `~/`, and a project-scoped
setting only takes effect after you accept the workspace trust dialog.)

One caveat: auto memory is a system Claude writes to *itself* as it learns.
These files are a starting seed, not a fixed config — Claude may rewrite or
reorganize them. For rules you want to hold firm every session, the project
`CLAUDE.md` (or `.claude/rules/`) is the more reliable home; keep auto memory
for things Claude should discover and accumulate.

### Versions

- `/goal` requires Claude Code v2.1.139 or later.
- Auto memory requires v2.1.59 or later. Check with `claude --version`.

Then run `/memory` in Claude Code to confirm the CLAUDE.md and memory files are
picked up, and fill in the `<!-- -->` placeholders in CLAUDE.md with your real
conventions. (Those HTML comments are stripped before the file enters Claude's
context, so they cost no tokens and act purely as notes to you.)

Tip: instead of hand-writing the project CLAUDE.md, you can run `/init` and let
Claude Code scaffold one from your codebase, then paste in the workflow sections
above.
