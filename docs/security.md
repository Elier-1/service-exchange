# Security Controls

Each control answers one threat from `threat-model.md`.

## 1. Authentication and identity verification
**Threat:** Spoofing
**What:** Users sign in with a verified account and a second factor (MFA).
**Why:** A stolen or guessed password alone should not be enough to act as someone else.

## 2. Input validation and sanitization
**Threat:** Tampering, injection, XSS
**What:** Every field is checked for type, length, and format on entry. Text is escaped before it is shown.
**Why:** Anything a user types is untrusted until proven otherwise.

## 3. Least privilege
**Threat:** Elevation of privilege
**What:** Each role (visitor, member, admin) can only reach the actions it needs. Permissions are checked on the server, not only hidden in the interface.
**Why:** A hidden button is not a lock.

## 4. Data minimization and privacy
**Threat:** Information disclosure
**What:** Collect only what the exchange needs. Show contact data only after both sides accept.
**Why:** Data that is not stored cannot leak.

## 5. Audit logging
**Threat:** Repudiation
**What:** Sign-ins, proposals, acceptances, and admin actions are logged with time and user.
**Why:** Gives proof of who agreed to what.

## 6. Rate limiting and reporting
**Threat:** Denial of service, spam
**What:** Limit how many offers and proposals one account can send per hour. Users can report and block.
**Why:** Keeps the platform usable for everyone.

## 7. Transport security
**Threat:** Information disclosure, tampering in transit
**What:** HTTPS only, with secure cookie flags.
**Why:** Protects data between the browser and the server.

## OWASP Top 10 mapping

| OWASP category | Control above |
|----------------|---------------|
| Broken Access Control | 3 |
| Cryptographic Failures | 7 |
| Injection | 2 |
| Insecure Design | Threat model |
| Identification and Authentication Failures | 1 |
| Security Logging and Monitoring Failures | 5 |

## Prototype limits

The prototype is static (no server), so controls 1, 3, 5, and 6 are documented as design and demonstrated in the interface flow, not enforced.
