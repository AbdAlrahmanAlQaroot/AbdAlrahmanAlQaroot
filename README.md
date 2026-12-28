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

102 pull requests merged into other people's public projects in the last year ([full list](https://github.com/search?q=is%3Apr+is%3Amerged+is%3Apublic+author%3AAbdAlrahmanAlQaroot+-user%3AAbdAlrahmanAlQaroot+-org%3Aananinja&type=pullrequests)). A few of them:

- [openapi-generator #26244](https://github.com/OpenAPITools/openapi-generator/pull/26244): fixed Dart code that did not compile for optional lists, sets and maps.
- [go-swagger #3688](https://github.com/go-swagger/go-swagger/pull/3688): fixed generated CLI code that did not build when tag names clashed with imported packages.
- [fasthttp #2788](https://github.com/valyala/fasthttp/pull/2788): an invalid `Write` count now returns an error instead of risking a later panic.
- [mcp-go #1466](https://github.com/mark3labs/mcp-go/pull/1466): pending SSE requests now fail when the stream ends.
- [gortex #3267](https://github.com/zzet/gortex/pull/3267): stopped `inline_symbol` from writing wrong or unparsable code.
- [apispec #1000](https://github.com/ehabterra/apispec/pull/1000): the generated spec respects a declared `Content-Type` in gin and echo handlers.
- [openHAB add-ons #22991](https://github.com/openhab/openhab-addons/pull/22991): the free@home bridge no longer stays offline after its settings are saved again.
- jawata-mcp (Java code-intelligence MCP server), 8 merged PRs.

## Open PRs under review

Not merged yet.

- [spring-projects/spring-ai #7606](https://github.com/spring-projects/spring-ai/pull/7606): score metric option for the Bedrock knowledge base store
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
