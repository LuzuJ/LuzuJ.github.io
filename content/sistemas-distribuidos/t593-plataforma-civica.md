---
title: "T-593 — Plataforma Cívica Electoral Abierta y Motor Determinista COOTAD"
description: "Arquitectura serverless y pipeline offline determinista (PyMuPDF + RapidOCR) que indexa 7,694 listas y 7,690 PDFs oficiales del CNE con trazabilidad exacta por página y cero inferencia LLM."
date: 2026-12-19
weight: 20
tags: ["Serverless", "Python", "React", "TypeScript", "Cloudflare Pages", "OCR", "Data Pipeline", "Civic Tech"]
---

<div class="action-links">
  <a class="action-btn btn-arch" href="https://t-593.pages.dev/" target="_blank" rel="noopener">Abrir Plataforma (Live)</a>
  <a class="action-btn btn-code" href="https://github.com/LuzuJ/T-593" target="_blank" rel="noopener">Repositorio T-593 (GitHub)</a>
</div>

## 1. Problema Técnico: Escala Documental, CORS y Cero Alucinaciones

Consultar los planes de trabajo inscritos ante el **Consejo Nacional Electoral (CNE)** del Ecuador (Proceso Electoral `140` — Seccionales 2027–2031) implica auditar **7,694 listas** y **7,690 documentos PDF** (muchos escaneados como imagen) distribuidos en 24 provincias y 469 organizaciones políticas.

Delegar el contraste normativo a un LLM en tiempo de ejecución introduciría costos variables, latencia impredecible y riesgo de alucinaciones jurídicas. **T-593** resuelve el problema desde primeros principios con una arquitectura **100% determinista, precalculada offline y servida en el borde (Cloudflare Pages)** con costo operativo cero.

## 2. Arquitectura Serverless y Pipeline de Preprocesamiento

```mermaid
flowchart TD
    subgraph Offline ["1. Pipeline Determinista Offline (Python)"]
        CNE["APIs Públicas CNE (Voto Informado / SARE)"] --> Map["Indexación (mapear_planes_cne.py)"]
        Map --> Part["Particionado Territorial por Provincia (24 shards JSON)"]
        Map --> Audit["Extractor + OCR (PyMuPDF + RapidOCR ONNX)"]
        SSOT["Single Source of Truth (reglas_cootad.json)"] --> Audit
        Audit --> Pre["Auditorías Estáticas Particionadas"]
    end

    subgraph Edge ["2. Edge Hosting & Proxy (Cloudflare Pages)"]
        Pre --> Static["Catálogos JSON de Latencia Cero"]
        Proxy["Proxy /cne-plan (_redirects)"] -.->|"Bypass CORS sin backend"| CNE
    end

    subgraph Client ["3. Cliente React + TypeScript (Vite)"]
        Static --> UI["Explorador Territorial SVG + Comparador Lado a Lado"]
        Proxy --> PDF["Visor PDF (pdfjs-dist) + Salto Directo a Página"]
        SSOT --> Fallback["Motor Fallback en Cliente (auditarPlan.ts)"]
        PDF --> Fallback
    end
```

## 3. Decisiones de Arquitectura

### 3.1. Single Source of Truth Legal sin LLM (`reglas_cootad.json`)
* Las reglas léxicas y artículos de la Constitución y el **COOTAD** (Arts. 42, 55, 57, 60, 65 y 261) residen en un único artefacto JSON compartido entre el generador offline en Python y el motor fallback en TypeScript (`src/utils/auditarPlan.ts`).
* Cada propuesta se clasifica de forma auditable y reproducible (*Competencia del cargo*, *Coordinación/Convenio*, *Otro nivel*) con muestreo equilibrado *round-robin* (hasta 24 citas, máximo 3 por materia).

### 3.2. Particionado Territorial y Fallback Híbrido
* En lugar de cargar un monolito JSON de miles de registros en el cliente, `particionar_cne_frontend.py` fragmenta catálogos y auditorías por provincia (`public/data/cne/provincias/{slug}.json`), garantizando cargas instantáneas bajo demanda.
* Para PDFs escaneados sin capa de texto, el pipeline offline ejecuta `PyMuPDF` + `RapidOCR` (`rapidocr_onnxruntime`). Si una lista carece de auditoría estática, el navegador descarga el PDF vía el proxy `/cne-plan` y ejecuta exactamente las mismas reglas localmente con `pdfjs-dist`.

### 3.3. Trazabilidad Exacta por Página
* Cada cita extraída almacena su número de página exacto y enlaza directamente al visor integrado (`VisorPlan.tsx`), renderizando el PDF en canvas bajo demanda en dispositivos móviles para controlar el consumo de memoria.
