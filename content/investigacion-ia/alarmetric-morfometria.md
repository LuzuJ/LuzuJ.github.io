---
title: "AlarMetric — Plataforma Local-First de Morfometría Geométrica Alar"
description: "PWA científica 100% offline que unifica tpsUtil, tpsDig2 y MorphoJ en el navegador mediante visión por computadora sin dependencias (<45 KB), Web Workers con copia cero y modelos ONNX en WASM."
date: 2026-12-19
weight: 25
tags: ["Edge AI", "Computer Vision", "ONNX", "WASM", "Web Workers", "Offline-First", "PWA", "Geometric Morphometrics"]
---

<div class="action-links">
  <a class="action-btn btn-arch" href="https://alarmetric.pages.dev/" target="_blank" rel="noopener">Abrir Plataforma (Live)</a>
  <a class="action-btn btn-code" href="https://github.com/LuzuJ/AlarMetric" target="_blank" rel="noopener">Repositorio AlarMetric (GitHub)</a>
</div>

## 1. Fricción del Dominio: Fragmentación y Sobrecarga en Morfometría

El flujo clásico de morfometría geométrica en entomología exige alternar entre herramientas de escritorio heredadas (`tpsUtil`, `tpsDig2`, `MorphoJ`), calibrar manualmente cada fotografía con reglas externas y transferir archivos intermedios propensos a desalineación de escala. Al mismo tiempo, portar visión por computadora al navegador suele implicar binarios monolíticos como `opencv.wasm` (`~9 MB`) que penalizan el arranque en campo.

**AlarMetric** resuelve ambos cuellos de botella como una **PWA científica 100% Local-First** desplegada en Cloudflare Pages: ninguna imagen ni matriz biométrica abandona el dispositivo del investigador.

## 2. Arquitectura de Cómputo Local y Aislamiento de Hilo

```mermaid
flowchart TD
    A["Fotografía con Plantilla 1:1 y 4 Marcadores Fiduciales 4x4"] --> B["Web Worker (visionWorker.js)"]
    T["Plantillas Imprimibles 1:1 (Micro 15x10 / Estándar 40x25 / Macro 70x45 mm)"] -.->|"Calibración física"| A

    subgraph Worker ["Hilo Secundario (Transferable ArrayBuffer - 60 FPS)"]
        B --> C["Umbralización Adaptativa Integral (Bradley-Roth O(W·H))"]
        C --> D["Detección de Cuadriláteros + Decodificación Hamming 4x4"]
        D --> E["Homografía Proyectiva DLT 3x3 (Auto-Escala SCALE = mm/px)"]
        E --> F{"¿Modelo .ONNX activo?"}
        F -->|"No (Multi-especie)"| G["Anclaje Afín 3 clics + Esqueletización Zhang-Suen (Nodos Grado >= 3)"]
        F -->|"Sí (Especialista)"| H["Inferencia ONNX Runtime Web (WASM / WebGPU)"]
    end

    G --> I["UI Digitalizador (Human-in-the-Loop + Lupa 3.5x)"]
    H --> I
    I --> J["Superposición Generalizada de Procrustes (GPA) + Espacio Tangente"]
    J --> K["Alometría Forma ~ ln(CS) + PCA + CVA Regularizado (Tikhonov/Jacobi) + LOOCV"]
    K --> L["Grillas Thin-Plate Spline + Procrustes ANOVA (Goodall F, ICC, DA/FA)"]
    L --> M["Exportación: PNG Okabe-Ito, .TPS, .CSV, Script R (geomorph), .wingmorph.json"]
```

## 3. Decisiones de Ingeniería desde Primeros Principios

### 3.1. Motor de Visión y Álgebra Lineal sin Dependencias (`< 45 KB`)
En lugar de descargar `opencv.wasm` (`~9 MB`) para primitivas geométricas acotadas, los algoritmos exactos se implementaron directamente sobre arreglos tipados (`Float64Array` / `Uint8Array`):
* **Calibración Proyectiva Automática (`src/vision/fiducial.js`):** Marcadores fiduciales `4×4` con borde `6×6` y distancia de Hamming $\ge 2$ frente a rotaciones de $90^\circ$. Se resuelve el sistema lineal $8 \times 8$ de la Transformación Lineal Directa (`DLT`) para obtener $H \in \mathbb{R}^{3 \times 3}$ y rectificar bilinealmente la imagen a resolución métrica fija (`SCALE = mm/px`), con fallback manual de `Regla (2 clics)` para microfotografías heredadas.
* **Imán Venal Topológico (`src/vision/venation.js`):** Umbralización adaptativa integral de Bradley-Roth en $O(W \cdot H)$, adelgazamiento topológico de Zhang-Suen y detección de uniones venales (nodos Rutovitz de grado $\ge 3$) ejecutados en `Web Worker` con transferencia de memoria de copia cero (`Transferable ArrayBuffer`) para sostener `60 FPS` en la interfaz.

### 3.2. Gestor Pluggable de Modelos `.ONNX` Locales (`WASM`)
* El detector (`WingLandmarkDetector`) integra `onnxruntime-web` con carga *drag & drop* para modelos propios de laboratorio (`YOLOv8-pose` o heatmaps `U-Net`).
* Incluye preinstalado un especialista open-source (Apache-2.0, `landmarks.onnx`, `15.2 MB`) de 19 landmarks para *Apis mellifera* (error medio de `0.94 px` / `10.9 µm` en test split de 2,704 alas), degradando limpiamente al motor topológico determinista para cualquier otro orden de insectos (dípteros, himenópteros, etc.).

### 3.3. Estabilidad Numérica en Estadística Multivariada ($p > N$)
En muestreos entomológicos preliminares es común operar con menos especímenes que dimensiones de forma ($N - g < 2k - 4$), haciendo que la matriz de covarianza intra-grupo $W$ sea **matemáticamente singular**:
1. Proyección previa al subespacio ortonormal de PCA reteniendo $d \le \min(N - g, 2k - 4)$ dimensiones con varianza positiva.
2. Regularización de Tikhonov proporcional a la traza media:
$$W_{\text{reg}} = W + \lambda \frac{\operatorname{tr}(W)}{d} I_d$$
3. Blanqueo simétrico exacto $W_{\text{reg}}^{-1/2}$ mediante rotaciones cíclicas de Jacobi, resolviendo $W_{\text{reg}}^{-1/2} B W_{\text{reg}}^{-1/2} u = \lambda u$ con validación cruzada `LOOCV`, distancias de Mahalanobis, **Procrustes ANOVA** (Goodall $F$, repetibilidad `ICC`, asimetría `DA`/`FA`) y sandbox aislado para scripts del investigador.
4. Persistencia offline en `IndexedDB` con caché `LRU` comprimido y exportación directa a `.TPS`, `.CSV`, script `R (geomorph)` y proyectos portables `.wingmorph.json`.
