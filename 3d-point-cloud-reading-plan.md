# 3D Point Clouds from SAR: Reading Plan

## Goal

Generate 3D point clouds from SAR data. This requires understanding how SAR phase encodes 3D geometry, how image formation algorithms sample spatial frequency space, and how multi-pass or multi-baseline techniques extract elevation information.

## Prerequisites Assumed

General signal processing background: Fourier transforms, matched filtering, linear FM (chirp) waveforms, sampling theory, and spectral estimation.

---

## Reading Plan

### 1. SAR Signal Properties and the 2D Signal Model

**Read:** Cumming & Wong, Chapter 5 — *SAR Signal Properties* (pp. 169–213)

**Why this is first:** Before learning any SAR algorithm, you need to understand what SAR raw data actually looks like. This chapter derives the 2D signal model in range and azimuth, shows how target range varies with platform motion (range cell migration), and establishes the point target response. Most importantly, it explains how **phase** is encoded in SAR data — and phase is the carrier of all 3D information. Without this foundation, the processing algorithms that follow are just recipes without meaning.

#### Sections

- 5.1 Signal Properties in the Low Squint Case
- 5.2 Spectrum in the Range Doppler Domain
- 5.3 Spectrum in the Two-Dimensional Frequency Domain
- 5.4 Range Cell Migration
- 5.5 Secondary Range Compression
- 5.6 Antenna Pattern
- 5.7 Preprocessing
  - 5.7.1 Valid Data
  - 5.7.2 Prelude to SAR Processing Algorithms
  - 5.7.3 Time Domain Matched Filtering
  - 5.7.4 Real-Time Presummed Azimuth Radar Images
  - 5.7.5 Unfocused SAR
  - 5.7.6 Moving to the SAR Processing Algorithms
- 5.8 Summary

---

### 2. SAR Geometry and the Phase Equation

**Read:** Carrara, Goodman & Majewski, Chapter 2 — *Synthetic Aperture Radar Fundamentals* (pp. 9–78)

**Why this comes second:** Cumming Ch 5 gives you the signal model; Carrara Part 2 gives you the **geometric** intuition. It derives the signal phase equation from first principles — the relationship between sensor position, target position, and measured phase. This is the equation that makes 3D reconstruction possible: if you understand how a target's 3D coordinates map to phase measurements across different collection geometries, you understand the physics behind InSAR and tomographic SAR. This part also covers ISAR (inverse SAR), which reinforces the duality between sensor motion and target geometry.

#### Topics Covered

- SAR system overview
- Imaging considerations
- Pulse compression and range resolution
- Synthetic aperture technique for azimuth resolution
- SAR coherence requirements
- Signal phase equation
- Inverse SAR (ISAR)
- SAR sensor parametric design

---

### 3. Range-Doppler Algorithm

**Read:** Cumming & Wong, Chapter 6 — *The Range Doppler Algorithm* (pp. 225–277)

**Why this comes third:** The Range-Doppler algorithm is the most widely used SAR image formation algorithm and the easiest to understand. It processes range and azimuth sequentially, making each step transparent. Understanding it gives you a concrete, end-to-end picture of how raw phase history data becomes a focused SAR image. It also makes the limitations clear — approximations in handling range cell migration — which motivates the more exact algorithms that follow. You need to understand conventional image formation before you can extend it to 3D.

#### Sections

- 6.1 Introduction
- 6.2 Algorithm Overview
- 6.3 RDA in the Low Squint Case
  - 6.3.1 Raw Radar Signal Data (Raw Data)
  - 6.3.2 Range Compression
  - 6.3.3 Azimuth Fourier Transform
  - 6.3.4 Range Cell Migration Correction (RCMC)
  - 6.3.5 Azimuth Compression
  - 6.3.6 Look Summation
  - 6.3.7 Example of a Low Squint RADARSAT-1 Image
- 6.4 The High Squint Case
  - 6.4.1 Modifications to Handle Squint
  - 6.4.2 Implementation of the RDA for High Squint
  - 6.4.3 SRC Options Needed for Satellite and Airborne Cases
  - 6.4.4 SRC Simulation Experiments
  - 6.4.5 A Brief Airborne Radar Image Example
