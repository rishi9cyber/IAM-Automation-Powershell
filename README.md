# IAM Automation | PowerShell & Active Directory

A portfolio lab for exploring identity provisioning, directory group assignment and access reporting.

## Workflow

```mermaid
flowchart LR
 C[CSV input] --> V[Validate identity]
 V --> P[Provision account]
 P --> G[Assign approved groups]
 G --> R[Access report]
```

## Getting started

```bash
git clone https://github.com/rishi9cyber/IAM-Automation-Powershell.git
```

Review the PowerShell files and sample `Users.csv`. The directory operations require Windows PowerShell or a compatible environment with the ActiveDirectory module, a disposable AD lab and appropriately delegated permissions.

| File | Purpose |
|---|---|
| `Users.csv` | Example input |
| `role-assignments.ps1` | Group assignment example |
| `Access-reports.ps1` | Access reporting example |

## Security considerations

- Inspect every script before running it; existing examples may change directory state.
- Never reuse example passwords or commit credentials.
- Use securely supplied unique credentials and least-privilege delegated access.
- Validate input and approvals before provisioning or changing memberships.
- Use synthetic identities only.

## Improvement roadmap

Add dry-run support, input validation, idempotency, structured audit logging, error handling and Pester tests. These controls are proposed improvements and are not claimed to be implemented.

## Scope

Learning examples only. Do not run against a production directory. This documentation update does not modify or validate the scripts.
