# Packlet Agent Skills

[English](README.md) | [简体中文](README.zh-CN.md)

Official Agent Skills for submitting local Agent Skills to Jinnang through Packlet.

## Available Skills

| Skill | Purpose |
| --- | --- |
| [`packlet-publisher`](skills/packlet-publisher/SKILL.md) | Create or update a Jinnang review draft from 1–20 local Agent Skills. |

## Install

Install the Publisher Skill with the standard Agent Skills installer:

```bash
npx skills add packlet-ai/skills@packlet-publisher -g -y
```

The installed Skill calls the latest `@packlet-ai/cli` release through `npx`. It does not contain a copy of the CLI.

## Publishing workflow

A coding Agent uses the Publisher Skill to:

1. Select the exact `SKILL.md` paths for 1–20 Skills.
2. Read the Proposal schema from the installed CLI release.
3. Package only the selected Skill directory subtrees as a local bundle.
4. Ask the creator to approve a Workspace-bound device authorization request.
5. Create a new Jinnang review draft or replace an existing update draft.
6. Return the ordinary Jinnang review URL.

The Publisher Skill and CLI cannot publish a Pouch. The creator publishes the Pouch from the Jinnang review page.

## Security boundaries

- Publisher Sessions carry draft-only permissions and remain outside the project and installed Skill directories.
- The CLI excludes Git metadata and rejects symbolic links, path escapes, archive limit violations, and high-confidence credentials.
- Jinnang validates the uploaded bundle again before it creates a draft.
- The CLI writes structured results to stdout and never prints Publisher Session tokens.

Review the selected files before submitting a draft. A local bundle contains the complete selected Skill subtrees, including supporting scripts, references, and assets.

## Requirements

- Node.js 20 or newer
- An Agent environment that supports Agent Skills
- A Jinnang account with permission to manage the target Workspace

## Repository layout

```text
skills/
└── packlet-publisher/
    ├── SKILL.md
    └── agents/
        └── openai.yaml
```

## Support

Report installation or workflow problems through [GitHub Issues](https://github.com/packlet-ai/skills/issues).

## License

[MIT](LICENSE)