- 6.5 Multilook Processing
- 6.6 Frequency and Time Relationship of Looks
  - 6.6.1 Look Bandwidth, Detection, and Summation
  - 6.6.2 Registered Number of Looks
  - 6.6.3 An Example of Multilook Processing
  - 6.6.4 SN Rate Effect
  - 6.6.5 Multilook Processed Image
- 6.7 Prelude to SAR Processing Algorithms
  - Appendix 5A: Range/Azimuth Coupling
  - Appendix 6A: A Note on the Azimuth FM Rate
  - Appendix 6B: Generalized Interpolation from Stein
  - Appendix 6C: Approximate Signal Representations

---

### 4. Polar Format Algorithm

**Read:** Carrara, Goodman & Majewski, Chapter 3 — *Spotlight SAR and Polar Format Algorithm* (pp. 79–131)

**Why this comes fourth:** The Polar Format Algorithm (PFA) is the key conceptual bridge to 3D. Unlike Range-Doppler, PFA explicitly models SAR data collection as **sampling a 2D slice through a 3D spatial frequency space** (the Fourier transform of the scene reflectivity). Each radar pulse samples along a radial line in this space, and the collection aperture sweeps out a polar annulus. This framing generalizes naturally to 3D: with multiple passes at different elevation angles, you sample a 3D volume of spatial frequencies, and an inverse 3D FFT yields a 3D point cloud. This is the theoretical core of tomographic SAR. Understanding PFA's geometric model is essential.

#### Topics Covered

- Scope of processing task
- Polar format overview
- Polar data storage as a two-dimensional signal
- Correction for non-planar motion
- Polar format algorithm limitations
- Taylor series expansion procedures
- Phase of image pixels
- Image geometric distortion
- Image focus error equations
- Displacements and absolute positioning

---

### 5. Digital Polar Format Processing

**Read:** Carrara, Goodman & Majewski, Chapter 4 — *Digital Polar Format Processing* (pp. 133–193)

**Why this comes fifth:** Part 3 gives you the theory; Part 4 gives you the implementation. It covers polar-to-rectangular interpolation (the practical bottleneck of PFA), subpatch processing for wide scenes, and image distortion correction. These same interpolation and resampling challenges reappear in 3D — when you extend PFA to tomographic processing, you'll need to resample a 3D polar grid onto a Cartesian grid. Understanding the 2D case first makes the 3D extension manageable.

#### Topics Covered

- Sampling rate conversion
- Polyphase filters
- Polar interpolation
- Image scale factors
- Image distortion correction
- Signal history projections
- Stabilized scene polar interpolation
- Subpatch processing and mosaicking

---

### 6. Phase Errors and Their Effects

**Read:** Carrara, Goodman & Majewski, Chapter 5 — *Phase Errors* (pp. 195–231)

**Why this comes sixth:** 3D SAR techniques (InSAR, TomoSAR) extract geometric information entirely from **phase differences** between observations. Phase errors that are tolerable for 2D imaging become catastrophic for 3D reconstruction — a fraction of a wavelength of uncompensated phase error can shift an elevation estimate by meters. This part classifies phase error sources (motion measurement errors, atmospheric effects, platform vibration) and quantifies their impact. You need to understand what corrupts phase before you can build a system that preserves it well enough for 3D.

#### Topics Covered

- Classification of phase error
- Management of phase error
- Magnitude of phase error
- Requirements on practical SAR motion sensor
- Moving target effects

---

### 7. Autofocus Techniques

**Read:** Carrara, Goodman & Majewski, Chapter 6 — *Autofocus Techniques* (pp. 233–287)

**Why this comes seventh:** Autofocus algorithms estimate and correct phase errors directly from the data, without relying on navigation measurements alone. Techniques like Phase Gradient Autofocus (PGA) and mapdrift are standard in 2D SAR processing, but they become even more critical for 3D. In multi-pass tomographic SAR, each pass must be phase-calibrated relative to the others — residual inter-pass phase errors destroy the elevation resolution. Understanding autofocus gives you the tools to achieve the phase accuracy that 3D reconstruction demands.

#### Topics Covered

- Mapdrift
- Multiple aperture mapdrift
- Phase difference
- Phase gradient
- Prominent point processing
- Considerations for space-variant refocus

