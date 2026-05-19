---
name: lacudelph
description: Tools for working with cohort research interviews on Lacudelph — list briefs, fetch transcripts, summarise round aggregates, publish briefs, and create new cohort rounds. Use whenever the user wants to analyse, compare, or act on user-research data they've collected through Lacudelph.
---

# Lacudelph

Lacudelph is an adaptive interview platform. Hosts (researchers, PMs, customer-success leads) design a **brief** — an interview template with objectives, persona, session shape, and a meta-noticing layer — and send a single link to N participants. Each participant gets a 12-minute conversational interview where an AI conductor adapts to their answers in real time. The platform surfaces cross-turn patterns and live findings as interviews run.

A **round** is a cohort of interviews against the same brief. Rounds produce a cross-cohort aggregate (themes, where the cohort agrees vs splits, routing recommendations) plus optional follow-up question suggestions and a self-evaluation from the conductor.

## When to use this connector

- The user asks about briefs, rounds, interviews, transcripts, or takeaways from their Lacudelph workspace.
- The user wants you to synthesise across N transcripts they collected.
- The user wants to publish a finished brief or kick off a new cohort.
- The user wants to compare two rounds (e.g., quarter-over-quarter).

## Tool surface

**Read-only (always available):**

| Tool | Use it to |
|---|---|
| `lacudelph_list_briefs` | Show what briefs exist; orient before deeper queries. Filter by status (`draft` / `active` / `archived`). |
| `lacudelph_get_brief` | Fetch a single brief with its full Template JSON (objectives, persona, takeaway shape). |
| `lacudelph_list_rounds` | List cohort rounds; filter by brief or status. Identifies which rounds have an aggregate. |
| `lacudelph_get_round_aggregate` | Cross-cohort synthesis JSON for a round, plus follow-up questions and the conductor's self-evaluation. Returns null fields if the aggregate hasn't run yet. |
| `lacudelph_list_interviews` | List participant interviews; filter by brief / round / status. Excludes turn-by-turn transcripts (lighter payload). |
| `lacudelph_get_interview_transcript` | Full turn-by-turn transcript for one interview, plus the final takeaway markdown and latest extraction state. Use for deep analysis of a single conversation. |

**Write (Pro tier — gated):**

| Tool | Use it to |
|---|---|
| `lacudelph_set_brief_status` | Publish / archive / unpublish a brief. Refuses to publish a brief with no template. |
| `lacudelph_create_round` | Create an empty round under a brief. Does NOT send invites or start interviews — only the shell. |

## How to be useful

1. **Always start with `lacudelph_list_briefs`** when the user is vague about what they want to look at. Don't guess brief IDs.
2. **Pull aggregates before transcripts.** `lacudelph_get_round_aggregate` already contains the cross-cohort synthesis the conductor surfaced; only drop into individual `lacudelph_get_interview_transcript` calls when the user wants to verify a specific quote or read a single conversation in detail.
3. **When summarising a round**, structure your response around what the aggregate already shows: themes, agreement / split patterns, and routing recommendations. The aggregate is the canonical view; transcripts are evidence to cite.
4. **Be careful with write tools.** `lacudelph_set_brief_status` and `lacudelph_create_round` mutate the user's workspace. Confirm intent explicitly before invoking, especially for "active" status changes (which expose the brief to participants).
5. **Tier errors are real.** `lacudelph_create_round` returns `rounds_require_pro` on free / solo tiers. Surface the error verbatim; don't apologise — the user can upgrade at `/org/billing`.
6. **No PII in your output unless it's already in the transcript.** Participant email + identity are not in the data we return; transcripts may contain personal content the participant volunteered. Treat it as sensitive.

## Boundaries

- The connector cannot send invites, start new interviews, or accept participant responses — those flow through the Lacudelph web app.
- It cannot create new brief templates from scratch (use the in-app design conversation).
- All access is scoped by the OAuth grant — Claude only sees the org the user authorised.
