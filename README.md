# MeshGuard Policy Library

Reusable AGT-compatible policy packs for MeshGuard tenants.

## Packs

| Pack | Purpose |
|---|---|
| `packs/owasp-agentic-top-10` | Baseline mappings for OWASP Agentic Top 10 risks. |
| `packs/hipaa` | PHI handling guardrails. |
| `packs/fedramp-moderate` | FedRAMP Moderate AU, AC, IA, SC, and SI control guardrails. |
| `packs/finra` | FINRA and SEC 17a-4 style trading-agent guardrails. |

Policies use `apiVersion: governance.toolkit/v1` and MeshGuard extensions under `meshguard.app/v1`.

