---
name: skills-git
description: >
  Install, update, list, and remove skills from remote git repositories.
  Cloned repos live in `skills-git/`; discovered skill files are registered
  into `.claude/skills/`.  Use when the user asks to install a skill from a
  git URL, pull updates, or manage git-based skills.
---

# Skills Git

This skill manages skills fetched from remote git repositories.

## Directory layout

```
skills-git/                  ← cloned repos (one folder per repo)
  <repo-name>/
    .claude/skills/*.md      ← skill files (convention A)
    skills/*.md              ← skill files (convention B)
    <skill-name>/SKILL.md    ← skill files (convention D)
    *.skill.md               ← skill files (convention C)
    README.md / ...
.claude/skills/
  skills-git.md              ← this skill
  <installed-skill>.md       ← registered skill copies
```

## Workflows

### 1. Install a skill from a git URL

**Trigger:** the user provides a git URL and asks to install it (e.g.,
"install skill from https://github.com/user/my-skills.git",
"git clone skill git@github.com:user/my-skills.git", etc.)

**Steps:**

1. **Parse the URL** — extract the repository name from the last path segment,
   stripping any trailing `.git`.  Example:
   `https://github.com/alice/vault-tools.git` → name = `vault-tools`.

2. **Clone or pull** — if `skills-git/<name>/` does **not** exist, clone:
   ```bash
   git clone <url> skills-git/<name>
   ```
   If it **already** exists, pull the latest:
   ```bash
   cd skills-git/<name> && git pull --ff-only
   ```

3. **Discover skill files** inside the cloned repo.  Look for `.md` files in
   these locations (in priority order):
   - `<repo>/.claude/skills/*.md`
   - `<repo>/skills/*.md`
   - `<repo>/*/SKILL.md` — skill name is the parent directory name
   - `<repo>/*.skill.md`
   - `<repo>/*.md` (only files that have YAML frontmatter with a `name` field)

   Skip `README.md`, `CHANGELOG.md`, `LICENSE.md`, `CONTRIBUTING.md`.

4. **Register each discovered skill** by copying it into `.claude/skills/`:
   ```bash
   cp skills-git/<name>/path/to/skill.md .claude/skills/<skill-name>.md
   ```
   - Preserve the original filename unless it conflicts with an existing skill.
   - If a conflict exists, prepend the repo name: `<repo>-<skill-name>.md`.

5. **Report** to the user what was installed and where.

### 2. Update installed git skills

**Trigger:** "update git skills", "pull skill updates", "sync skills", etc.

**Steps:**
1. Iterate every directory inside `skills-git/`.
2. In each, run `git pull --ff-only`.
3. Re-run step 3–4 from the **Install** workflow for each updated repo
   (copy/refresh skill files in `.claude/skills/`).
4. Report which repos were updated (or were already up to date).

### 3. List git-installed skills

**Trigger:** "list git skills", "show installed skills", etc.

**Steps:**
1. List directories in `skills-git/`.
2. For each, read its git remote URL (`git -C skills-git/<name> remote get-url origin`).
3. Show a summary table.

### 4. Remove a git-installed skill

**Trigger:** "remove skill <name>", "uninstall git skill <name>".

**Steps:**
1. Remove the corresponding directory from `skills-git/`.
2. Remove the corresponding `.md` files from `.claude/skills/` that were
   registered from that repo.
3. Report what was removed.

## Repo naming convention for skill authors

A git repo intended to be installed via this skill should follow one of these
structures:

```
# Convention A (recommended — matches .claude layout)
my-skills/
└── .claude/
    └── skills/
        ├── my-tool.md
        └── another-tool.md

# Convention B (flat skills folder)
my-skills/
└── skills/
    ├── my-tool.md
    └── another-tool.md

# Convention C (suffixed files)
my-skills/
├── my-tool.skill.md
└── another-tool.skill.md

# Convention D (subdirectory per skill — observed in real repos)
my-skills/
├── excalidraw-diagram/
│   └── SKILL.md
├── mermaid-visualizer/
│   └── SKILL.md
└── obsidian-canvas-creator/
    └── SKILL.md
```

Each `.md` skill file must have YAML frontmatter with at least a `name` field:
```yaml
---
name: my-tool
description: What this skill does
---
```

## Safety rules

- Never `git clone` into a path that already has uncommitted changes — warn
  the user first.
- Never remove or overwrite `.claude/skills/skills-git.md` (this skill itself).
- Always use `--ff-only` for pulls to avoid merge conflicts in managed repos.
- Use **relative** paths (`skills-git/…`, `.claude/skills/…`) — never
  absolute paths.
