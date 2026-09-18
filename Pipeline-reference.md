# Pipeline reference

`.github/workflows` takes no subdirectories, so the `ci-` and `cd-` prefixes
stand in for the two folders this would otherwise live in.

Each file is named after a **category**. Each job is named after the **tool**.
A check reads `category / tool`.

## Entry points

| File | Name | Trigger |
| --- | --- | --- |
| `ci.yml` | CI | `pull_request` to `develop` or `main`, `push` to `main` |
| `cd.yml` | CD | `workflow_run` on **CI** completing on `main`, or manual |

`cd.yml` matches on the workflow **name**, not the file. Renaming `name: CI`
without updating it stops every deployment, silently.

`ci.yml` and `cd.yml` hold no steps. They exist so the checks below finish as one
named workflow, which is what `workflow_run` waits on. Three separate workflows
would each end on their own and the deployment would start after whichever
finished first.

## Called workflows

| File | Name | Job | Check |
| --- | --- | --- | --- |
| `ci-lint.yml` | Lint | `lint` | `lint / ESLint` |
| `ci-format.yml` | Format | `format` | `format / Prettier` |
| `ci-secrets.yml` | Secrets | `secrets` | `secrets / gitleaks and Trivy` |
| `ci-sca.yml` | SCA | `sca`, `review` | `sca / Trivy`, `sca / dependency-review` |
| `ci-sast.yml` | SAST | `codeql` | `sast / CodeQL` |
| `ci-quality.yml` | Quality | `sonar` | `quality / SonarCloud` |
| `ci-a11y.yml` | Accessibility | `a11y` | `a11y / axe-core` |
| `cd-deploy.yml` | Deploy | `deploy` | `deploy / Static Web Apps` |
| `cd-dast.yml` | DAST | `dast` | `dast / OWASP ZAP` |

Seven checks are required on `develop` and `main`, through the
`protect-main-develop` ruleset. The two `cd-` checks are not: they only run after
a merge, so requiring them would deadlock every pull request.

## Where the unit tests live

In `ci-quality.yml`, not in a workflow of their own. That job already runs the
suite to produce its coverage report, and a second runner would answer the same
question twice.

The cost is that a failing test shows up as `quality / SonarCloud` going red.
Two things make that readable: the `github-actions` reporter puts the failure on
the diff at the line, and a summary step writes the counts and the coverage table
to the run page.

## Scripts

Workflows hold wiring. Anything with logic is a script under
`scripts/workflows/`, so it can be read, run and debugged on its own.

| Directory | Holds |
| --- | --- |
| `scripts/workflows/lib.sh`, `lib.py` | the shared reporting contract |
| `scripts/workflows/ci/` | accessibility, the quality summary |
| `scripts/workflows/security/` | gitleaks, the ZAP summary, the header gate |
| `scripts/workflows/deploy/` | target discovery, secrets, build checks, smoke tests |

Both libraries print the same thing: Ansible's vocabulary, its palette and its
`PLAY RECAP`, so a job reads the same whichever language its steps happen to be
in. Everything goes to stderr, leaving stdout to whatever a step actually
returns.
