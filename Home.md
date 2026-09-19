# Simplon Quiz

A quiz application for revising the Microsoft Azure certifications, AZ-900 to
start. An Angular front end on Azure Static Web Apps, a Spring Boot API on Azure
App Service, and the Azure environment both run on, described in Terraform.

This wiki documents the whole project, not only the front end. The backend
repository has no wiki of its own, so its pipeline is written up here, in
[Backend pipeline](Backend-pipeline).

## The three repositories

| Repository | Holds | Runs on |
| --- | --- | --- |
| [capstone-quiz-frontend](https://github.com/Melvin-Simplon/capstone-quiz-frontend) | Angular 22, Node 25, Vitest | Azure Static Web Apps |
| [capstone-quiz-backend](https://github.com/Melvin-Simplon/capstone-quiz-backend) | Java 21, Spring Boot 3.5, Maven | Azure App Service |
| [capstone-quiz-infrastructure](https://github.com/Melvin-Simplon/capstone-quiz-infrastructure) | Terraform 1.9.8, state on HCP Terraform | Azure |

The infrastructure repository owns everything the other two deploy into: the web
app, the static site, PostgreSQL, Redis, the Key Vault, the storage account and
the DNS records. It also drives them: its `Makefile` dispatches the deployment
workflow of each application repository, so a full environment is built and
deployed from one place.

Nothing is deployed by hand, and no repository holds a long lived Azure
credential. See [CI/CD](CI-CD) for how that works.

## Contents

### The project

- **[CI/CD](CI-CD)**: both pipelines side by side. What they share, where they
  differ, and why the difference is not an oversight. Start here.

### Front end

- **[Security pipeline](Security-pipeline)**: the six scanning categories, the
  tool chosen for each, and the reasoning.
- **[Pipeline reference](Pipeline-reference)**: every workflow, what triggers
  it, and the check it produces.
- **[Deployment](Deployment)**: OIDC, tag-based discovery, the Key Vault door,
  and what is checked after the upload.
- **[Decisions](Decisions)**: the choices that are not obvious from reading the
  code, and what they cost.
- **[Troubleshooting](Troubleshooting)**: failures this repository has actually
  had, most of them silent.

### Back end

- **[Backend pipeline](Backend-pipeline)**: the same reference for
  `capstone-quiz-backend`, which has no wiki of its own.

## The checks at a glance

Seven checks are required on the front end, four on the back end. Both protect
`main` and `develop` through a `protect-main-develop` ruleset.

| Category | Front end | Back end |
| --- | --- | --- |
| Lint | `lint / ESLint` | folded into `quality` |
| Format | `format / Prettier` | folded into `quality` |
| Tests and coverage | `quality / SonarCloud` | `quality / Maven and SonarCloud` |
| SAST | `sast / CodeQL` | `sast / CodeQL` |
| SCA | `sca / Trivy`, `sca / dependency-review` | `sca / Trivy`, `sca / dependency-review` |
| Secrets | `secrets / gitleaks and Trivy` | `secrets / gitleaks and Trivy` |
| Accessibility | `a11y / axe-core` | not applicable |
| Deployment | `deploy / Static Web Apps` | `deploy` |
| DAST | `dast / OWASP ZAP` | `OWASP ZAP` |

Lint and format have no separate check on the back end because `./mvnw verify`
already runs them inside one Maven lifecycle. Splitting them would mean starting
Maven three times to answer what it answers once. The front end has them apart
because they are three distinct npm scripts to begin with.

The deployment and DAST rows are never required checks. They only run after a
merge, so requiring them would deadlock every pull request.
