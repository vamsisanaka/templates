# Azure DevOps Pipeline Templates

Shared CI/CD templates for a platform of 33 APIs, 7 Function Apps, 2 Logic Apps, a sharded SQL database and MongoDB. Each application keeps a few short pipeline files; the build, scan and deployment logic lives here once.

[![The solution on one page](diagrams/images/platform-overview-0.png)](diagrams/images/platform-overview-0.png)

## Where to start

1. **[Architecture walkthrough](diagrams/README.md)**: every diagram in reading order, with a short explanation of each.
2. **[Continuous Delivery to AKS](#continuous-delivery-to-aks)**: how an API is released, and why it was designed this way.
3. **[examples/](examples/)**: the files one application needs.

**Status:** names and values are generic examples. The YAML has been checked for syntax but has not been run in an Azure DevOps organisation. The AWS diagrams are a proposed design and have not been deployed.

## Supported workloads

| Workload | CI template | Runs on |
|---|---|---|
| .NET API | `jobs-template-dotnet.yml` | AKS |
| Function App | `jobs-template-functionapp-dotnet.yml` | Azure Functions |
| Logic App | `jobs-template-logicapp.yml` | Logic Apps (Standard) |
| SQL | `jobs-template-sql.yml` | Azure SQL |
| MongoDB | `jobs-template-mongodb.yml` | Cosmos DB for MongoDB |

## Quick start

```yaml
resources:
  repositories:
    - repository: templates
      type: git
      name: YourOrg/azure-pipeline-templates
      ref: refs/heads/main

stages:
  - stage: Build
    jobs:
      - template: job-templates/jobs-template-dotnet.yml@templates
```

---

## Continuous Delivery to AKS

The CI templates above build, test, scan and push an image to ACR. The CD templates deploy that image to AKS across every environment.

### How it works

Every API (33 today) has **three pipelines**: CI, **lower CD** and **upper CD**. The CD pipelines are thin files that `extend` shared templates, so environment settings live in one place and onboarding an API is two values: its name and image repository (see `examples/apis/sample-api/`).

1. **Trigger:**
   - CI completes on `main` or `release.*` → **lower CD** starts.
   - Lower CD passes qa → **upper CD** starts.
   - CI completes on `hotfix/*` → **upper CD** starts directly at the hotfix stage.
   The image tag (`<version>-<buildId>`) travels as the run name of each pipeline, so every stage deploys the exact image CI built.
2. **Vault:** each environment stage reads two KV v2 paths with the Vault token from the `vault-<env>` variable group:
   - `secret/<app>/<env>/config` → non-secret values (replicas, URLs, resources…)
   - `secret/<app>/<env>/secrets` → secrets, written straight into the `<app>-secrets` Kubernetes Secret. They are never printed and are masked if referenced.
3. **Render:** the separate `k8s-manifests` repo holds manifests with `#{TOKEN}#` placeholders. The render step fills them from the image tag and Vault config, fails if any token is left over, and publishes the rendered files as an artifact, a record of exactly what was applied to each environment.
4. **Deploy:** gets AKS credentials through the Azure service connection, applies the Secret and manifests, and waits for the rollout. If the rollout fails it prints recent events and runs `kubectl rollout undo`.
5. **Smoke test:** checks the health endpoint (with retries while pods warm up) and the API checks listed in `smoke-checks.txt`.

### Environments

```
Lower CD (main / release.*):  dev → int → qa*
Upper CD (after qa):          stage* → perf* → hotfix* → prod*
Upper CD (hotfix/* build):                      hotfix* → prod*
* approval required
```

Stages run one after another. Approvals are checks on shared Azure DevOps **environments** (`qa`, `stage`, `perf`, `hotfix`, `prod`), configured once and applied to all 33 APIs. Every deploy appears in the environment's history.

The **hotfix** environment mirrors prod and every release passes through it, so it always runs what prod is about to get. If prod has a problem, a `hotfix/*` build skips the earlier stages, the fix (or a revert) is verified in hotfix, and it then goes to prod through the same approval.

### Observability

- **Metrics:** pods expose `/metrics` and carry Prometheus scrape annotations; Grafana dashboards read from Prometheus.
- **Logs:** a cluster-level Splunk forwarder (DaemonSet) ships container stdout/stderr to Splunk, so apps only need to log to stdout.

### Files

| Path | Purpose |
|---|---|
| `pipelines/cd-lower.yml` | Lower CD (dev → int → qa), shared environment settings |
| `pipelines/cd-upper.yml` | Upper CD (stage → perf → hotfix → prod) and the hotfix entry |
| `stage-templates/stages-cd-chain.yml` | Builds a sequential chain of environment stages |
| `job-templates/jobs-template-cd-aks.yml` | One deployment job per environment |
| `deploy/vault-fetch.yml` | Vault config + secrets |
| `deploy/render-manifests.yml` | Token replacement on the manifests repo |
| `deploy/deploy-aks.yml` | Secret, apply, rollout, auto-rollback |
| `deploy/smoke-test.yml` | Post-deploy checks |
| `pipelines/rotate-vault-token.yml` | Scheduled Vault token rotation (~60 days) |
| `examples/apis/sample-api/` | The two CD pipeline files one API needs |
| `examples/k8s-manifests/` | Example app manifests (Deployment, Service, HPA, PDB, ConfigMap, Ingress) |
| `diagrams/cd-aks-pipeline.md` | Flow and promotion diagrams |
| `diagrams/*.drawio` | draw.io diagrams with Azure icons (see the diagram list below) |

### Vault token rotation

`pipelines/rotate-vault-token.yml` runs on a schedule (about every 60 days). For each `vault-<env>` variable group it:
1. creates a new token from the `cd-pipelines` Vault role,
2. checks the new token works,
3. stores it in the variable group as a secret through the Azure DevOps REST API.

The old token isn't revoked; it expires on its own TTL (75 days), so a deploy that's already running is never cut off and a failed rotation never breaks deploys. Any failure posts to the team's Teams channel.

### Prerequisites

- Variable groups `vault-<env>` with `VAULT_ADDR` and `VAULT_TOKEN` (secret).
- Azure service connections per cluster tier, with access to `az aks get-credentials`.
- Shared ADO environments `dev`, `int`, `qa`, `stage`, `perf`, `hotfix`, `prod`, with approval checks on qa through prod.
- AKS kubelet identity granted `AcrPull` on the registry (no image-pull secret needed).
- Agents with `az`, `kubectl`, `kubelogin`, `jq`, `curl`, `python3`.

### Design choices

- **Token replacement over Helm:** manifests stay plain YAML that anyone can read and `kubectl diff`. The trade-off is no packaged releases or `helm rollback`, so rollback uses `kubectl rollout undo`.
- **Vault token in a variable group, rotated every ~60 days:** simple and works with any agent, and rotation limits how long a leaked token stays useful. A stronger option is Vault JWT/OIDC auth with the pipeline's identity, which removes the stored token altogether.
- **Secrets as Kubernetes Secrets at deploy time:** simple, with no extra components in the cluster. The alternative is the Vault Agent injector or Secrets Store CSI driver, which keeps secrets out of etcd and rotates them without a redeploy.
- **Two CD pipelines instead of one:** lower environments can redeploy freely all day, while upper environments only receive builds that passed qa. Splitting them also keeps long prod approvals from holding a lower-pipeline run open.
- **Shared templates for 33 APIs:** environment details are defined once in `pipelines/cd-*.yml`, so a cluster or URL change is one edit instead of 33.
- **Hotfix environment in the main chain:** keeping it identical to prod means a quick fix is always tested on a prod-like environment, without disturbing stage or perf where the next release may be in testing.
- **No `replicas:` in the Deployment:** the HPA owns the replica count, so a deploy never resets scaling.

## Continuous Delivery for Function Apps, Logic Apps, SQL and MongoDB

Each workload has its own CI and CD. The CDs reuse the API model: the same environments, approvals,
lower/upper split and hotfix entry. Function Apps, Logic Apps and MongoDB use two shared pipelines selected by
`workload`; SQL has one pipeline per environment (below):

```
<app>-ci ──► <app>-cd-lower (dev → int → qa✋) ──► <app>-cd-upper (stage✋ → perf✋ → hotfix✋ → prod✋)
hotfix/* CI ─────────────────────────────────────────────────────────────► hotfix✋ → prod✋
```

Inventory on these templates:

| Workload | Count | Pipelines each | Pipelines |
|---|---|---|---|
| APIs → AKS | 33 | CI + lower CD + upper CD | 99 |
| Function Apps | 7 | CI + lower CD + upper CD | 21 |
| Logic Apps | 2 | CI + lower CD + upper CD | 6 |
| MongoDB | 1 | CI + lower CD + upper CD | 3 |
| SQL (core + 2 shards) | 1 | CI + 7 environment CDs | 8 |
| **Total** | | | **137** |

Every one of them is a thin file that points at the shared templates, so a change to a step (for example the Key Vault fetch) is made once.

| Workload | CI artifact | CD job template | Key Vault (`kv-<app>-<env>`) supplies | Target |
|---|---|---|---|---|
| Function App | `functionapp.zip` + `appsettings.json` | `jobs-template-cd-appservice.yml` | secrets for `#{TOKENS}#` in `appsettings.json` | `func-<app>-<env>` |
| Logic App (Standard) | `logicapp.zip` + `appsettings.txt` | `jobs-template-cd-appservice.yml` | secrets for `#{TOKENS}#` in `appsettings.txt` | `logic-<app>-<env>` |
| SQL (core + 2 shards) | `Core.dacpac` + `Shard.dacpac` | `jobs-template-cd-sql.yml` (one pipeline per environment) | target server, database names, deploy login | `<system>-<env>-core`, `-shard0`, `-shard1` |
| MongoDB | `*-collections.yml` + `indexes/*.json` | `jobs-template-cd-mongodb.yml` | target Cosmos DB account, resource group, database | Cosmos DB for MongoDB |

How each CD stage works:
- **Artifact:** `deploy/download-release-artifact.yml` takes the artifact from whichever run triggered the CD (CI, or lower CD for the upper pipeline). The lower CD re-publishes it so the upper CD finds it under the same name, and every CD run is renamed to the CI run name.
- **Function App / Logic App:** Key Vault → replace `#{TOKENS}#` in the app config file (`deploy/replace-config-tokens.yml`; fails on an unresolved token or a missing secret) → apply app settings → zip deploy → state/health check (`deploy/deploy-appservice-zip.yml`). The rendered settings file is deleted as soon as it's applied.
- **SQL (dacpac):** a separate CD pipeline per environment (`pipelines/cd-env-artifact.yml`; `sample-db-cd-dev` → `-int` → `-qa` | `-stage` → `-perf` → `-hotfix` → `-prod`), each triggered by the previous one, with `hotfix/*` CI builds triggering `-hotfix` directly. Every environment pipeline deploys all three databases, one deployment job each. `core` runs in parallel and doesn't wait for the shards; `shard1` starts only after `shard0` succeeds. Each job runs a `DeployReport` first and fails on any possible-data-loss alert, then publishes with `BlockOnPossibleDataLoss` (`deploy/deploy-sql-dacpac.yml`). The server and database names come from Key Vault at run time, so the same pipeline deploys to the right databases in every environment.
- **MongoDB:** the account and database come from Key Vault at run time. The step creates the database if needed, creates new collections with their shard key, updates the index set of existing ones, and checks that every collection exists (`deploy/deploy-cosmos-mongo.yml`).

CI changes made for these CDs:
- **API:** tests run on every build that can be released, the image is built only after they pass, and it is pushed only after the security scan.
- **Function App:** tests run on every build.
- **Function App:** publishes a `release` folder holding `functionapp.zip` and `appsettings.json` (new `configFile` parameter).
- **Logic App:** `appsettings.txt` now reaches the artifact; before, it was moved to staging but never published.
- **MongoDB:** index files are now in the artifact, Node defaults to 20 (16 is end-of-life), and the lint loops skip folders with no `.json` files.
- **SQL:** new `jobs-template-sql.yml`, which builds SDK-style `.sqlproj` projects into dacpacs.

| Path | Purpose |
|---|---|
| `pipelines/cd-lower-artifact.yml`, `pipelines/cd-upper-artifact.yml` | Shared lower/upper CD (Function App, Logic App, MongoDB) |
| `pipelines/cd-env-artifact.yml` | One-environment CD pipeline (SQL: seven pipelines, each triggering the next) |
| `stage-templates/stages-cd-chain-artifact.yml` | Environment chain; builds names from `{app}`/`{env}` patterns |
| `job-templates/jobs-template-cd-appservice.yml` | Function App / Logic App deployment job |
| `job-templates/jobs-template-cd-sql.yml` | One job per database, with `dependsOn` (shard1 after shard0) |
| `job-templates/jobs-template-cd-mongodb.yml` | Cosmos DB for MongoDB deployment job |
| `job-templates/jobs-template-sql.yml` | SQL CI (dacpac) |
| `deploy/download-release-artifact.yml` | Artifact from the triggering run; re-publish for the upper CD |
| `deploy/keyvault-fetch.yml` | Per-environment Key Vault secrets |
| `deploy/replace-config-tokens.yml` | `#{TOKENS}#` → app settings JSON |
| `deploy/deploy-appservice-zip.yml` | App settings, zip deploy, health |
| `deploy/deploy-sql-dacpac.yml` | DeployReport preflight + publish for one database |
| `deploy/deploy-cosmos-mongo.yml` | Collections and indexes |
| `examples/{functionapps,logicapps,mongodb}/<app>/` | `ci.yml`, `cd-lower.yml`, `cd-upper.yml` and sample config per app |
| `examples/sql/sample-db/` | `ci.yml`, `cd-dev.yml` … `cd-prod.yml` (one per environment), Key Vault secret list |

Prerequisites: a Key Vault per app and environment, with the deploy service connection allowed to read
secrets; service connections `sc-azure-nonprod`, `sc-azure-preprod`, `sc-azure-prod`; and a self-hosted
`Linux-Deploy-Pool` in the VNet that can reach the private SQL, Cosmos DB and Key Vault endpoints.

### From Classic release pipelines

The original CD ran as Classic release pipelines. These templates express the same process in YAML:
- release stages become YAML stages;
- pre-deployment approvals become environment checks;
- task groups become step templates;
- Key Vault-linked variable groups become `AzureKeyVault@2` steps;
- cloned per-app release definitions become a thin per-app file.

The result is reviewed in pull requests, versioned in Git, and a change is made once for every app. The full mapping is in `diagrams/platform-overview.drawio`, page 3.

## Diagrams (draw.io, Azure icons)

| File | Pages |
|---|---|
| `platform-overview.drawio` | Solution on one page; all workloads CI → CD → target; Classic → YAML mapping |
| `runtime-architecture.drawio` | Runtime architecture (two active regions, hub-spoke, private endpoints, Front Door, VPN); event flow API → Event Grid → Service Bus queue → Function / Logic App |
| `dotnet-pipeline.drawio` | API CI (4 parallel jobs) |
| `cd-aks-pipeline.drawio` | API CD promotion, per-stage deploy job, Vault token rotation |
| `functionapp-diagram.drawio` | Function App CI; Function App CD |
| `logicapp-diagram.drawio` | Logic App CI; Logic App CD |
| `sql-diagram.drawio` | SQL CI (dacpac); SQL CD (core, shard0 → shard1) |
| `mongodb-diagram.drawio` | MongoDB CI; MongoDB CD |
| `sharedcomponent-diagram.drawio` | How the step, job, stage and pipeline templates fit together |
| `aws-target.drawio` | Proposed AWS runtime; proposed AWS delivery flow |
