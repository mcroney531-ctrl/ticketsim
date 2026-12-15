---
id: DEC-0017
title: POL-007 V-1 to V-3 — access levels, one-time-code verification, account holders and authorized users
status: accepted
date: 2026-12-15
decided_by: Project owner
partially_resolves: [OQ-046, OQ-007]
affects: [POL-007, PRO-001, ARC-001]
---

# DEC-0017: Access levels, verification and authority

## V-1: Access levels

| Level | Requirements |
|---|---|
| General information | No verification |
| Account-specific information | Verified identity **and** the right access authority |
| Account actions | Verified identity, **authority for that action**, and explicit authorization where required |

- Representatives may locate and look at records internally to help with verification.
- They must not disclose anything specific to the account until verification and the right authorization are in place.
- **Identity verification establishes who the caller is. Authorization establishes what the caller may see or do.**

## V-2: Verification method (one-time code)
1. The caller gives their Member ID or another approved account identifier.
2. The representative locates the account.
3. The system sends a one-time code to a registered contact method.
4. The caller enters the code through a secure verification channel.
5. The CRM confirms verification.

- Codes cannot be sent to contact details the caller gives during the call.
- If verification can't be completed, the representative offers an approved alternative process. That process is open (V-4).
- The simulation reproduces verification events. It does not send real email or text messages.
- **Still open:** the secure verification interface, how long codes last, retry limits and recovery.

## V-3: Account holders and authorized users

| Action | Account holder | Authorized user |
|---|---|---|
| View membership and ticket details | Yes | Yes |
| Manage eligible ticket exchanges and transfers | Yes | Yes |
| View balances and payment history | Yes | No |
| Authorize payments | Yes | No |
| Modify or cancel membership | Yes | No |
| Opt out of renewal | Yes | No |
| Request renewal-related billing holds | Yes | No |
| Add or remove authorized users | Yes | No |

- Account holders and authorized users each verify with **their own** registered contact information.
- Being a spouse, family member or regular ticket recipient does not by itself give anyone authority on the account.
- Account holders designate authorized users.

## Still open
V-4 to V-7, the remaining part of OQ-046. Opt-out channels other than the portal and a verified representative, the remaining part of OQ-007.
