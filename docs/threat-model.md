# Threat Model

Method: **STRIDE**, applied to each part of the exchange flow.

## What we protect

- User identities and contact data
- The list of services offered and requested
- The integrity of each exchange (who agreed to what)

## Flow under analysis

1. Sign up and verify identity
2. Publish an offer or a request
3. Match and send an exchange proposal
4. Accept, complete, and confirm the exchange

## Threats and mitigations

| STRIDE | Threat | Where | Mitigation |
|--------|--------|-------|------------|
| **S**poofing | Someone pretends to be another user | Sign up, login | Identity verification, MFA |
| **T**ampering | Offer or proposal edited by a third party | Proposal, accept | Server-side validation, signed requests |
| **R**epudiation | A user denies agreeing to an exchange | Accept, confirm | Audit log with timestamps |
| **I**nformation disclosure | Personal data exposed to other users | Profiles, messages | Data minimization, access by role, HTTPS |
| **D**enial of service | Spam offers or repeated requests | Publish, propose | Rate limiting, report and block |
| **E**levation of privilege | A member acts as admin | Admin panel | Least privilege, role checks on the server |

## Input risks

All text typed by users is untrusted. Mitigation: validate on entry, sanitize on output (XSS), never build queries by concatenating text (injection).

## Out of scope (for now)

Physical security, payment processing, mobile apps.
