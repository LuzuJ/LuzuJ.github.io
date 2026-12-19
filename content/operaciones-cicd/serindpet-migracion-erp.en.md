---
title: "SERINDPET — Legacy ERP Migration & SQL Query Optimization"
description: "Migration of a legacy C# ERP platform to a Node.js stack (Next.js / Express + SQL Server) with CI/CD pipelines and ~83% latency reduction on critical queries."
date: 2026-12-19
weight: 60
tags: ["Node.js", "Next.js", "Express", "SQL Server", "C#", "CI/CD", "GitHub Actions", "Azure DevOps", "Performance"]
---

## 1. Legacy Friction & Query Bottlenecks

The legacy **C#** ERP suffered from tight coupling across UI, domain logic, and unindexed **SQL Server** queries, causing **>3s** load times on critical operational views alongside error-prone manual deployments.

## 2. Migration & Performance Architecture

```mermaid
flowchart LR
    Legacy["Legacy ERP (Monolithic C#)"] -.->|"Incremental Migration"| Stack["Node.js (Next.js + Express)"]
    Stack --> Cache["In-Memory Hash Maps / Dictionaries O(1)"]
    Cache --> SQL[("SQL Server + Tuned Composite Indexes")]
    CI["CI/CD (GitHub Actions + Azure DevOps)"] --> Stack
```

### 2.1. Stack Modernization & Automated CI/CD
* Migrated core workflows to **Node.js** (**Next.js** / **Express**) backed by **SQL Server**, isolating API contracts from operational views.
* Established automated build, test, and deployment pipelines across **GitHub Actions** and **Azure DevOps**.

### 2.2. Latency Reduction (~83%)
* Replaced repeated relational lookups and $O(N \cdot M)$ joins with **in-memory hash maps / dictionaries** ($O(1)$) paired with targeted **SQL index tuning**.
* Measured impact: reduced view load times from **`>3s` to `<0.5s`** (~83% latency reduction).
