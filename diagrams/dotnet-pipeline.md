## 1. .NET Application Pipeline

`job-templates/jobs-template-dotnet.yml` defines four jobs. A PR runs PRBuild; every other build (`main`, `release.*`, `hotfix/*`) runs BuildTestAnalyze. **ImageBuild waits for whichever test job ran** and starts only if it succeeded. VeracodeScan runs alongside the tests on non-PR builds.

```mermaid
graph TB
    Start([Pipeline triggered]) --> Lane1 & Lane2 & Lane4
    Lane1 & Lane2 -->|tests passed| Lane3

    subgraph Lane1["BuildTestAnalyze job · runs when: NOT a PR"]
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

    subgraph Lane3["ImageBuild job · runs after the tests pass"]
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
        L3Q -->|No| L3A --> L3B --> L3U --> L3C
    end

    subgraph Lane4["VeracodeScan job · runs when: NOT a PR"]
        direction TB
        L4A[🛡️ Restore → Publish → Archive<br/>→ Veracode static scan]
    end

    Lane3 --> Complete([✨ Pipeline complete])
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
- The image is scanned **before** it is pushed, so an image that fails the scan or its tests never reaches the registry.
