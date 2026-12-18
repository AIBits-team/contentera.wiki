# Roadmap

Contentera is pre-alpha. The core works end to end and you can run it locally, but the API is not
stable, nothing is hardened for production and there are no releases. This page is the public
summary of where the project stands; it is updated as work lands.

## Phases

| Phase | What it delivers | Exit gate | State |
| ----- | ---------------- | --------- | ----- |
| 0 Foundations | Repository, tooling and CI, the schema registry, transactional DDL for typed tables | A collection created on one node is live on a second node in under a second | Done |
| 1 Core MVP | Typed collections and items, the filter language, the single enforcement point, REST, authentication, roles and permissions, the admin | Install to a working API in 15 minutes, and the permission matrix tests pass | In progress: every item of the scope is built. The 15-minute gate still waits for an independent timed trial, and there are no release artifacts |
| 2 Mesh API and Flex | GraphQL and SOAP adapters, the cross-protocol conformance suite, the Flex attribute store, typed relations, hybrid collections | The three protocols agree on a conformance suite | Met. Relations to flex collections and one-to-one relations are still open |
| 2.5 Agent foundations | Agents with autonomy levels, the MCP server, the capability framework, change sets with undo, the eval harness | An agent adds a collection over MCP, a person approves, and undo restores the schema | Met. The eval runner and the runs against a live model are still open |
| 3 Content, publishing, AI panel | Content workflow and content versions, omnichannel publishing, change-set review and the agent panel, the chaos harness | A chaos test passes, a post is published to three platforms, and a non-developer adds a field through the agent panel | Built and automated against local servers. Not yet run against the real platforms or a live model |
| 4 Ecosystem and 1.0 | WebAssembly plugins, more SDKs, split deployment, hardening, the 1.0 release | A third-party plugin runs, a load test passes, a security audit is completed | Started: the plugin host and the plugin SDK are on `main`. The load target and the audit are not defined yet |

## What is built

- **Runtime content models.** Collections are typed (a PostgreSQL table), flex (attributes in the
  Flex database) or hybrid, with each field of a hybrid collection choosing its store. Schema
  changes are transactional, classified as instant, rewrite or destructive, and previewable with
  `dry_run`. A flex collection can be promoted to typed and a hybrid field moved into the table.
- **Relations.** `many_to_one` and `many_to_many` between typed collections, with inverses, delete
  rules, `expand`, nested paths, dotted field selection and filters across relations, under the
  caller's own permissions on every related row.
- **Three protocols, one enforcement point.** REST, GraphQL and SOAP share the permission engine,
  and a conformance suite replays every scenario through all three and compares the outcomes.
- **Authentication and permissions.** Email and password with rotating refresh tokens, API tokens,
  login throttling, roles, per-collection permissions with field allow-lists, row filters,
  validation and presets, and a Public role for anonymous access.
- **Content workflow.** Opt-in draft, published and archived states, scheduled publish and
  unpublish, a `publish` permission, and content versions of published items.
- **Agents.** An MCP server at `/mcp`, a capability framework with toolsets, agents with their own
  tokens, autonomy levels and daily budgets, and change sets that are reviewed, approved, rejected
  or undone. An eval harness holds the scenarios and the checks that run without a model.
- **Admin UI.** A Svelte 5 single-page app with a User portal for everyday work and a Developer
  portal for building and operating, plus a mock mode that needs no server.
- **Omnichannel publishing.** One approved, scheduled post to Telegram, a Facebook Page and
  Mastodon, plus custom HTTP channels, with encrypted credentials, rate limits and retries that do
  not duplicate. Proven against local servers that implement each platform's API.
- **WebAssembly plugins.** A plugin host and a CLI that scaffolds, builds, tests and packs a plugin
  into an install proposal for an administrator to approve.
- **Resilience.** A chaos harness that runs three server nodes against PostgreSQL under fault
  injection and checks that no acknowledged write is lost.
- **Idempotency keys** on writes, so a retried write is applied once.

## What is open

- Relations to a flex collection and one-to-one relations.
- Promotion from typed back to flex, and online promotion of very large collections.
- Change sets on hybrid collections and on versioned flex collections; agent writes on flex and
  hybrid collections.
- Relation traversal in SOAP.
- The eval runner, and runs of the agent panel and the eval harness against a live model.
- The manual run of omnichannel publishing against the real platforms.
- Service roles beyond the `mcp` role; NATS and Valkey are part of the design but unused.
- Schema-declared indexes, file storage, release artifacts, a load target and a security audit.

## Following the work

- The [repository](https://github.com/AIBits-team/contentera) holds the code, the issues and the
  pull requests.
- The rest of this wiki documents the admin, the crates, the plugin SDK, the SDK, the conformance
  suite, the load harness and the eval harness.
