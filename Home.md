# azure-quiz-frontend

An Angular quiz application for the Azure Fundamentals certification, deployed
to Azure Static Web Apps.

## Pages

- **[Security pipeline](Security-pipeline)** — the six scanning categories, the
  tool chosen for each, and the reasoning.
- **[Pipeline reference](Pipeline-reference)** — every workflow, what triggers
  it, and the check it produces.
- **[Deployment](Deployment)** — OIDC, tag-based discovery, the Key Vault door,
  and what is checked after the upload.
- **[Decisions](Decisions)** — the choices that are not obvious from reading the
  code, and what they cost.
- **[Troubleshooting](Troubleshooting)** — failures this repository has actually
  had, most of them silent.

## The pipeline at a glance

Every pull request runs seven required checks. Two more run on `main`, after the
deployment.

| Category | Check | Runs on |
| --- | --- | --- |
| Lint | `lint / ESLint` | pull request |
| Format | `format / Prettier` | pull request |
| SAST | `sast / CodeQL`, `quality / SonarCloud` | pull request |
| SCA | `sca / Trivy`, `sca / dependency-review` | pull request |
| Secrets | `secrets / gitleaks and Trivy` | pull request |
| Accessibility | `a11y / axe-core` | pull request |
| Deployment | `deploy / Static Web Apps` | `main` |
| DAST | `dast / OWASP ZAP` | `main`, after deployment |
