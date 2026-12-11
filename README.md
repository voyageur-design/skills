# Agent skills

[![skills.sh](https://skills.sh/b/voyageur-design/skills)](https://skills.sh/voyageur-design/skills)

Agent skills from [Voyageur Design](https://github.com/voyageur-design), for Claude Code, Codex, Cursor and other agents that read `SKILL.md`.

## Skills

| Skill | What it covers |
| --- | --- |
| [`payload-content-modeling`](skills/payload-content-modeling/SKILL.md) | Content modeling for Payload CMS 4 and other headless CMSes: content versus presentation, references versus embedding, reuse, taxonomies, the blocks field, Lexical rich-text blocks, how the model lands in the database, and admin components, dashboard widgets and custom views. |

## Install

```bash
npx skills add voyageur-design/skills --skill payload-content-modeling
```

Add `-g` to install it for all your projects. To see every skill in this repo:

```bash
npx skills add voyageur-design/skills --list
```

## Notes

`payload-content-modeling` was written against Payload `4.0.0-beta.13`. Payload 4 is in beta, so check its API notes against the version you have installed.

Its core principles and four of its references (separation of concerns, reference versus embedding, content reuse, taxonomy) are adapted from Sanity's [`content-modeling-best-practices`](https://github.com/sanity-io/agent-toolkit) skill, MIT-licensed © 2025 Sanity.

## License

[MIT](LICENSE)
