# Lacudelph Skills

Agent Skills (and any future Claude extensions) for the [Lacudelph](https://lacudelph.com) MCP connector. Drop them into Claude alongside the connector to give Claude richer context on when and how to use the Lacudelph tools.

## Companion to the MCP server

- MCP endpoint: `https://mcp.lacudelph.com/mcp`
- Setup walkthrough: <https://lacudelph.com/docs/mcp>
- Privacy policy: <https://lacudelph.com/privacy>

The connector exposes eight tools (six read, two write) for working with cohort research interviews on Lacudelph. The Skill in this repo teaches Claude when to reach for each tool and how to compose them — e.g., "always start with `lacudelph_list_briefs` when the user is vague," "pull aggregates before transcripts," and "confirm intent explicitly before invoking write tools."

## Skills in this repo

| File | What it does |
|---|---|
| [`SKILL.md`](./SKILL.md) | Tells Claude how to use the Lacudelph MCP connector idiomatically — tool catalogue, when-to-use guidance, response-shaping notes, and the explicit safety boundary around write tools. |

## Using the Skill

Submit `SKILL.md` alongside the Lacudelph MCP connector in [Claude's Skill directory](https://claude.com/skills) (or pin it manually via `Customize → Skills → Add custom skill` in Claude.ai). Claude will load it the first time it considers using any of the `lacudelph_*` tools.

## Roadmap (not in this submission)

- **Claude Code plugin** — bundling `/lacudelph-brief <id>`, `/lacudelph-round <id>`, and a `lacudelph-analyst` agent that wraps the most common multi-tool workflows (compare two rounds, draft a follow-up brief from an aggregate). Will ship as a sibling repo (`lacudelph-claude-code-plugin`) when there's confirmed pull from Claude Code users.
- **Browser-surface integration** — Claude-in-Chrome or other surfaces that expose Lacudelph from inside a participant interview window. Speculative.

If either lands, this repo will link out to it. File an issue if you'd benefit from one of these and we'll prioritise.

## License

This repository contains documentation, not code. The contents are provided as-is under [CC0-1.0](./LICENSE) — you may copy, adapt, or re-purpose any of it without attribution. (The Lacudelph product itself is proprietary; see [lacudelph.com/privacy](https://lacudelph.com/privacy) for the product's data-use terms.)
