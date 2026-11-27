 <div align="center">

# Hi, I'm Dragoș Boncan 👋

**Computer Science Graduate · MSc Data Science Student · Software Developer**

Bucharest, Romania

I build software at the intersection of **scientific computing, machine learning, computer vision, and real-time 3D visualization**. I enjoy turning technically challenging ideas into working applications, with an emphasis on measurable results, clear engineering, and open-source development.

[GitHub](https://github.com/Dragos112358) · [LinkedIn](https://www.linkedin.com/in/dragos-eduard-gabriel-boncan-837b1b354/) · [Personal website](https://dragos112358.github.io/)

</div>

---

## Featured Projects

### 🌑 [3D Eclipse Simulator](https://github.com/Dragos112358/Eclipse-Simulator-3D)

An open-source, interactive 3D simulator for solar and lunar eclipses, built with **Unreal Engine 5.7, Cesium for Unreal, C++ and a Python/Skyfield backend powered by JPL DE441**.


<div align="center">

  <a href="https://github.com/Dragos112358/Eclipse-Simulator-3D">
    <img
      src="Hero.png"
      alt="3D Eclipse Simulator - Main application view"
      width="100%">
  </a>

  <br><br>

  <a href="https://github.com/Dragos112358/Eclipse-Simulator-3D">
    <img
      src="Shadow_cone_2026.png"
      alt="Real-time 3D umbra and penumbra shadow cones"
      width="100%">
  </a>

  <br><br>

  <a href="https://github.com/Dragos112358/Eclipse-Simulator-3D">
    <img
      src="Star_night.png"
      alt="Astronomical night sky and star field"
      width="100%">
  </a>

</div>

---

**Key Features**


- Catalogue of **71,264 solar** and **72,272 lunar eclipses**, spanning approximately 30,000 years (13,000 BC–17,000 AD).
- Renders 3D umbra and penumbra cones and their interaction with a **WGS84 ellipsoid**, with geospatial terrain from Cesium.
- Computes solar-eclipse contact times (C1–C4), shadow paths, and city visibility information.
- Includes a lunar-limb elevation model trained on NASA LRO/LOLA data; reported validation RMSE against the gridded DEM: **12.57 m**.
- Contact-time comparisons against Xavier Jubier for three selected total solar eclipses showed a maximum difference of **1.7 seconds** in the documented test cases.

**[Source code](https://github.com/Dragos112358/Eclipse-Simulator-3D)** · **[Trailer](https://www.youtube.com/watch?v=sYdvDpyHnCw)** · **[Full demo](https://www.youtube.com/watch?v=clGfikjfNSE)** · **[Download](https://gabyboncan.gumroad.com/l/txlkbg)** · **[itch.io](https://dragosboncan.itch.io/3d-eclipse-simulator)**

---

### 🌘 [EclipseKit — Python Solar & Lunar Eclipse Toolkit](https://github.com/Dragos112358/EclipseKit)

A modular Python library for **numerical solar and lunar eclipse astronomy**, developed through the extraction and refactoring of the astronomical computation layer behind the 3D Eclipse Simulator.

EclipseKit makes reusable eclipse-calculation capabilities available as an independent Python package for scientific applications, research workflows, notebooks, command-line tools and GIS-oriented processing.

**Key Features:**

- **Solar Eclipse Calculations** — Local eclipse circumstances, C1–C4 contact times, maximum eclipse, magnitude, obscuration, solar altitude and azimuth.
- **Global Shadow Geometry** — Solar-eclipse central paths, umbral and penumbral shadow corridors, WGS84 ellipsoid intersections and geographic exports (GeoJSON, CSV and KML).
- **Lunar Eclipse Calculations** — Penumbral, partial and total eclipse classification, P1/U1/U2/maximum/U3/U4/P4 contacts, and local visibility with moonrise/moonset and horizon-profile support.
- **Independent Besselian Backend** — Calculations from explicitly supplied published Besselian elements, including local circumstances, greatest eclipse and central-line points.
- **Lunar Topography & Limb Modelling** — Provider-neutral lunar-limb interfaces, PDS3/PDS4 DEM support, optional GeoTIFF/JPEG 2000 adapters, tiled access, coordinate-frame transformations and DEM mosaics.
- **Scientific Computing & Validation** — JPL planetary ephemerides, configurable numerical models, uncertainty propagation, observation planning and reproducible comparisons against published astronomical references.

**Technology:** `Python` · `NumPy` · `Skyfield` · `JPL DE440s/DE441` · `WGS84` · `Scientific Computing` · `GIS`

**Python:** 3.10+ · **License:** Apache-2.0 · **Current release:** `0.1.0a1` (Alpha)

**Installation:**

```bash
python -m pip install --pre eclipsekit
```

**[Documentation](https://dragos112358.github.io/EclipseKit/)** · **[PyPI](https://pypi.org/project/eclipsekit/)** · **[GitHub Repository](https://github.com/Dragos112358/EclipseKit)** · **[Discussions](https://github.com/Dragos112358/EclipseKit/discussions)**

---

### ♟️ [AI Chess Bot](https://github.com/Dragos112358/ai-chess-bot)

An **AlphaZero-style chess engine** combining a residual policy-and-value network with **Monte Carlo Tree Search (PUCT)**.

- Trains a PyTorch network on Stockfish-evaluated positions, then exports it to ONNX.
- Runs in the browser using `onnxruntime-web`, with WebGPU and WASM fallback; inference runs in a Web Worker.
- Includes a desktop application for training, match arenas, model comparisons, and strength testing against Stockfish.
- Documents benchmark results and their limitations, including the uncertainty of Elo estimates from the current match sample.

**[Repository](https://github.com/Dragos112358/ai-chess-bot)** · **[Play in browser](https://dragos112358.github.io/ai-chess-bot/)**

### 🖼️ [Canny-Core — Parallel Edge Detection](https://github.com/Dragos112358/Canny-Core)

An implementation and performance-study project exploring the **Canny edge-detection algorithm**, from a serial baseline to parallel variants.

- Implementations using **CUDA, OpenMP, Pthreads, MPI**, and hybrid MPI + OpenMP.
- Covers the main Canny stages: Gaussian smoothing, Sobel gradients, non-maximum suppression, double thresholding, and hysteresis edge tracking.
- Includes profiling scripts and comparative performance analysis across implementations.

**[Repository](https://github.com/Dragos112358/Canny-Core)**

---

## Technical Interests & Tools

**Languages**  
`C++` · `Python` · `C`, `Java`, `Matlab`, `.NET` · `HTML/CSS`, `Assembly`

**Machine Learning & AI**  
`PyTorch` · `ONNX` · `Neural Networks` · `Monte Carlo Tree Search`

**Scientific & Geospatial Computing**  
`Skyfield` · `JPL DE441` · `Cesium for Unreal` · `WGS84` · `Numerical Geometry`

**Parallel & High-Performance Computing**  
`OpenMP` · `MPI` · `Pthreads` · `Profiling`

**3D & Interactive Applications**  
`Unreal Engine 5` · `Real-Time Rendering` · `Scientific Visualization`

---

## Education & Recognition

- **MSc Data Science** — National University of Science and Technology POLITEHNICA Bucharest *(currently pursuing)*
- **BSc Computer Science** — National University of Science and Technology POLITEHNICA Bucharest
- **Honorable Mention** — Student scientific session, May 2026, for the eclipse-simulation project.

---

## Contact & Links

- **GitHub:** [@Dragos112358](https://github.com/Dragos112358)
- **LinkedIn:** [Dragoș Boncan](https://www.linkedin.com/in/dragos-eduard-gabriel-boncan-837b1b354/)
- **Website:** [dragos112358.github.io](https://dragos112358.github.io/)

*Interested in scientific software, computational astronomy, machine learning, parallel computing, and real-time visualization. Open to constructive feedback, technical discussions, and collaboration.*