---
title: "SERINDPET — Migración ERP Legacy y Optimización de Consultas SQL"
description: "Migración de plataforma ERP legacy en C# hacia arquitectura Node.js (Next.js / Express + SQL Server) con pipelines CI/CD y reducción del 83% en latencia de consultas críticas."
date: 2026-12-19
weight: 60
tags: ["Node.js", "Next.js", "Express", "SQL Server", "C#", "CI/CD", "GitHub Actions", "Azure DevOps", "Performance"]
---

## 1. Fricción del Sistema Legacy y Cuellos de Botella

El ERP heredado en **C#** acumulaba acoplamiento fuerte entre capa de presentación, lógica de negocio y consultas relacionales sin indexación adecuada sobre **SQL Server**, provocando tiempos de carga superiores a **3 segundos** en pantallas operativas críticas y despliegues manuales propensos a regresiones.

## 2. Arquitectura de Migración y Optimización

```mermaid
flowchart LR
    Legacy["ERP Legacy (C# Monolítico)"] -.->|"Migración Incremental"| Stack["Node.js (Next.js + Express)"]
    Stack --> Cache["Diccionarios / Tablas Hash en Memoria O(1)"]
    Cache --> SQL[("SQL Server + Índices Compuestos")]
    CI["CI/CD (GitHub Actions + Azure DevOps)"] --> Stack
```

### 2.1. Re-arquitectura de Stack y CI/CD
* Migración del sistema hacia **Node.js** (**Next.js** / **Express**) conectado a **SQL Server**, desacoplando contratos API de la interfaz operativa.
* Automatización de integración y entrega continua mediante pipelines en **GitHub Actions** y **Azure DevOps**.

### 2.2. Reducción de Latencia (~83%)
* Reemplazo de búsquedas anidadas $O(N \cdot M)$ y cruces repetitivos por **tablas hash / diccionarios en memoria** ($O(1)$) combinados con ajuste de **índices SQL** sobre columnas de filtrado frecuente.
* Resultado medido: reducción del tiempo de carga de **`> 3 s` a `< 0.5 s`** (~83% menos latencia).
