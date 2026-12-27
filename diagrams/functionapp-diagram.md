## Function App Pipeline

`job-templates/jobs-template-functionapp-dotnet.yml`: one job, steps in order. Diamonds marked ⚙️ are template parameters, decided when the pipeline is compiled; the others are checked at run time.

```mermaid
graph TB
    Start([Start: code push or PR]) --> SDK[Setup .NET SDK<br/>one version from parameter<br/>default 8.x]
    SDK --> SQ1{⚙️ sonarQubeEnabled<br/>and sonarqube.enableScan?}
    SQ1 -->|Yes| SQPrep[SonarQube Prepare]
    SQ1 -->|No| Clean
    SQPrep --> Clean[dotnet clean]
    Clean --> Restore[dotnet restore<br/>nuget.org + optional feed]
    Restore --> Build[dotnet build<br/>--no-restore]
    Build --> Test1{⚙️ runTests and<br/>PR or develop branch?}
    Test1 -->|Yes| Test[dotnet test<br/>Coverlet coverage, cobertura]
    Test1 -->|No| SQ2
    Test --> SQ2{⚙️ sonarQubeEnabled<br/>and sonarqube.enableScan?}
    SQ2 -->|Yes| SQAnalyze[SonarQube Analyze]
    SQAnalyze --> SQGate[Publish Quality Gate result]
    SQGate --> Publish
    SQ2 -->|No| Publish[dotnet publish<br/>--no-build]
    Publish --> Copy[Copy each function folder<br/>with function.json to staging]
    Copy --> Archive[Create release/functionapp.zip]
    Archive --> Cfg[Copy release/appsettings.json<br/>tokens only, no secrets]
    Cfg --> PR{Pull Request?}
    PR -->|No| PubArt[Publish release folder<br/>functionapp.zip + appsettings.json]
    PR -->|Yes| End
    PubArt --> End([End])

    style SDK fill:#9013FE
    style Clean fill:#4A90E2
    style Restore fill:#4A90E2
    style Build fill:#4A90E2
    style Test fill:#50E3C2
    style SQPrep fill:#F5A623
    style SQAnalyze fill:#F5A623
    style SQGate fill:#F5A623
    style Publish fill:#7ED321
    style Archive fill:#7ED321
    style PubArt fill:#7ED321
    style SQ1 fill:#F8E71C
    style Test1 fill:#F8E71C
    style SQ2 fill:#F8E71C
    style PR fill:#F8E71C
```

**CD:** the CD fills the `#{TOKENS}#` in `appsettings.json` from Key Vault and applies them as app settings before the zip deploy. See `functionapp-diagram.drawio` (page 2) and `job-templates/jobs-template-cd-appservice.yml`.
