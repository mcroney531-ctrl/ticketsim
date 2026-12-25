---
id: DEC-0046
title: P01-KB-2 approved for prototype use (not organizational policy); J-A and J-B universal; release tag
status: accepted
date: 2026-12-25
decided_by: Project owner
amended_by: [DEC-0047 (tag deferred; P01-KB-3 replaces P01-KB-2 for future attempts)]
category: release status; assessment framework; versioning
resolves: [OQ-080, OQ-081]
amends: [DEC-0045 (scope note)]
affects: [REL-P01-KB-2, P01-D2, DES-ASMF, DES-ASMT, CONTRIBUTING]
---

# DEC-0046

## 1. Prototype-use status
The draft and proposed wording pinned in **P01-KB-2** is accepted as the **operating reference for P01**. It is **not approved organizational policy**. Source documents keep their own status.

**Safeguard.** Unpublished guidance and missing policy references **must not become assessment expectations**. If P01 depends on one, it is resolved before assessment.

## 2. J-A and J-B are universal
Both principles of DEC-0045 are promoted to the reusable framework (`design/assessment-framework.md`). They aren't specific to P01.

## 3. Release tag
An annotated git tag, `P01-KB-2`, is to point to the release commit `bcd86f0`. **Not yet created:** the documentation session's tag push was refused (HTTP 403), so the owner creates it. Until then the release is pinned by commit `bcd86f0` and the manifest. The checksum manifest is retained. A release is never altered; a change means a new release and tag.
