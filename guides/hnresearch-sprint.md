---
layout: default
title: hn-research Sprint Guide
description: How to pick up and work on ax-ray and ax-registry issues, the hn-research MCP security and adoption projects, at the PyData St. Louis holiday coding session.
permalink: /guides/hnresearch-sprint/
---

<section class="hero">
  <p class="eyebrow">Contribution guide</p>
  <h1>hn-research Sprint: ax-ray &amp; ax-registry</h1>
  <p class="lede">A starting point for the <a href="/meetups/acm-ieee-pydata-holiday-open-source-coding-session/">December 19 holiday open-source coding session</a>.</p>
</section>

<section class="meetups-section event-detail-copy" markdown="1">

## Start here

The [hn-research](https://github.com/hn-research) organization has two related TypeScript projects about **MCP servers**, the tools that AI agents such as Claude, Cursor and Cline connect to:

- **[ax-ray](https://github.com/hn-research/axray)** is a command-line tool (`npx ax-ray`). It finds the MCP servers and agent clients configured on your machine and inspects them read-only. Then it reports what your agents can actually do: secrets in config, risky tool descriptions, broad permissions, and unpinned packages.
- **[ax-registry](https://github.com/hn-research/axregistry)** is a Next.js site, live at [axregistry.com](https://axregistry.com). It measures which MCP servers the ecosystem actually runs, based on public repositories that configure them.

Both repos have issues curated for this sprint under the **`hackathon`** label. Each repo also has a "Hackathon: start here" issue. Read it first: [ax-ray #7](https://github.com/hn-research/axray/issues/7) and [ax-registry #8](https://github.com/hn-research/axregistry/issues/8). Then read that repo's `CONTRIBUTING.md`.

**Which repo should I pick?** If you want something running in five minutes with no accounts, choose **ax-ray**. If you like web apps, data pipelines or Postgres, choose **ax-registry**, and budget 30–60 minutes for setup.

## Set up

You need **Node 20+** and a GitHub account. Fork the repo first, then clone your fork.

**ax-ray** needs no database, tokens or local agent config:

```sh
npm install
npm run dev -- --demo     # scan a built-in synthetic setup
npm test                  # node:test via tsx
npm run lint              # tsc --noEmit
npm run build
```

**ax-registry** needs a free [Neon](https://neon.tech) Postgres database. The app uses Neon's HTTP driver, so a plain local Postgres does not work yet.

```sh
npm install
# create .env.local and .env with the same DATABASE_URL in both
npm run db:push
npm run dev
SEED_LIMIT=50 npm run seed   # load a small data set
```

The crawl step also needs `GITHUB_TOKEN`, a personal token with no scopes. **You can skip the database entirely** for issues that only touch `src/lib/`, such as config parsing and tests. Before asking for review, run `npm run typecheck`, `npm run lint` and `npm run build`.

## Pick an issue

Browse the open issues labeled `hackathon` in [ax-ray](https://github.com/hn-research/axray/issues?q=is%3Aissue+is%3Aopen+label%3Ahackathon) and in [ax-registry](https://github.com/hn-research/axregistry/issues?q=is%3Aissue+is%3Aopen+label%3Ahackathon). Each one has a difficulty label. Issues labeled `agent-security` build toward the larger goal: knowing which tools an agent can reach, what each tool can do, and when that changes.

**Starter issues: good first PRs**

- ax-ray [#10](https://github.com/hn-research/axray/issues/10): include the tool inventory in `--json` output
- ax-ray [#13](https://github.com/hn-research/axray/issues/13): add client adapters for Windsurf and Gemini CLI
- ax-ray [#14](https://github.com/hn-research/axray/issues/14): scan CLAUDE.md, AGENTS.md and agent command files for prompt-injection patterns
- ax-registry [#9](https://github.com/hn-research/axregistry/issues/9): add a unit test suite and CI for the core library (no database needed)
- ax-registry [#11](https://github.com/hn-research/axregistry/issues/11): parse more MCP client config formats

**Intermediate issues**

- ax-ray [#3](https://github.com/hn-research/axray/issues/3): `--output sarif` for CI and code scanning
- ax-ray [#4](https://github.com/hn-research/axray/issues/4): fix POSIX path assumptions for Windows paths
- ax-ray [#8](https://github.com/hn-research/axray/issues/8): classify each tool's consequence from MCP tool annotations
- ax-ray [#11](https://github.com/hn-research/axray/issues/11): least-privilege suggestions
- ax-ray [#12](https://github.com/hn-research/axray/issues/12): stable server identity across clients
- ax-ray [#15](https://github.com/hn-research/axray/issues/15): supply-chain checks for Python (uvx/pipx) and Docker launches
- ax-registry [#10](https://github.com/hn-research/axregistry/issues/10): local development without Neon or a GitHub token
- ax-registry [#12](https://github.com/hn-research/axregistry/issues/12): show what each scanned server lets an agent do
- ax-registry [#13](https://github.com/hn-research/axregistry/issues/13): compute the community band and show it on badges
- ax-registry [#15](https://github.com/hn-research/axregistry/issues/15): let server owners declare intended scopes

**Advanced issues**

- ax-ray [#9](https://github.com/hn-research/axray/issues/9): agent surface fingerprint and `--baseline` drift detection
- ax-registry [#14](https://github.com/hn-research/axregistry/issues/14): accept signed contributions from ax-ray

## How to work an issue

1. **Read the whole issue and its comments** before you start. Check whether another team has already claimed it.
2. **Claim it.** Comment "taking this with &lt;team&gt;". Only one team works on each issue. If two teams want the same one, split it, for example one adapter each in ax-ray #13.
3. **Open a draft PR early** that links the issue (`Fixes #N`). Small PRs get reviewed faster than big ones.
4. **Follow the recipe in CONTRIBUTING.md.**
   - In ax-ray, a new client adapter starts with a row in `src/discovery/path-map.ts`. A new check is a single file under `src/checks/<group>/` that you then register in that group's `index.ts`.
   - In ax-registry, new data sources go under `src/lib/sources/` and new config formats go in `src/lib/mcp-config.ts`.
5. **Add tests.** Every change needs tests, and CI runs lint, tests and build.
6. **Mark the PR ready** once all checks pass locally, and describe how you verified the change.

## Rules that apply to every PR

- **Trust language.** Findings describe what was *observed*, *measured* or *attested by N signals*. Never describe a server as "safe", "verified" or "trusted".
- **Privacy.** Never store, log or send secrets, env values, file paths or user identity. ax-ray reads named config files only and never calls `tools/call`.
- **Discuss first.** Raise changes to the scoring formula (`src/engine/scoring.ts` in ax-ray) or the trust-language rules in the issue before you write code.
- **Security reports** go through each repo's `SECURITY.md`, not a public issue.
- **Commit with the email on your GitHub account** so you get contributor credit. ax-ray asks for one-line commit subjects.

## Found something new?

If you hit a bug or a missing feature while working, search the existing issues first. If nothing matches, open one using the repo's issue template. Include what you ran, what you expected, and what happened.

## Before you leave

Share a short summary with your working group, with links to your issue and PR. Push your branch even if the work isn't finished. If you can't continue after the session, say so on the issue so another team can pick it up. A draft PR with a clear description and tests counts as a contribution.

</section>
