# Skill Template

Clean GitHub template for publishing one skill that can be read by Codex and Claude Code.

## Structure

```text
skills/your-skill-name/
├── SKILL.md
└── agents/
    └── openai.yaml
```

## Use

1. Rename `skills/your-skill-name` to your real skill name.
2. Update `name` and `description` in `SKILL.md`.
3. Write your skill instructions in `SKILL.md`.
4. Update `agents/openai.yaml` for Codex UI metadata.
5. Push this repository to GitHub.

GitHub skill URL:

```text
https://github.com/<owner>/<repo>/tree/main/skills/<your-skill-name>
```
