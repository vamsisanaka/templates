## Shared Components Architecture

Templates are layered: **step templates** (one task group each) → **job templates** → **stage/pipeline templates** → the app's own pipeline. Only the .NET job template and the CD templates are built from shared step templates; the Function App, Logic App and MongoDB job templates are self-contained.

```mermaid
graph LR
    subgraph Analysis["analysis/"]
        A1[sonar-scan-dotnet<br/>Sonar prepare]
        A5[sonar-scan-publish<br/>Analyze + Quality Gate]
        A2[linter-swagger-api<br/>Spectral]
        A3[twistlock-scan]
        A4[veracode-scan-dotnet]
    end

    subgraph Build["build/ · other/"]
        B1[build-test-dotnet<br/>NuGet creds, restore,<br/>build, test]
        B2[install-publish-dotnet-<br/>code-coverage]
    end

    subgraph Package["package/"]
        C1[build-image-buildkit + push-image<br/>tag, build; push after the scan]
    end

    subgraph Publish["publish/"]
        D1[publish-build-artifacts]
        D3[publish-dotnet-test-result]
        D2[publish-code-coverage<br/>not used yet]
    end

    subgraph Deploy["deploy/"]
        E1[vault-fetch]
        E2[render-manifests]
        E3[deploy-aks]
        E4[smoke-test]
    end

    subgraph Jobs["job-templates/"]
        J1[jobs-template-dotnet]
        J2[jobs-template-cd-aks]
        J3[functionapp · logicapp · mongodb<br/>self-contained]
    end

    J1 --> A1 & B1 & B2 & D3 & A2 & A5
    J1 --> C1 & A3 & D1
    J1 --> A4
    J2 --> E1 & E2 & E3 & E4

    style A1 fill:#F5A623
    style A5 fill:#F5A623
    style A2 fill:#F5A623
    style A3 fill:#D0021B,color:#fff
    style A4 fill:#D0021B,color:#fff
    style B1 fill:#4A90E2
    style B2 fill:#4A90E2
    style C1 fill:#7ED321
    style D1 fill:#9013FE,color:#fff
    style D2 fill:#9013FE,color:#fff
    style D3 fill:#9013FE,color:#fff
    style E1 fill:#50E3C2
    style E2 fill:#50E3C2
    style E3 fill:#50E3C2
    style E4 fill:#50E3C2
```
