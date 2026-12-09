# Exchange Flow

## Main flow

```mermaid
flowchart TD
    A[Visitor browses listings] --> B[Sign in: ID + second factor]
    B -->|3 failed tries| L[Locked 30 seconds]
    L --> B
    B -->|success| C[Member]
    C --> D[Offer an item or service]
    D -->|validation fails| D
    D -->|passes, under rate limit| E[Listing published]
    C --> F[Propose an exchange]
    F --> G[Other member accepts]
    G --> H[Contact shown to both sides]
    H --> I{Verification step}
    I -->|checks not done| I
    I -->|all checks ticked| J[Exchange completed and logged]
```

## Where each control acts

| Step | Control |
|------|---------|
| Sign in | 1 Authentication, 6 Rate limiting |
| Offer | 2 Input validation, 6 Rate limiting |
| Browse | 4 Data minimization |
| Admin actions | 3 Least privilege, 5 Audit logging |
| Whole site | 7 HTTPS and Content-Security-Policy |

## Verification step by configuration

| Configuration | What is checked |
|---------------|-----------------|
| Service Exchange | The service was delivered as agreed; both sides are satisfied |
| Rock 'n' Rewind | The item plays correctly; no damage that affects listening |
