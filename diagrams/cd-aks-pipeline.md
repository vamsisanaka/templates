## CD Pipeline: CI → Vault → AKS

### End-to-end flow

```mermaid
graph LR
    subgraph CI["CI pipeline (app repo)"]
        B[Build & Test] --> S[Sonar / Veracode]
        S --> I[Build image<br/>BuildKit]
        I --> T[Twistlock scan]
        T --> P[Push to ACR<br/>tag = version-buildId]
    end

    P -- "pipeline-resource trigger<br/>(run name = image tag)" --> CD

    subgraph CD["CD pipeline (per app)"]
        direction TB
        V[🔐 Vault<br/>config + secrets<br/>per env]
        R[📝 Render manifests<br/>from k8s-manifests repo]
        D[🚀 Deploy to AKS<br/>Secret + apply + rollout]
        K[✅ Smoke test]
        V --> R --> D --> K
    end

    Vault[(HashiCorp Vault<br/>KV v2)] -.-> V
    Repo[(k8s-manifests repo)] -.-> R
    D --> AKS[(AKS cluster)]
    AKS -. metrics .-> Graf[Prometheus → Grafana]
    AKS -. logs .-> Spl[Splunk]
```

### Promotion (sequential, nothing in parallel)

```mermaid
graph LR
    CI[CI<br/>main / release.*] --> dev
    subgraph Lower["Lower CD pipeline"]
        dev --> int --> qa{{"🛂 qa"}}
    end
    qa -- "triggers upper CD" --> stage
    subgraph Upper["Upper CD pipeline"]
        stage{{"🛂 stage"}} --> perf{{"🛂 perf"}} --> hotfix{{"🛂 hotfix"}} --> prod{{"🛂 prod"}}
    end
    HF[CI<br/>hotfix/*] -. "prod issue:<br/>skips stage & perf" .-> hotfix
```

### Inside each environment stage

| Step | Template | What it does | Fails the stage when |
|---|---|---|---|
| Approval | ADO environment check | Pauses qa, stage, perf, hotfix and prod until approved | Approval rejected or timed out |
| Vault | `deploy/vault-fetch.yml` | Reads `<app>/<env>/config` and `<app>/<env>/secrets` with the Vault token | Vault unreachable, path missing |
| Render | `deploy/render-manifests.yml` | Fills `#{TOKENS}#` from the image tag + Vault config, publishes rendered files | Any token left unresolved |
| Deploy | `deploy/deploy-aks.yml` | Creates `<app>-secrets`, applies manifests, waits for rollout | Rollout doesn't finish in time → automatic `rollout undo` |
| Smoke | `deploy/smoke-test.yml` | Health check with retries, then API checks from `smoke-checks.txt` | Any check returns the wrong status |
