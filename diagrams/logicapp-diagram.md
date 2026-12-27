## Logic App Pipeline

`job-templates/jobs-template-logicapp.yml`: one job. The first step prepares the release config files and fails the build if `appsettings.txt` is missing.

```mermaid
graph TB
    Start([Start: code push or PR]) --> Reset[Reset staging folder<br/>staging/logicapp]
    Reset --> Move1[release/connections-deploy.json<br/>→ connections.json]
    Move1 --> Move2[release/parameters-deploy.json<br/>→ parameters.json]
    Move2 --> Check{release/appsettings.txt<br/>exists?}
    Check -->|No| Error([❌ Build fails])
    Check -->|Yes| MoveApp[Move appsettings.txt<br/>to staging/release]
    MoveApp --> Publish[dotnet publish]
    Publish --> Copy[Copy: **/workflow.json,<br/>connections.json, host.json,<br/>parameters.json]
    Copy --> Archive[Create release/logicapp.zip]
    Archive --> Cleanup[Remove staging/logicapp]
    Cleanup --> PR{Pull Request?}
    PR -->|No| PubArt[Publish release folder<br/>logicapp.zip + appsettings.txt]
    PR -->|Yes| End
    PubArt --> End([End])

    style Reset fill:#9013FE
    style Move1 fill:#9013FE
    style Move2 fill:#9013FE
    style MoveApp fill:#9013FE
    style Publish fill:#4A90E2
    style Copy fill:#9013FE
    style Archive fill:#7ED321
    style Cleanup fill:#9013FE
    style PubArt fill:#7ED321
    style Error fill:#D0021B,color:#fff
    style Check fill:#F8E71C
    style PR fill:#F8E71C
```

**Fixed:** `appsettings.txt` used to be moved to the staging root and never published. It now ships in the release folder with `logicapp.zip`; the CD fills its `#{TOKENS}#` from Key Vault (`logicapp-diagram.drawio`, page 2).
