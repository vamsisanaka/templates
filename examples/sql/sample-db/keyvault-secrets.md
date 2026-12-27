# Key Vault secrets for sample-db (one vault per environment: kv-sample-db-<env>)

| Secret | Example (qa) | Used by |
|---|---|---|
| `sql-server` | `sql-<system>-qa.database.windows.net` | all three jobs |
| `sql-core-db` | `<system>-qa-core` | Deploy_core |
| `sql-shard0-db` | `<system>-qa-shard0` | Deploy_shard0 |
| `sql-shard1-db` | `<system>-qa-shard1` | Deploy_shard1 (after shard0) |
| `sql-deploy-user` | `sql-deployer` | all three jobs |
| `sql-deploy-password` | (secret) | all three jobs |

Every environment's vault holds the same names with that environment's values, so the CD finds the
right server and databases at run time without per-environment pipeline changes.
