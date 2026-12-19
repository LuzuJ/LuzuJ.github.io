---
title: "T-593 — Open Civic Electoral Platform & Deterministic COOTAD Engine"
description: "Serverless architecture and deterministic offline Python pipeline (PyMuPDF + RapidOCR) indexing 7,694 candidate lists and 7,690 official CNE PDFs with page-exact traceability and zero runtime LLM inference."
date: 2026-12-19
weight: 20
tags: ["Serverless", "Python", "React", "TypeScript", "Cloudflare Pages", "OCR", "Data Pipeline", "Civic Tech"]
---

<div class="action-links">
  <a class="action-btn btn-arch" href="https://t-593.pages.dev/" target="_blank" rel="noopener">Launch Platform (Live)</a>
  <a class="action-btn btn-code" href="https://github.com/LuzuJ/T-593" target="_blank" rel="noopener">T-593 Repository (GitHub)</a>
</div>

## 1. Engineering Problem: Document Scale, CORS & Zero Hallucinations

Auditing official campaign manifestos filed with Ecuador's **National Electoral Council (CNE)** (Electoral Process `140` — 2027–2031 Local Elections) spans **7,694 candidate lists** and **7,690 PDF documents** (many scanned as raw images) across 24 provinces and 469 political organizations.

Delegating statutory compliance checks to a runtime LLM introduces variable API costs, unpredictable latency, and legal hallucination risk. **T-593** solves this from first principles with a **100% deterministic, offline-precomputed pipeline served at the edge (Cloudflare Pages)** at zero operating cost.

## 2. Serverless Architecture & Preprocessing Pipeline

```mermaid
flowchart TD
    subgraph Offline ["1. Deterministic Offline Pipeline (Python)"]
        CNE["Public CNE APIs (Voto Informado / SARE)"] --> Map["Indexer (mapear_planes_cne.py)"]
        Map --> Part["Provincial Territorial Sharding (24 JSON shards)"]
        Map --> Audit["Text Extractor + OCR (PyMuPDF + RapidOCR ONNX)"]
        SSOT["Single Source of Truth (reglas_cootad.json)"] --> Audit
        Audit --> Pre["Precomputed Static Audits"]
    end

    subgraph Edge ["2. Edge Hosting & Proxy (Cloudflare Pages)"]
        Pre --> Static["Zero-Latency Sharded JSON Catalogs"]
        Proxy["/cne-plan Proxy (_redirects)"] -.->|"Serverless CORS bypass"| CNE
    end

    subgraph Client ["3. React + TypeScript Client (Vite)"]
        Static --> UI["SVG Territorial Explorer + Side-by-Side Comparator"]
        Proxy --> PDF["PDF Viewer (pdfjs-dist) + Page-Exact Jump"]
        SSOT --> Fallback["Client Fallback Engine (auditarPlan.ts)"]
        PDF --> Fallback
    end
```

## 3. Architectural Decisions

### 3.1. Zero-LLM Legal Single Source of Truth (`reglas_cootad.json`)
* Lexical rules and statutory mappings from Ecuador's Constitution and **COOTAD** (Arts. 42, 55, 57, 60, 65, and 261) live in a single JSON artifact consumed identically by the offline Python generator and the browser TypeScript fallback (`src/utils/auditarPlan.ts`).
* Proposals are classified deterministically (*Within mandate*, *Requires coordination*, *Other government tier*) using balanced round-robin sampling (up to 24 citations, max 3 per topic).

### 3.2. Territorial Sharding & Hybrid Client Fallback
* Rather than shipping a monolithic multi-megabyte catalog, `particionar_cne_frontend.py` partitions indices and audits by province (`public/data/cne/provincias/{slug}.json`) for instant on-demand loading.
* Scanned image-only PDFs are processed offline via `PyMuPDF` + `RapidOCR` (`rapidocr_onnxruntime`). Whenever a static audit is absent, the browser fetches the PDF through the `/cne-plan` edge proxy and executes the exact same rule engine client-side via `pdfjs-dist`.

### 3.3. Page-Exact Traceability
* Every extracted quote stores its exact page number and deep-links into the integrated viewer (`VisorPlan.tsx`), using on-demand canvas pagination on mobile devices to bound memory usage.
