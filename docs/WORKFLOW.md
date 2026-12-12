# NextAudit · Independent evidence review

[English](WORKFLOW.md) · [Türkçe](WORKFLOW.tr.md) · [Module page](../README.md)

Proposed workflow. This repository contains documentation; it does not verify a running service, automation or production deployment.

Review the evidence for a specific claim and revision independently of its author. A favorable audit finding is not project approval.

![Independent evidence review](../assets/workflow.en.svg)

## Steps

1. Confirm the audit mandate and independence. Separate the reviewer from the producer and state what the reviewer may inspect.
2. Identify the claim, the precise revision and the evidence references. Record provenance and verify that all references correspond to the same revision.
3. Repeat the documented check and look for material contrary evidence. Treat a log entry as a record of an event, not evidence of benefit.
4. Classify the finding as supported, contradicted, or not verified. Record reasons and the limits of the check without copying unnecessary personal data.
5. Send the finding for the authorized human decision. Preserve the audit trail; neither the system nor the producing actor approves its own outcome.

## Stop condition

Stop or mark not verified if scope, revision, evidence or reviewer independence is missing.

## Proposed acceptance checks

- A changed revision is not supported by evidence for the previous revision.
- Evidence from the producing actor alone does not satisfy independence.
- Missing or contradictory material is visible in the result and does not become silent approval.

Reviewed source: [`main` README](https://github.com/human-centered-computing/nextaudit/blob/fc098ae57eb3a5d68eefc4b7f4bc6f08dae1f8b8/README.md) · [NextHumanAI](https://github.com/human-centered-computing/nexthumanai/tree/main/Modules/NextAudit).
