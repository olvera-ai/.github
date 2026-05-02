# Olvera AI

> Open-core Chief-of-Staff for engineering teams. The single pane through which managers and ICs see what to unblock, what's escalating, and what their team is stuck on — synthesised from JIRA, email, chat, and beyond.

**Status:** pre-alpha. Building in public.

## What we're building

An opinionated cross-source task tracker that morphs commitments and bugs from email + chat into the same canonical work item as your JIRA tickets — with default-deny privacy, sensitivity-first triage, and a hard cap on noise.

The first feature ships against JIRA + Gmail + Google Chat. The plugin contract is open from day one so the marketplace can grow.

## Architecture in three lines

- **Backend:** Python 3.13 + FastAPI + LangGraph + Mem0 + Postgres (RLS + pgvector)
- **Surfaces:** Next.js 16 PWA (web) + Expo React Native (tablet + mobile)
- **Distribution:** self-host via Docker Compose, or managed cloud (coming Phase 2)

## Repository map

| Repo | What it is |
|---|---|
| [olvera-api](https://github.com/olvera-ai/olvera-api) | The brain — API, triage pipeline, agent layer, privacy/visibility |
| [olvera-web](https://github.com/olvera-ai/olvera-web) | Next.js PWA |
| [olvera-plugin-spec](https://github.com/olvera-ai/olvera-plugin-spec) | The plugin contract (Pydantic + JSON schemas, conformance suite) |
| [olvera-deploy](https://github.com/olvera-ai/olvera-deploy) | Self-host distribution (Docker Compose, soon Helm) |
| [olvera-docs](https://github.com/olvera-ai/olvera-docs) | Public docs site → [docs.olvera.ai](https://docs.olvera.ai) |

## Get involved

- **Read** the [docs](https://docs.olvera.ai) (placeholder until Milestone 1 lands)
- **Try** the self-host quickstart in [olvera-deploy](https://github.com/olvera-ai/olvera-deploy)
- **Build** a plugin against [olvera-plugin-spec](https://github.com/olvera-ai/olvera-plugin-spec) (third-party publishing opens Phase 2)
- **Report** bugs via the issue templates on the relevant repo
- **Disclose** security issues responsibly per [SECURITY.md](https://github.com/olvera-ai/.github/blob/main/SECURITY.md)

## License

Open core under Apache-2.0. Commercial enterprise features (advanced SSO tier, audit retention tiers, expert-tier policy editor) ship from separate private repos under a commercial licence.
