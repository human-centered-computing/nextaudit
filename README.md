# NextAudit

**NextLife module.**

![NextAudit: Independent evidence verification](assets/module-cover.webp)

[English](README.md) · [Deutsch](README.de.md) · [Türkçe](README.tr.md) · [العربية](README.ar.md)

> This private repository is initialized from the Framework specification. Implementation, release and operational readiness require separate review. The original Framework material and history are preserved.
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
