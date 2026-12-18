# LangGraph Integration — Case Study Demo

A public case study of a synthetic approval service built with LangGraph and SQLite.

## What went wrong

The host should keep each caller's actions within their permitted state and store consistent approval decisions. Three checks found stored approval state inconsistent with those expectations.

```mermaid
flowchart LR
    App["Synthetic approval service"] --> Cases["Allowed and denied operations"]
    Cases --> State["Check stored state"]
    State --> Result["Three consistency failures"]
```

## What I verified

I compared what the host returned with the state recorded in the sample application. The checks covered allowed and denied actions and state across restarts. The result applies to this host and its test data.

[MatrixBound Case Study Demos](https://github.com/Keedz1Off/MatrixBound-demo)
