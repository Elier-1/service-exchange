# Service Exchange

A configurable exchange interface, designed with security built in from the start. It is built as a reusable engine: what is exchanged, who can do what, and which checks are required are defined in a configuration, not in the code.

> Course project · [Class name] · San Francisco State University
> Author: Miguel Morales Valtierra

## What it is

A web interface where members exchange services (for example, design work for programming help). Every exchange goes through identity verification, an agreed proposal, and a recorded confirmation.

## Reusable by design

The same engine can run other exchanges by changing the configuration. The first planned reuse is **Rock 'n' Rewind**, a physical music exchange (CD, vinyl, cassette) with a condition check before each swap.

| | Service Exchange | Rock 'n' Rewind |
|---|---|---|
| Item type | A skill or service | CD, vinyl, cassette |
| Identity | Verified member account | Student ID |
| Verification step | Both sides confirm the work | Condition tested on the spot |
| Proposal | Offer ↔ request | Request for a specific item |

Example of what a configuration looks like:

```json
{
  "name": "Rock 'n' Rewind",
  "itemTypes": ["cd", "vinyl", "cassette"],
  "identity": "student-id",
  "verification": "condition-check",
  "roles": ["visitor", "member", "admin"]
}
```

## Roles

| Role | What they can do |
|------|------------------|
| Visitor | Browse what is available |
| Member | Offer and request items or services |
| Admin | Review reports and manage accounts |

## Security by design

Every control is explained in `docs/security.md`, and every threat in `docs/threat-model.md`:

- Authentication and identity verification
- Input validation and sanitization
- Least privilege by role
- Data minimization and privacy
- Audit logging and rate limiting
- OWASP Top 10 mapping

## Repository structure

- `docs/` – threat model and security controls
- `design/` – wireframes and flow diagrams
- `prototype/` – the interface (HTML, CSS, JS)
- `config/` – example configurations

## Status

Work in progress.
