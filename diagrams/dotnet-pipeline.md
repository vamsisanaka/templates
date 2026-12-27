## 1. .NET Application Pipeline

`job-templates/jobs-template-dotnet.yml` defines four jobs. They have no `dependsOn`, so **they run in parallel**, and **each job decides for itself** whether to run from its own condition. More than one job runs on every build: a PR runs PRBuild + ImageBuild; a develop-branch build runs BuildTestAnalyze + ImageBuild + VeracodeScan.

```mermaid
graph TB
    Start([Pipeline triggered]) --> Lane1 & Lane2 & Lane3 & Lane4

    subgraph Lane1["BuildTestAnalyze job · runs when: NOT a PR and branch = develop"]
        direction TB
        L1A[📊 SonarQube Prepare]
        L1B[⚙️ Build & Test .NET<br/>NuGet creds → Restore → Build → Test]
        L1C[📈 Install & Publish<br/>Code Coverage]
        L1D[✅ Publish Test Results]
        L1E[📄 Swagger Lint<br/>Spectral]
        L1F[📊 SonarQube Analyze +<br/>Quality Gate]
        L1A --> L1B --> L1C --> L1D --> L1E --> L1F
    end

    subgraph Lane2["PRBuild job · runs when: Pull Request"]
        direction TB
        L2A[📊 SonarQube Prepare]
        L2B[⚙️ Build & Test .NET<br/>NuGet creds → Restore → Build → Test]
        L2C[📈 Install & Publish<br/>Code Coverage]
        L2D[✅ Publish Test Results]
        L2E[📄 Swagger Lint<br/>Spectral]
        L2F[📊 SonarQube Analyze +<br/>Quality Gate]
        L2A --> L2B --> L2C --> L2D --> L2E --> L2F
    end

    subgraph Lane3["ImageBuild job · runs on every build"]
        direction TB
        L3T[🏷️ Image Tagging<br/>release.* → releaseVersion<br/>other branches → dev]
        L3Q{Pull Request?}
        L3P[🔨 PR image build<br/>tag pr-&lt;number&gt;<br/>not pushed]
        L3A[🔨 BuildKit build<br/>cache from :latest]
        L3U[📤 Push to registry<br/>:&lt;version&gt;-&lt;buildId&gt; and :latest]
        L3B[🔒 Twistlock scan<br/>if twistlock.enableScan]
        L3C[📦 Publish build artifacts<br/>release folder]
        L3T --> L3Q
        L3Q -->|Yes| L3P
        L3Q -->|No| L3A --> L3U --> L3B --> L3C
    end

    subgraph Lane4["VeracodeScan job · runs when: NOT a PR"]
        direction TB
        L4A[🛡️ Restore → Publish → Archive<br/>→ Veracode static scan]
    end

    Lane1 --> Complete([✨ Pipeline complete])
    Lane2 --> Complete
    Lane3 --> Complete
    Lane4 --> Complete

    style L1A fill:#F5A623,stroke:#333,stroke-width:2px
    style L1F fill:#F5A623,stroke:#333,stroke-width:2px
    style L2A fill:#F5A623,stroke:#333,stroke-width:2px
    style L2F fill:#F5A623,stroke:#333,stroke-width:2px
    style L1B fill:#4A90E2,stroke:#333,stroke-width:2px
    style L2B fill:#4A90E2,stroke:#333,stroke-width:2px
    style L3A fill:#4A90E2,stroke:#333,stroke-width:2px
    style L3P fill:#4A90E2,stroke:#333,stroke-width:2px
    style L3U fill:#7ED321,stroke:#333,stroke-width:2px
    style L3B fill:#D0021B,stroke:#333,stroke-width:2px,color:#fff
    style L4A fill:#D0021B,stroke:#333,stroke-width:2px,color:#fff
    style L3C fill:#7ED321,stroke:#333,stroke-width:2px
    style L3Q fill:#F8E71C,stroke:#333,stroke-width:2px
    style Start fill:#9013FE,stroke:#333,stroke-width:2px,color:#fff
    style Complete fill:#9013FE,stroke:#333,stroke-width:2px,color:#fff
```

**Notes**
- Steps inside BuildTestAnalyze and PRBuild also check feature variables: `sonarqube.enableScan`, `dotnetUnitTest.enable` and `swaggerLinter.enable`.
- The image is pushed **before** the Twistlock scan, and ImageBuild doesn't wait for the test jobs. A vulnerable image, or one whose tests failed, can still reach the registry. Moving the scan before the push and adding `dependsOn: BuildTestAnalyze` to ImageBuild would close both gaps.
