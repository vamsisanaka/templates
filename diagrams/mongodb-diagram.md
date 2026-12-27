## MongoDB Pipeline

`job-templates/jobs-template-mongodb.yml`: one job, steps run one after another.

```mermaid
graph TB
    Start([Start: code push or PR]) --> Node[Setup Node.js<br/>parameter, default 20.x]
    Node --> JsonLint[Install jsonlint<br/>npm install -g jsonlint]
    JsonLint --> Collections[Lint collections<br/>*.json in working dir]
    Collections --> Indexes[Lint indexes<br/>indexes/*.json]
    Indexes --> PR{Pull Request?}
    PR -->|Yes| End([End])
    PR -->|No| Copy[Copy files:<br/>**/*-collections.yml<br/>**/indexes/*.json<br/>**/workflow.json]
    Copy --> Publish[Publish MongoDB artifacts]
    Publish --> End

    style Node fill:#9013FE
    style JsonLint fill:#9013FE
    style Collections fill:#F5A623
    style Indexes fill:#F5A623
    style Copy fill:#4A90E2
    style Publish fill:#7ED321
    style PR fill:#F8E71C
```

**Changed:** default Node 16 (end-of-life) → 20.x; index files now ship in the artifact; lint loops skip cleanly when a folder has no `.json` files. CD: `mongodb-diagram.drawio` (page 2).
