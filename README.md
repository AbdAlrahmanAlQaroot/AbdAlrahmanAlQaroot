# Abd Alrahman Qaroot

Kotlin/JVM and Go engineer. I work on AI agents, MCP, guardrails, Gulf e-invoicing and PII.

## At work: Ninja

Backend engineer at [Ninja](https://ananinja.com), a Saudi on-demand delivery company. My biggest projects there:

- **Store CCTV platform:** a recording and live-streaming platform for 1,000+ cameras across dozens of stores, with live view, playback, a cloud archive and health alerts in the internal portal. Migrated the whole estate in a day with 6x less CPU and 19x less memory on the same hardware.
- **AI customer-support agent in production:** I own the LLM agent that answers real customers in chat, end to end: tool use and guardrails, prompt and guidance changes, daily review of live conversations, and its release pipeline. Built with agentic development: coding agents plan, implement and verify the work under my own rules and review gates.
- **Order Care agent in production:** a Go service that profiles every order from placement, flags delays and picking problems early, and reads support cases with an LLM so the care team can act sooner.
- **Audit-log anomaly detection:** an ML pipeline over 20M+ daily audit events with per-user baselines (LSTM and Isolation Forest), LLM triage, and a deterministic weekly report with reviewer sign-off.
- **IT platform service, built from zero:** Terraform, Kubernetes and GitHub Actions, then its release train: about 200 feature PRs in under 6 months.
- **Multi-factor authentication** for internal apps: face biometrics plus SMS and email OTP, driven by a configurable rule engine.
- **Governed access approval:** requests, ordered e-signature approvals, versioned PDF records and automatic role provisioning.
- **Network observability** for stores: diagnostics, a live dashboard and device discovery.

About 1,200 PRs across 40+ repos since 2025, and I ship my own releases to production.

## Merged upstream

[jawata-mcp](https://github.com/haraldwegner/jawata-mcp) (Java code-intelligence MCP server), 8 merged PRs: [#100](https://github.com/haraldwegner/jawata-mcp/pull/100), [#101](https://github.com/haraldwegner/jawata-mcp/pull/101), [#102](https://github.com/haraldwegner/jawata-mcp/pull/102), [#104](https://github.com/haraldwegner/jawata-mcp/pull/104), [#105](https://github.com/haraldwegner/jawata-mcp/pull/105), [#106](https://github.com/haraldwegner/jawata-mcp/pull/106), [#107](https://github.com/haraldwegner/jawata-mcp/pull/107), [#108](https://github.com/haraldwegner/jawata-mcp/pull/108).

- Setup docs, MyBatis mapper rename, bounded-column store fix, quality-issue sweep output and detector fixes, access policy for configured projects.

## Open PRs under review

Not merged yet.

- [spring-projects/spring-ai #7606](https://github.com/spring-projects/spring-ai/pull/7606): score metric option for the Bedrock knowledge base store
- [mark3labs/mcp-go #1466](https://github.com/mark3labs/mcp-go/pull/1466): fail pending SSE requests when the stream ends
- [JetBrains/koog #2347](https://github.com/JetBrains/koog/pull/2347): skip automatic checkpoints in forked parallel node contexts
- [data-privacy-stack/presidio #2594](https://github.com/data-privacy-stack/presidio/pull/2594): Saudi VAT number recognizer and Arabic-Indic digit normalizer
- [theagentrouter/agent-router #3209](https://github.com/theagentrouter/agent-router/pull/3209): scope QuotaPolicy stream-done actions to their own model's rate limit override

## Gulf compliance toolkit

Unofficial, early releases. Validate against the official tools before relying on them.

- [zatca-kotlin](https://github.com/AbdAlrahmanAlQaroot/zatca-kotlin): Saudi ZATCA Phase 2 SDK (hash, XAdES signing, QR, CSR, Fatoora client), Spring Boot starter and MCP server. [![Maven Central](https://img.shields.io/maven-central/v/io.github.abdalrahmanalqaroot/zatca-kotlin)](https://central.sonatype.com/artifact/io.github.abdalrahmanalqaroot/zatca-kotlin)
- [uae-einvoice](https://github.com/AbdAlrahmanAlQaroot/uae-einvoice): UAE PINT-AE builder, validator and CLI. [![Maven Central](https://img.shields.io/maven-central/v/io.github.abdalrahmanalqaroot/uae-einvoice)](https://central.sonatype.com/artifact/io.github.abdalrahmanalqaroot/uae-einvoice)
- [tafqeet-kotlin](https://github.com/AbdAlrahmanAlQaroot/tafqeet-kotlin): numbers and Gulf currency amounts in Arabic words. [![Maven Central](https://img.shields.io/maven-central/v/io.github.abdalrahmanalqaroot/tafqeet-kotlin)](https://central.sonatype.com/artifact/io.github.abdalrahmanalqaroot/tafqeet-kotlin)
- [jofotara-go](https://github.com/AbdAlrahmanAlQaroot/jofotara-go): Jordan JoFotara UBL client with a local mock server (Go).
- [presidio-gulf](https://github.com/AbdAlrahmanAlQaroot/presidio-gulf): Presidio recognizers for Gulf PII with Arabic context. [![PyPI](https://img.shields.io/pypi/v/presidio-gulf)](https://pypi.org/project/presidio-gulf/)
- [gulf-pii-gateway](https://github.com/AbdAlrahmanAlQaroot/gulf-pii-gateway): redacts Gulf PII before requests reach an LLM gateway.
- [gulf-compliance-plugin](https://github.com/AbdAlrahmanAlQaroot/gulf-compliance-plugin): Claude Code plugin with ZATCA, PINT-AE and Gulf PII checks.

## AI agents and MCP

- [mcp-inventory](https://github.com/AbdAlrahmanAlQaroot/mcp-inventory): offline inventory and hygiene check of MCP client configs, with SARIF output and a GitHub Action (Go).
- [effectward](https://github.com/AbdAlrahmanAlQaroot/effectward): policy, idempotency keys and audit log for agent tool calls; sidecar, MCP proxy and Koog adapter (Go).
- [kotlin-claude-agent-sdk](https://github.com/AbdAlrahmanAlQaroot/kotlin-claude-agent-sdk): unofficial Kotlin client for the Claude Code CLI, with a Spring Boot starter. [![Maven Central](https://img.shields.io/maven-central/v/io.github.abdalrahmanalqaroot/kotlin-claude-agent-sdk)](https://central.sonatype.com/artifact/io.github.abdalrahmanalqaroot/kotlin-claude-agent-sdk)
- [claude-code-mods](https://github.com/AbdAlrahmanAlQaroot/claude-code-mods): small Claude Code plugins, including rules-guard for risky tool calls.
