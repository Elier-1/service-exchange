# Pilot Service Exchange

A web interface where people and organizations exchange services, designed with security built in from the start.

> Course project · Product Design 1 | Fall 2026 DES 310 Fernando Carvalho · San Francisco State University
> Author: Miguel Morales Valtierra

## What it is

Interfaze de intercambio de servicios

## Roles

| Role | What they can do |
|------|------------------|
| Visitor | Browse available services |
| Member | Offer and request services |
| Admin | Review reports and manage accounts |

## Security by design

Every control is explained in `docs/security.md`:

- Authentication and identity verification
- Input validation and sanitization
- Least privilege by role
- Data minimization and privacy
- Audit logging and rate limiting
- OWASP Top 10 mapping

## Repository structure

- `docs/` – requirements, threat model, security controls
- `design/` – wireframes and flow diagrams
- `prototype/` – the interface (HTML, CSS, JS)

## Status

Work in progress.
