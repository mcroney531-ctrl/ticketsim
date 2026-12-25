---
id: REL-P01-KB-3
title: P01 knowledge base release 3 (designer-facing manifest)
date: 2026-12-25
source_commit: 366b26f
decisions: [DEC-0011, DEC-0045, DEC-0046, DEC-0047]
status: approved for P01 prototype use; NOT approved organizational policy
---

# P01-KB-3: manifest

The pinned employee-facing knowledge base for **future** P01 attempts. The learner sees only `kb/` in this folder, never this manifest.

- Generated from `kb/` at commit `366b26f`. **Don't edit these copies.** A change means a new release.
- Removed from the working documents: drafting notes, revision histories, unresolved-item placeholders, question IDs, pointers to project files, and status/decision metadata (DEC-0008). Two unpublished cells in ORG-003's matrix and the empty POL-007 §4.4 read "Not yet published". No rule text was rewritten.
- **The historical P01 baseline is unchanged** and reproducible from git (see `design/prototypes/P01-march-4-notice-failure/E-dependency-check.md`).
- **Status: approved for P01 prototype use (DEC-0046). This is not approval as organizational policy.** The status column is each source document's status.
- Unpublished guidance and missing references are not assessment expectations (D2, "Excluded because unpublished").
- Change from P01-KB-2: POL-001 v0.4.0 adds the clarification about "cancel" requests (DEC-0047). Nothing else changed.
- Pinned by its release commit and the checksums below. No git tag (DEC-0047 §3).

| Document | Version | Source status | SHA-256 of release copy |
|---|---|---|---|
| [SVC-004](kb/guidance/SVC-004-communicating-next-steps-when-a-decision-is-pending.md) | 0.3.0 | draft | `6090aa739ed540f9289799f18ac8b58f25d24b90d85e8700406e5c80614b73bf` |
| [SVC-006](kb/guidance/SVC-006-handling-renewal-disputes.md) | 0.2.0 | draft | `7b618941c5ed02389271fdabbafb5b2ed8b3995045cf974ea3491d310d4a1cbb` |
| [SVC-007](kb/guidance/SVC-007-closing-an-interaction.md) | 0.1.0 | draft | `91f7c17aeebf46f0616fbac8274bf5f9d85d6e5578a90fcd54a18b6e1c9ead44` |
| [ORG-002](kb/org/ORG-002-membership-product-guide.md) | 0.1.0 | draft | `2774f642225b16992e9e39e5a4648b3374ac88fce7e5c34f0f84410b1402654b` |
| [ORG-003](kb/org/ORG-003-authority-escalation-matrix.md) | 0.2.0 | draft | `2241b6f4c650008818acdfe834860fda5e94a226270fcd1d57990c1df4978f16` |
| [POL-001](kb/policies/POL-001-membership-agreements-renewals.md) | 0.4.0 | proposed | `86bb0bda851f1590a3026e3dc937d17cfcccf261876e38d0731c87e3d2d0df76` |
| [POL-002](kb/policies/POL-002-payments-financial-commitments.md) | 0.2.0 | proposed | `d11a1c290f8a7afab7709ae90224c6582613bdb4bf39df0436ee412600fdfdbb` |
| [POL-007](kb/policies/POL-007-account-verification-information-security.md) | 0.3.0 | proposed | `d2041c28d3a0fd9df761e4d59638cdf0fb0e52e97081fb0ebc2b432d13619d81` |
| [POL-008](kb/policies/POL-008-member-service-documentation-standards.md) | 0.3.0 | draft | `a6ba7cb1275b8a6e122b72f2ba5fdc42dec87a2a658452881c0499d273970054` |
| [PRO-001](kb/procedures/PRO-001-verifying-a-caller.md) | 0.1.0 | draft | `1ed87f052a265eccbb30e2754fd6b16c78b6bfe04b68a322bfb73ad9bb7e2698` |
| [PRO-003](kb/procedures/PRO-003-investigating-notice-delivery-and-notice-related-holds.md) | 0.2.0 | draft | `8bc6001083a3ba277e07476496ee33f4be73370e1a5ed3a9e1cf5d9235d1195f` |
| [PRO-004](kb/procedures/PRO-004-referring-a-request-for-review.md) | 0.2.0 | draft | `65f3a333c2286ba65435021912c0cffc9bc48e33ae764d1fff55698f3a2f631e` |
| [PRO-007](kb/procedures/PRO-007-documenting-an-interaction.md) | 0.3.0 | draft | `dfa95e84e75394f6d0886b9bb2dc2151ac117de65272906df18b13b14cd07d92` |
| [PRO-009](kb/procedures/PRO-009-updating-a-members-email-address.md) | 0.2.0 | draft | `6f744259f9c709b62d1e86ba6c003a09112aa2380e30ceb97094bc7be6610ab5` |
