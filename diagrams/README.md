# Architecture walkthrough

Read from top to bottom: the whole solution first, then each part in detail. Select an image to see it full size. Editable versions are the `.drawio` files in this folder.

✋ marks a manual approval. Dashed boxes with no icon are third-party tools.

## Start here

### 1. The whole solution

Top: how a change travels from a developer to production. Bottom: what users reach. Every later diagram zooms in on one part of this one.

[![The whole solution](images/platform-overview-0.png)](images/platform-overview-0.png)

## Runtime

### 2. Runtime architecture (Azure)

Follow the numbers ① to ⑩. Blue is user traffic, purple is data, gold is events. The website runs in two active regions; Region A takes the database writes. Data services have no public endpoint.

[![Runtime architecture (Azure)](images/runtime-architecture-0.png)](images/runtime-architecture-0.png)

### 3. Event flow

How an API hands work to a Function App or Logic App. The API only knows its topic, so a new consumer needs a new subscription and queue, not an API change.

[![Event flow](images/runtime-architecture-1.png)](images/runtime-architecture-1.png)

## Delivery

### 4. Every workload, from source to target

Read each row left to right. All five workload types follow the same pattern, which is what lets 137 pipelines share one set of templates.

[![Every workload, from source to target](images/platform-overview-1.png)](images/platform-overview-1.png)

### 5. API build (CI)

Four jobs that build, test, scan and package an API. No image is built until the tests pass, and none is pushed until the scan passes.

[![API build (CI)](images/dotnet-pipeline-0.png)](images/dotnet-pipeline-0.png)

### 6. API release (CD)

The same image moves through seven environments. A hotfix build skips stage and perf, but is still checked in hotfix before prod.

[![API release (CD)](images/cd-aks-pipeline-0.png)](images/cd-aks-pipeline-0.png)

### 7. Inside one API deployment

The steps every environment runs, including what happens when a rollout fails.

[![Inside one API deployment](images/cd-aks-pipeline-1.png)](images/cd-aks-pipeline-1.png)

### 8. Vault token rotation

How the deployment token is replaced on a schedule without interrupting a running deployment.

[![Vault token rotation](images/cd-aks-pipeline-2.png)](images/cd-aks-pipeline-2.png)

### 9. SQL build

Database projects are compiled into dacpac files.

[![SQL build](images/sql-diagram-0.png)](images/sql-diagram-0.png)

### 10. SQL release

One pipeline per environment. `core` deploys on its own; `shard1` waits for `shard0`, so a bad change stops at the first shard. A report blocks possible data loss before anything is published.

[![SQL release](images/sql-diagram-1.png)](images/sql-diagram-1.png)

### 11. Function App build

[![Function App build](images/functionapp-diagram-0.png)](images/functionapp-diagram-0.png)

### 12. Function App release

Secrets come from Key Vault at deploy time and fill the placeholders in the settings file.

[![Function App release](images/functionapp-diagram-1.png)](images/functionapp-diagram-1.png)

### 13. Logic App build

[![Logic App build](images/logicapp-diagram-0.png)](images/logicapp-diagram-0.png)

### 14. Logic App release

Same release pattern as Function Apps.

[![Logic App release](images/logicapp-diagram-1.png)](images/logicapp-diagram-1.png)

### 15. MongoDB build

[![MongoDB build](images/mongodb-diagram-0.png)](images/mongodb-diagram-0.png)

### 16. MongoDB release

Creates missing collections and updates indexes in Cosmos DB.

[![MongoDB release](images/mongodb-diagram-1.png)](images/mongodb-diagram-1.png)

## Template design

### 17. How the templates fit together

Small step templates build jobs, jobs build stages, and stages build pipelines. A fix to one step reaches every pipeline that uses it.

[![How the templates fit together](images/sharedcomponent-diagram-0.png)](images/sharedcomponent-diagram-0.png)

### 18. From Classic releases to YAML

What each part of a Classic release pipeline became.

[![From Classic releases to YAML](images/platform-overview-2.png)](images/platform-overview-2.png)

## AWS target (proposed)

### 19. The same system on AWS

A proposed design that has not been deployed. Grey text names the Azure service each AWS service replaces.

[![The same system on AWS](images/aws-target-0.png)](images/aws-target-0.png)

### 20. The same delivery flow on AWS

Also a proposal. It keeps the environments, approvals and hotfix path, and replaces the stored Vault token with short-lived IAM roles.

[![The same delivery flow on AWS](images/aws-target-1.png)](images/aws-target-1.png)
