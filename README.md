# Write — Like Norman

An agent skill for writing reports, updates, emails, and technical explanations in a natural voice. Lead with what happened, use concrete language, and keep the evidence intact.

I use Copilot Fusion models when working with this skill.

## Install for GitHub Copilot

### Recommended: GitHub CLI

Install the skill for your user account so Copilot can use it across projects:

```sh
gh skill install microsoftnorman/write-like-norman write-like-norman --agent github-copilot --scope user
```

This requires GitHub CLI 2.90.0 or later. Check your version with `gh --version`.

### Copy it into your Copilot skills folder

To install it without `gh skill`, run:

```sh
mkdir -p ~/.copilot/skills/write-like-norman
curl -fsSL https://raw.githubusercontent.com/microsoftnorman/write-like-norman/main/skills/write-like-norman/SKILL.md \
  -o ~/.copilot/skills/write-like-norman/SKILL.md
```

The skill is now in `~/.copilot/skills/write-like-norman/`. To update it later, run the same commands again.

Try: “Use Write Like Norman to edit this update. Keep the facts, quotes, and open questions.”

Read the [skill instructions](skills/write-like-norman/SKILL.md) before installing.
