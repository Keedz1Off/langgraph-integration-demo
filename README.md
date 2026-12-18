# LangGraph Integration — Case Study Demo

A public case study of a synthetic approval service built with LangGraph and SQLite.

## What went wrong

The host should keep each caller's actions within their permitted state and store consistent approval decisions. Three checks found stored approval state inconsistent with those expectations.

```mermaid
flowchart LR
    Rule(["Approval state"]) --- Allow["Permitted action"]
    Rule --- Deny["Denied action"]
    Allow --> State["Check reply and stored state"]
    Deny --> State
    State --> Result["Three inconsistencies recorded"]
    class Rule boundary
    class Allow normal
    class Deny denied
    classDef boundary fill:#e0e7ff,stroke:#4f46e5,color:#111827,stroke-width:2px
    classDef normal fill:#dcfce7,stroke:#15803d,color:#14532d,stroke-width:2px
    classDef denied fill:#fce7f3,stroke:#be185d,color:#831843,stroke-width:2px
```

## What I verified

I compared what the host returned with the state recorded in the sample application. The checks covered allowed and denied actions and state across restarts. The result applies to this host and its test data.

[MatrixBound Case Study Demos](https://github.com/Keedz1Off/MatrixBound-demo)
