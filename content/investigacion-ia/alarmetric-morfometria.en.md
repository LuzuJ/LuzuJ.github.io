---
title: "AlarMetric — Local-First Geometric Wing Morphometrics Platform"
description: "100% offline scientific PWA unifying tpsUtil, tpsDig2, and MorphoJ in the browser via a zero-dependency (<45 KB) CV/linear algebra engine, zero-copy Web Workers, and local ONNX WASM inference."
date: 2026-12-19
weight: 25
tags: ["Edge AI", "Computer Vision", "ONNX", "WASM", "Web Workers", "Offline-First", "PWA", "Geometric Morphometrics"]
---

<div class="action-links">
  <a class="action-btn btn-arch" href="https://alarmetric.pages.dev/" target="_blank" rel="noopener">Launch Platform (Live)</a>
  <a class="action-btn btn-code" href="https://github.com/LuzuJ/AlarMetric" target="_blank" rel="noopener">AlarMetric Repository (GitHub)</a>
</div>

## 1. Domain Friction: Legacy Desktop Fragmentation & Startup Bloat

Classical insect wing morphometrics forces researchers to juggle legacy desktop tools (`tpsUtil`, `tpsDig2`, `MorphoJ`), manually click calibration rulers on every specimen, and shuttle intermediate files prone to scale drift. Meanwhile, porting computer vision to the browser typically pulls in monolithic `~9 MB` `opencv.wasm` binaries that degrade startup on field hardware.

**AlarMetric** addresses both constraints as a **100% Local-First scientific PWA** deployed on Cloudflare Pages: zero images or biometric matrices ever leave the researcher's machine.

## 2. Local Compute Architecture & Thread Isolation

```mermaid
flowchart TD
    A["Specimen Photo with 1:1 Template & 4x4 Fiducial Markers"] --> B["Web Worker (visionWorker.js)"]
    T["Printable 1:1 Templates (Micro 15x10 / Standard 40x25 / Macro 70x45 mm)"] -.->|"Physical calibration"| A

    subgraph Worker ["Background Thread (Transferable ArrayBuffer - 60 FPS)"]
        B --> C["Integral Adaptive Thresholding (Bradley-Roth O(W·H))"]
        C --> D["Quad Detection + 4x4 Hamming Decoding"]
        D --> E["3x3 DLT Projective Homography (Auto-Scale SCALE = mm/px)"]
        E --> F{"Active .ONNX session?"}
        F -->|"No (Multi-species)"| G["3-Click Affine Anchor + Zhang-Suen Skeletonization (Nodes Degree >= 3)"]
        F -->|"Yes (Specialist)"| H["ONNX Runtime Web Inference (WASM / WebGPU)"]
    end

    G --> I["Digitizer UI (Human-in-the-Loop + 3.5x Loupe)"]
    H --> I
    I --> J["Generalized Procrustes Analysis (GPA) + Tangent Space"]
    J --> K["Allometry Shape ~ ln(CS) + PCA + Regularized CVA (Tikhonov/Jacobi) + LOOCV"]
    K --> L["Thin-Plate Spline Grids + Procrustes ANOVA (Goodall F, ICC, DA/FA)"]
    L --> M["Export: Okabe-Ito PNG, .TPS, .CSV, R (geomorph) Script, .wingmorph.json"]
```

## 3. First-Principles Engineering Decisions

### 3.1. Zero-Dependency CV & Linear Algebra Engine (`< 45 KB`)
Instead of shipping a `~9 MB` `opencv.wasm` runtime for bounded geometric primitives, all required algorithms are implemented directly over typed arrays (`Float64Array` / `Uint8Array`):
* **Automatic Projective Calibration (`src/vision/fiducial.js`):** `4×4` fiducial markers (`6×6` black border, Hamming distance $\ge 2$ under all $90^\circ$ rotations) solve the $8 \times 8$ Direct Linear Transform (`DLT`) system for $H \in \mathbb{R}^{3 \times 3}$ and bilinearly rectify images to fixed metric resolution (`SCALE = mm/px`), with a manual `2-Click Ruler` fallback for legacy microscope images.
* **Topological Venation Magnet (`src/vision/venation.js`):** $O(W \cdot H)$ Bradley-Roth integral adaptive thresholding, Zhang-Suen skeletonization, and Rutovitz crossing-number vein junctions (degree $\ge 3$) running inside a `Web Worker` via zero-copy `Transferable ArrayBuffer` messages to sustain a `60 FPS` interactive canvas.

### 3.2. Pluggable Local `.ONNX` Model Manager (`WASM`)
* `WingLandmarkDetector` integrates `onnxruntime-web` with drag-and-drop support for custom lab models (`YOLOv8-pose` or `U-Net` heatmaps).
* Ships preloaded with an open-source (Apache-2.0, `landmarks.onnx`, `15.2 MB`) 19-landmark *Apis mellifera* specialist (`0.94 px` / `10.9 µm` mean error across 2,704 test wings), gracefully falling back to the deterministic topological engine for arbitrary insect orders.

### 3.3. Numerical Stability in Multivariate Statistics ($p > N$)
Preliminary entomological cohorts frequently have fewer specimens than shape variables ($N - g < 2k - 4$), making the pooled within-group covariance matrix $W$ **mathematically singular**:
1. Projection onto the orthonormal PCA subspace retaining $d \le \min(N - g, 2k - 4)$ positive-variance dimensions.
2. Trace-scaled Tikhonov regularization:
$$W_{\text{reg}} = W + \lambda \frac{\operatorname{tr}(W)}{d} I_d$$
3. Exact symmetric whitening $W_{\text{reg}}^{-1/2}$ via cyclic Jacobi rotations to solve $W_{\text{reg}}^{-1/2} B W_{\text{reg}}^{-1/2} u = \lambda u$ with `LOOCV`, Mahalanobis distances, **Procrustes ANOVA** (Goodall $F$, `ICC` repeatability, `DA`/`FA` asymmetry), and an isolated sandbox for custom researcher scripts.
4. Offline persistence in `IndexedDB` with a compressed `LRU` image cache and one-click exports to `.TPS`, `.CSV`, `R (geomorph)` scripts, and portable `.wingmorph.json` bundles.