---

### 8. Wavenumber Domain (Omega-K) Algorithm

**Read:** Cumming & Wong, Chapter 8 — *The Omega-K Algorithm* (pp. 313–357)

**Why this comes eighth:** The Omega-K algorithm processes SAR data entirely in the 2D frequency domain using Stolt interpolation. This is significant for 3D because it makes the wavenumber-domain representation explicit — you can see exactly how SAR data maps to spatial frequencies (kx, ky). Tomographic SAR extends this to three dimensions (kx, ky, kz) by stacking data from multiple baselines. Reading Omega-K after PFA reinforces the spatial-frequency interpretation from a different angle and prepares you for the multi-baseline spectral estimation at the heart of TomoSAR.

#### Sections

- 8.1 Introduction
- 8.2 Derivation of the Omega-K Algorithm
- 8.3 Reference Function Multiply
- 8.4 The Change of Variables
  - 8.4.1 Interpretation Via Fourier Transform Properties
  - 8.4.2 Interpretation Via the Region of Support
  - 8.4.3 Interpretation Via Sampling Geometry
  - 8.4.4 Error Analysis
- 8.5 Approximate Version of the Omega-K Algorithm
  - 8.5.1 Approximation Components
  - 8.5.2 Relation to the RDA and the CSA
  - 8.5.3 Summary of the Approximations of the wKA
- 8.6 Processing Examples
  - 8.6.1 Simulation of the Full wKA
  - 8.6.2 Approximate Version of the wKA
  - 8.6.3 A CCRS X-Band Airborne Radar Spotlight Image Example
- 8.7 Summary
  - Appendix 8A: Stolt Mapping to the Wavenumber Domain

---

### 9. Interferometric SAR Applications

**Read:** Carrara, Goodman & Majewski, Chapter 9 — *Spotlight Processing Applications* (pp. 345–393)

**Why this comes last:** This is where everything converges. InSAR uses phase differences between two SAR images collected from slightly different positions to estimate terrain elevation — producing a 2.5D surface (one height per pixel). This section covers baseline geometry, interferometric phase, and the relationship between phase difference and height. It is the most direct application of everything you've read: the phase equation (Part 2) gives the model, phase error analysis (Part 5) sets the accuracy budget, and the spatial-frequency framework (Parts 3-4, Cumming Ch 8) generalizes from single-baseline InSAR (2.5D) to multi-baseline tomographic SAR (true 3D point clouds).

#### Topics Covered

- Spotlight processing of scan and stripmap SAR data
- Interferometric SAR
  - Baseline geometry and interferometric phase
  - Relationship between phase difference and target height
  - Phase unwrapping
  - DEM generation from InSAR
- Forward look SAR
- Vibrating target detection

---

## What Comes After These Readings

These nine readings prepare you to understand and implement 3D SAR techniques. The remaining gap — actual InSAR processing and tomographic SAR — is best filled with:

- **InSAR fundamentals:** Bamler & Hartl, "Synthetic Aperture Radar Interferometry" (1998 review paper). Covers phase unwrapping, DEM generation, coherence estimation.
- **Tomographic SAR:** Reigber & Moreira, "First Demonstration of Airborne SAR Tomography Using Multibaseline L-Band Data" (2000). The foundational TomoSAR paper.
- **Advanced TomoSAR:** Zhu & Bamler, "Tomographic SAR Inversion by L1-Norm Regularization" (2010). Sparse reconstruction for super-resolution in elevation — produces clean 3D point clouds from fewer baselines.
- **Textbook (optional):** Hanssen, "Radar Interferometry: Data Interpretation and Error Analysis" (2001). Comprehensive InSAR reference.

## Source Texts

| Abbreviation | Full Title | Authors |
|---|---|---|
| Richards | Fundamentals of Radar Signal Processing, 3rd Ed. | Mark A. Richards |
| Cumming & Wong | Digital Processing of Synthetic Aperture Radar Data: Algorithms and Implementation | Ian G. Cumming, Frank H. Wong |
| Carrara et al. | Spotlight Synthetic Aperture Radar: Signal Processing Algorithms | Walter G. Carrara, Ron S. Goodman, Ronald M. Majewski |
