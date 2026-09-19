# Backend pipeline

Reference for [capstone-quiz-backend](https://github.com/Melvin-Simplon/capstone-quiz-backend).
It lives in this wiki because that repository has wikis disabled.

For how this compares with the front end, and why the two are shaped
differently, see [CI/CD](CI-CD).

Java 21, Spring Boot 3.5, Maven. PostgreSQL with Flyway, Redis for the cache,
Azure Blob Storage for the result export. Deployed as a jar to Azure App
Service.

## Entry point

| File | Name | Trigger |
| --- | --- | --- |
| `ci-cd.yml` | CI/CD | `pull_request` to `develop` or `main`, `push` to `main`, manual |

One file, unlike the front end's two. It holds the deployment, which needs the
jar the tests ran against, and calls one workflow per scanning category.

## Called workflows

| File | Name | Job | Check |
| --- | --- | --- | --- |
| `ci-quality.yml` | Quality | `quality` | `quality / Maven and SonarCloud` |
| `ci-secrets.yml` | Secrets | `secrets` | `secrets / gitleaks and Trivy` |
| `ci-sca.yml` | SCA | `sca`, `review` | `sca / Trivy`, `sca / dependency-review` |
| `ci-sast.yml` | SAST | `codeql` | `sast / CodeQL` |

Four checks are required on `develop` and `main` through the
`protect-main-develop` ruleset: `quality / Maven and SonarCloud`,
`secrets / gitleaks and Trivy`, `sca / Trivy` and `sast / CodeQL`.

`sca / dependency-review` is not required. It only reports what a pull request
**adds** to the dependency tree, which a scan of the current tree cannot tell
apart, and it has nothing to say on a `push`.

## Jobs held in the entry point

| Job | Runs on | Purpose |
| --- | --- | --- |
| `target` | `push` to `main`, manual | is there a web app to deploy to |
| `deploy` | when `target` found one | uploads the jar, waits for the app to answer |
| `dast` | after `deploy` | `OWASP ZAP` against the running API |

`deploy` and `dast` never run on a pull request, so they are always grey there.

## Where the unit tests live

In `ci-quality.yml`, not in a workflow of their own. Coverage is a file on disk
and nothing would carry it to a second job, so the job that produces it is the
job that reads it.

The same job keeps the jar as the `backend-jar` artifact, and `deploy`
downloads it rather than rebuilding. Deploying anything other than the build
that passed the tests would make the tests pointless.

The guard on that upload has to allow exactly what `deploy` allows:

```yaml
if: github.event_name == 'push' || github.event_name == 'workflow_dispatch'
```

Leave the manual run out of it and `deploy` downloads an artifact that was never
uploaded, which fails late and says nothing about why.

## The SonarCloud scan is skipped for Dependabot

GitHub hands Dependabot runs a separate, empty secret store, so `SONAR_TOKEN`
arrives blank and the scanner stops on "Not authorized", failing a required
check on a branch that only bumps a dependency. The tests still run, and the
code is scanned for real once the branch lands on `develop` or `main`.

## Deployment

The target is found by **tag**, not by name, so renaming or rebuilding the
infrastructure leaves the workflow untouched. `scripts/workflows/deploy/find-the-web-app.sh`
looks for `tags.component=backend` and `tags.project=simplon-quiz`, and reports
one of four things:

| What it finds | Report | Result |
| --- | --- | --- |
| nothing tagged | `skipping` | `deploy` and `dast` skipped, run green |
| an app that is not `Running` | `fatal`, with the `az webapp start` line | run red |
| Azure does not answer | `unreachable` | run red |
| a running app | `ok` | deploys |

A stopped app is a failure worth naming, because deploying to one looks like it
works: the jar uploads, then the tracker waits for a site that will never start
and the job dies much later on a timeout that explains nothing. Terraform does
not track that state either, so the plan stays clean while it happens.

After the upload, `deploy` polls `/actuator/health` for up to five minutes. The
window is generous because a cold start replays the Flyway migrations. A
deployment that reports success while the application fails to start is exactly
the failure this catches.

## Scripts

| Path | Holds |
| --- | --- |
| `scripts/workflows/lib.sh` | the shared reporting contract, identical to the front end's |
| `scripts/workflows/ci/summarise-the-quality-report.sh` | tests and coverage on the run summary |
| `scripts/workflows/deploy/find-the-web-app.sh` | target discovery |
| `scripts/workflows/security/summarise-the-zap-report.sh` | the ZAP findings on the run summary |

## Known rough edges

**`setup-java` is repeated** in `ci-quality.yml` and `ci-sast.yml`. The front end
keeps the equivalent in a composite action, `.github/actions/setup-node-app`,
which also makes `--ignore-scripts` a decision taken once. The back end has no
equivalent yet.

**CodeQL builds with `autobuild`**, which runs its own `mvn clean package` and
can hit Maven Central's rate limit. A run failing on

```
status code: 429, reason phrase: Too Many Requests (429)
```

is that, not a code problem. Re-run the failed job.
