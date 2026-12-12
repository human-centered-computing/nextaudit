[English](README.md) · [Türkçe](README.tr.md) · [Deutsch](README.de.md) · [العربية](README.ar.md) · [Kurmancî](README.ku.md) · [Español](README.es.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md)

# NextAudit

[Workflow and acceptance checks](docs/WORKFLOW.md)

**NextLife module.**

![NextAudit: Independent evidence verification](assets/module-cover.webp)

## Role in NextLife

Independently checks evidence and exact revisions; it does not decide approvals.

### Scope and safeguards

Checks the relevant version and supporting evidence independently of the author. Missing or stale evidence must not be treated as verified.

## Related modules

- [NextLog](https://github.com/human-centered-computing/nextlog/blob/main/README.md) · Records authorized operational and security events. A log does not prove human benefit.
- [NextResult](https://github.com/human-centered-computing/nextresult/blob/main/README.md) · Assesses benefits and harms to people using feedback and other evidence.
- [NextReport](https://github.com/human-centered-computing/nextreport/blob/main/README.md) · Reports approved findings while protecting private details.
- [NextHumanAI](https://github.com/human-centered-computing/nextroadmap/blob/main/NextHumanAI/README.md) · Specialized support built on NextAI; it organizes evidence and flags gaps or contradictions. It does not decide.
- [NextCouncil](https://github.com/human-centered-computing/nextcouncil/blob/main/README.md) · Authorized people set ethical rules and decide project approvals within their mandate. NextApproval records their decisions.

## Existing documentation

> This public documentation repository is based on the Framework specification. Implementation, release and operational readiness require separate review. The original Framework material and history are preserved.
>
> [Source specification](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextAudit/README.md) · [Planning and analysis](https://github.com/human-centered-computing/nextroadmap/tree/main/NextAudit)

> **Localization standard:** English is the canonical and fallback language; German, Turkish and Arabic are selectable translations. See [HCC policy](https://github.com/human-centered-computing/.github/blob/main/POLICIES.md#10-multilingual-and-universal-design).

## Place in NextLife

![NextAudit: Independent evidence verification. Verified findings.](assets/module-relationships.en.svg)

## Repository and module dependencies

- **Independent product repository:** [NextAudit](https://github.com/human-centered-computing/nextaudit)
- [Framework repository catalog](https://github.com/human-centered-computing/nextlife-framework/blob/main/README.md)

**Related modules and repositories (design references; not proof of runtime integration):**

- [NextContribution](https://github.com/human-centered-computing/nextcontribution) · [Framework specification](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextContribution/README.md)
- [NextResult](https://github.com/human-centered-computing/nextresult) · [Framework specification](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextResult/README.md)
- [NextLog](https://github.com/human-centered-computing/nextlog) · [Framework specification](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextLog/README.md)
- [NextID](https://github.com/human-centered-computing/nextid) · [Framework specification](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextID/README.md)
- [NextRole](https://github.com/human-centered-computing/nextrole) · [Framework specification](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextRole/README.md)

## Purpose

NextAudit is the NextLife application workspace for tamper-evident activity auditing, accountability, and review trails.

## Architecture

Application-specific configuration, interfaces, and integrations belong here. Shared open-source Core components should remain independently versioned and be referenced through the central [Core catalog](https://github.com/human-centered-computing/nextlife-framework/blob/main/Core/README.md), rather than copied into this module.

## Existing work

The personal NextLife repository contains an [existing NextAudit app workspace](https://github.com/muratdelen/NextLife/tree/main/apps/NextAudit). It is a reference for later assessment and migration; **its source code and configuration have not been copied here**. Review dependencies, licenses, privacy, and secrets before any migration.

**Status:** Documentation scaffold only; this repository does not yet contain the migrated application implementation.

## NextDeveloper integration

Collect independent review and test evidence for the exact source revision, task scope, actor, approval and release decision. The producing actor cannot alter its own review results or approve its own work; retain privacy-aware audit trails. Integration is planned, not deployed.
