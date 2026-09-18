# Deployment

`cd.yml` waits for **CI** to finish on `main`, then runs `cd-deploy.yml` and
`cd-dast.yml`.

`workflow_run` fires whatever the outcome, a failed CI included, so the
conclusion is checked in the job's `if:`. Without that, splitting CI into called
workflows would have quietly removed the gate `needs:` used to provide.

## No static credentials

Azure is reached through **OIDC**. The workflow proves which repository, branch
and environment it runs from, and Azure hands back a token that dies with the
job. There is no client secret anywhere.

`AZURE_CLIENT_ID`, `AZURE_TENANT_ID` and `AZURE_SUBSCRIPTION_ID` are repository
**variables**, not secrets: they identify, they do not authorise.

## Targets are found by tag

`find-targets.sh` asks Azure for whatever carries `project=simplon-quiz` and the
right `component` tag. Nothing names a resource.

Renaming or rebuilding the infrastructure therefore leaves this workflow
untouched, which is the point: the Terraform repository owns those names.

It resolves the backend hostname, the static web app, its resource group and the
Key Vault, and writes them to `GITHUB_OUTPUT`.

## The API key, and closing the door behind it

The backend API key lives in Key Vault. Reading it goes through the data plane,
which the vault's firewall filters.

`read-api-key.sh` opens the vault to the runner's address, reads the key, and
`close-the-vault.sh` shuts it again. The door is opened for one run rather than
left open in the configuration.

The close step is conditioned on the open having succeeded, not on `always()`:
when Terraform or the sign-in fails earlier, an unconditional close fails with
"Please run az login" and buries the real cause under a second error.

## What a static bundle cannot read at runtime

A server takes its configuration from the environment. A bundle cannot, so
`point-the-build-at-the-backend.py` substitutes the API URL, the API key and the
backend origin into `src/environments/environment.ts` and
`public/staticwebapp.config.json` on the runner, before the build. Nothing is
committed.

Every placeholder is required. A build that silently shipped one would reach the
browser as a broken URL, an unusable key, or a policy refusing the very API the
page has to call.

## The policy is checked before the upload

`check-the-build-against-the-policy.py` reads the CSP out of
`staticwebapp.config.json` and checks the built `index.html` against it.

Static Web Apps applies the policy when it serves the page, and nothing else
does: `ng serve` sends no headers, so a document the browser will refuse passes
every build and every test. Angular writing an `onload` attribute on a deferred
stylesheet is the case this catches, and it costs the whole sheet.

## After the upload

`check-the-site.sh` waits for the site to answer 200, then checks that the
backend answers it **in JSON**. A 200 is not enough: App Service answers 200 with
its own welcome page on every path until an application is deployed over it.

Then `cd-dast.yml` scans what was just deployed. See
[Security pipeline](Security-pipeline).

## When it fails

The guard that fires most often is the backend App Service being stopped.
Deploying to a stopped app looks like it works: the artifact uploads, then the
tracker waits for a site that will never start and the job dies sixteen minutes
later on a timeout that names nothing. Terraform does not track that state
either, so the plan stays clean while it happens.

The job refuses instead, and prints the command:

```
az webapp start -n <name> -g <group>
```
