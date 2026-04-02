# From Radar Echoes to 3D Point Clouds: A SAR Primer

> A consolidated technical narrative drawing from Cumming & Wong [CW], Carrara, Goodman & Majewski [CGM], and supplementary sources. Intended for readers with a signal processing background but no prior SAR experience.

---

## 1. The Radar Signal and What It Carries

A synthetic aperture radar transmits a pulse of electromagnetic energy toward the ground, then records the echo. The pulse is typically a linear frequency-modulated (LFM) chirp — a waveform whose instantaneous frequency sweeps linearly over a bandwidth *B* during the pulse duration *T*. This is not unique to SAR; any pulse compression radar uses the same idea. What makes SAR different is what happens *between* pulses.

As the radar platform moves along its flight path, it transmits a sequence of pulses. Each echo returns from every scatterer on the ground within the antenna beam. The round-trip travel time encodes the *range* (distance) to each scatterer. But critically, the echo also carries *phase* — and that phase encodes range with sub-wavelength precision. For a scatterer at instantaneous slant range *R(t)*, the two-way propagation phase is:

$$\phi(t) = -\frac{4\pi}{\lambda} R(t)$$

where *λ* is the radar wavelength [CW, Ch. 5, pp. 169–172; CGM, Ch. 2, Sec. 2.6, pp. 46–55]. At typical microwave frequencies (e.g., X-band, *λ* ≈ 3 cm), a change in range of just 1 mm produces a measurable phase shift of about 24 degrees. This exquisite sensitivity of phase to geometry is what ultimately makes 3D reconstruction from SAR data possible.

The received signal from a single scatterer, after demodulation to baseband, is a 2D function of two time variables: *fast time* (τ), which indexes within each pulse and encodes range, and *slow time* (t), which indexes across pulses and encodes the platform's along-track position. Cumming and Wong derive the baseband signal model in detail [CW, Ch. 5, Sec. 5.1, pp. 169–175], showing that in fast time the signal is a chirp centered at the two-way delay 2R(t)/c, while in slow time it is a phase history whose instantaneous frequency is the Doppler shift caused by the changing range R(t).

## 2. The Geometry That Encodes Three Dimensions

To understand how SAR can ever produce 3D information, you need to understand the *signal phase equation* — the precise mathematical relationship between a scatterer's position in 3D space and the phase measured by the radar.

Carrara, Goodman, and Majewski derive this equation from the spotlight SAR collection geometry [CGM, Ch. 2, Sec. 2.6, pp. 46–55]. Consider a radar at position **p**(t) illuminating a scene centered at a reference point. For a scatterer at position **r**, the instantaneous slant range is:

$$R(t) = |\mathbf{p}(t) - \mathbf{r}|$$

The signal phase equation then follows directly from the two-way propagation:

$$\phi(t) = -\frac{4\pi}{\lambda} |\mathbf{p}(t) - \mathbf{r}|$$

Carrara et al. decompose this into components — the range from the radar to the scene center, plus differential range terms that depend on the scatterer's offset from scene center in three dimensions [CGM, Ch. 2, Sec. 2.6.6, pp. 53–55]. This decomposition reveals something fundamental: the measured phase is a function of all three spatial coordinates of the scatterer, but a single SAR pass samples only a limited angular extent, which constrains the observable dimensions.

In a standard side-looking SAR geometry, the platform flies along one axis (call it *x*) and looks to the side. The along-track motion provides the synthetic aperture, resolving targets in the *x* (azimuth) direction. The pulse bandwidth resolves targets in the *y* (range) direction. But the *z* (elevation) direction is ambiguous — targets at different heights but the same range and azimuth produce the same phase history. This is the fundamental limitation of single-pass SAR: it produces a 2D image, not a 3D reconstruction.

The path to 3D lies in collecting data from *multiple geometries*. If you observe the same scene from two slightly different positions (different baselines), the phase *difference* between the two observations encodes the elevation. This is the principle behind interferometric SAR. If you observe from many positions, you can resolve the full 3D structure — this is tomographic SAR. But to get there, you first need to understand how a single SAR image is formed.

## 3. From Raw Data to a Focused Image: The Range-Doppler Algorithm

The raw data collected by a SAR sensor is not an image. It is a 2D array of complex samples — chirp echoes indexed by fast time and pulse number. Every scatterer in the scene contributes energy that is *smeared* across this raw data in both dimensions: across range bins (because of the chirp) and across pulses (because of the changing Doppler as the platform moves past). The job of a SAR image formation algorithm is to *compress* this smeared energy into focused points.

The Range-Doppler Algorithm (RDA) is the most widely used and most intuitive approach [CW, Ch. 6, pp. 225–277]. It processes the two dimensions sequentially:

**Range compression** comes first [CW, Ch. 6, Sec. 6.3.2, p. 233]. Each pulse echo is a chirp, and compressing it is a standard matched filtering operation — convolve with the time-reversed conjugate of the transmitted chirp, or equivalently multiply spectra in the frequency domain. This collapses the chirp energy into a narrow peak at the range of each scatterer. After range compression, each scatterer's energy is localized to its correct range bin within each pulse, but is still spread across many pulses in azimuth.

**Range cell migration correction (RCMC)** is the critical middle step [CW, Ch. 6, Sec. 6.3.4, pp. 237–241]. As the platform moves, the range to a given scatterer changes — it decreases as the radar approaches, reaches a minimum at closest approach, and increases again as the radar recedes. This variation causes the scatterer's energy to migrate across range bins over the course of the aperture, tracing a hyperbolic trajectory in the range-azimuth plane. The RDA performs RCMC in the *range-Doppler domain* — after a Fourier transform in azimuth, each target's migration is a function of its Doppler frequency only, making it straightforward to correct via interpolation. This step is essential because azimuth compression requires all of a target's energy to be in the same range bin.

**Azimuth compression** is the final step [CW, Ch. 6, Sec. 6.3.5, pp. 241–243]. The along-track phase history of each scatterer is approximately a chirp (the "azimuth chirp"), whose rate depends on the platform velocity and the slant range. Matched filtering in azimuth collapses this history into a focused point. The result is a 2D complex image where each pixel's magnitude represents reflectivity and each pixel's *phase* represents the residual signal phase at that location.

The RDA also addresses *secondary range compression* (SRC) — a range-dependent correction needed at high squint angles [CW, Ch. 6, Sec. 6.4, pp. 249–261]. For the low-squint case common in many systems, SRC can be neglected and the basic three-step pipeline suffices.

The key insight for 3D applications: the RDA produces a *complex* image with preserved phase. This phase is not noise — it is the residual of the signal phase equation, encoding the precise range to each scatterer modulo the wavelength. It is this phase that InSAR and TomoSAR exploit.

## 4. A Different Perspective: The Polar Format Algorithm

The Range-Doppler Algorithm treats SAR processing as a sequence of 1D operations. The Polar Format Algorithm (PFA) takes a fundamentally different view — one that connects directly to 3D reconstruction [CGM, Ch. 3, pp. 79–131].

The key idea is that each transmitted pulse, at a particular radar frequency and from a particular look angle, samples one point in the *spatial frequency domain* (also called the wavenumber domain or k-space) of the scene. As the radar sweeps through its bandwidth and the platform moves through its aperture, the collection of samples traces out a region in 2D k-space. For a spotlight-mode SAR, where the antenna continuously steers to illuminate a fixed patch of ground, this region is a *polar annulus* — radial lines at different angles, each spanning the frequency bandwidth [CGM, Ch. 3, Sec. 3.2, pp. 82–88].

This is a profound reframing. The SAR is not just collecting echoes — it is *sampling the 2D Fourier transform* of the scene reflectivity. Image formation is simply an inverse Fourier transform. The complication is that the samples lie on a polar grid, while the FFT requires a rectangular grid. The PFA therefore interpolates from polar to rectangular coordinates before applying a 2D inverse FFT to produce the image [CGM, Ch. 4, Sec. 4.3, pp. 143–155].

**Why this matters for 3D:** The polar/k-space model generalizes naturally to three dimensions. In a single pass, the radar samples a 2D slice of 3D k-space. The orientation of that slice depends on the collection geometry — specifically the elevation angle. If you collect multiple passes at different elevation angles (or equivalently, with different cross-track baselines), each pass contributes a different 2D slice. Together, these slices sample a 3D volume of k-space. A 3D inverse Fourier transform then yields a 3D image of the scene — a point cloud [CGM, Ch. 3, Sec. 3.8, pp. 117–121]. This is the conceptual foundation of tomographic SAR.

Carrara et al. also detail the limitations of PFA: for large scenes, the planar wavefront assumption breaks down, causing defocus at the edges. This is addressed through *subpatch processing*, where the scene is divided into smaller patches, each processed independently and then mosaicked together [CGM, Ch. 4, Sec. 4.8, pp. 181–193].

## 5. Implementing the Polar Format: Practical Considerations

The theoretical elegance of PFA encounters practical friction in its implementation. Chapter 4 of Carrara et al. addresses these challenges in detail [CGM, Ch. 4, pp. 133–193].

The central challenge is **polar interpolation** — converting data from the polar grid on which it was collected to the rectangular grid required by the FFT [CGM, Ch. 4, Sec. 4.3, pp. 143–155]. This is a 2D resampling problem, and its accuracy directly affects image quality. Carrara et al. discuss several interpolation approaches, including sinc interpolation (theoretically exact but computationally expensive) and more practical kernel-based methods. The interpolation must preserve phase fidelity — any errors introduced here propagate directly into the image phase and would corrupt downstream 3D measurements.

**Sampling rate conversion** and **polyphase filters** are needed to handle the non-uniform sample spacing inherent in the polar data [CGM, Ch. 4, Secs. 4.1–4.2, pp. 133–143]. The data must be resampled to a uniform grid before interpolation can proceed.

**Image scale factors** and **distortion correction** account for the geometric mapping between the k-space grid and the ground-plane image coordinates [CGM, Ch. 4, Secs. 4.5–4.6, pp. 159–171]. Because the PFA operates in a slant-plane coordinate system, the resulting image has geometric distortions relative to a ground-plane map. These must be characterized and corrected, particularly if the image will be registered with other data sources for interferometric or tomographic processing.

**Signal history projections** handle the mapping from the 3D collection geometry onto the 2D processing plane [CGM, Ch. 4, Sec. 4.6, pp. 165–171]. This projection is where the third dimension is collapsed in single-pass processing — and understanding exactly how it is collapsed is essential for later recovering it through multi-pass techniques.

## 6. The Enemy of 3D: Phase Errors

If phase is the carrier of 3D geometric information, then phase errors are the primary threat to 3D reconstruction. Carrara et al. dedicate an entire chapter to classifying, quantifying, and managing these errors [CGM, Ch. 5, pp. 195–231].

Phase errors in SAR arise from several sources:

**Platform motion measurement errors** are typically the dominant source [CGM, Ch. 5, Sec. 5.3, pp. 207–217]. The SAR processor assumes it knows the platform's position at each pulse transmission time. Any discrepancy between the assumed and actual positions introduces a phase error equal to 4π/λ times the position error projected along the line of sight. At X-band, a 1 mm position error produces roughly 24 degrees of phase error. For 2D imaging, low-order phase errors (constant, linear, quadratic) are the most damaging — they cause image shift, defocus, and paired echoes respectively. For 3D reconstruction, the requirements are far more stringent: even slowly varying phase errors across an aperture, which might cause only modest degradation in a 2D image, can produce large elevation errors in InSAR or TomoSAR.

**Propagation effects** — primarily atmospheric delays — add a spatially and temporally varying phase screen [CGM, Ch. 5, Sec. 5.1, pp. 195–201]. The troposphere and ionosphere both contribute. For single-pass processing these effects are largely common-mode and cancel in image formation. But for repeat-pass interferometry, where two images are collected days or weeks apart, the atmosphere is different for each pass, introducing differential phase errors that directly corrupt height estimates.

**Moving targets** produce phase histories that do not match the stationary-target model assumed by the processor [CGM, Ch. 5, Sec. 5.5, pp. 225–231]. A target moving in range appears shifted in azimuth and defocused. While this is a nuisance for 2D imaging, it is a catastrophic failure mode for 3D reconstruction — a moving scatterer's phase is inconsistent across passes and will produce spurious 3D points.

The chapter quantifies these effects in terms of their impact on the *impulse response function* — the focused point target response. Phase errors broaden the main lobe (reducing resolution), raise sidelobes (reducing dynamic range), and shift the peak (introducing geometric errors). For 3D applications, the geometric shift is the most damaging consequence, as it directly translates to elevation error.

## 7. Fixing Phase Errors from the Data Itself: Autofocus

Navigation systems (GPS, INS) provide platform position estimates, but these are often insufficient for the phase accuracy that SAR demands — especially for 3D. Autofocus algorithms estimate and correct residual phase errors directly from the SAR data [CGM, Ch. 6, pp. 233–287].

Carrara et al. present several autofocus techniques in order of increasing sophistication:

**Mapdrift** is the simplest approach [CGM, Ch. 6, Sec. 6.1, pp. 233–239]. The synthetic aperture is divided into two sub-apertures, each processed into a low-resolution image. If there are phase errors, the images will be shifted relative to each other. The shift is measured via cross-correlation and converted to a quadratic phase correction. This corrects the dominant defocus term but cannot estimate higher-order errors.

**Multiple aperture mapdrift** extends this to many sub-apertures [CGM, Ch. 6, Sec. 6.2, pp. 239–247], providing a time-sampled measurement of the phase error that can capture higher-order variations.

**Phase gradient autofocus (PGA)** is the most powerful and widely used technique [CGM, Ch. 6, Sec. 6.4, pp. 255–271]. PGA works iteratively: it identifies strong scatterers in the image, windows around them, aligns their phase histories, and estimates the common phase error across the aperture by averaging. The estimated error is removed, and the process repeats. PGA can estimate arbitrary (non-parametric) phase errors and converges rapidly — typically in 3–5 iterations. It is effective because strong scatterers act as "phase references" embedded in the scene itself.

**Prominent point processing** takes the concept further [CGM, Ch. 6, Sec. 6.5, pp. 271–281], using isolated bright scatterers to estimate space-variant phase errors — errors that vary across the scene. This is particularly relevant for 3D applications, where each sub-image in a tomographic stack may have spatially varying phase errors that must be corrected independently.

For multi-pass 3D techniques, autofocus must be applied both *within* each pass (to focus each individual image) and *between* passes (to align their phases relative to each other). The inter-pass alignment is often the harder problem, as the images are collected at different times with different atmospheric conditions and different platform trajectories.

## 8. The Wavenumber Domain: Omega-K and the Bridge to Tomography

The Omega-K (ωK) algorithm provides yet another perspective on SAR image formation — one that makes the spatial frequency interpretation explicit throughout the entire processing chain [CW, Ch. 8, pp. 313–357].

Where the RDA works in a mixed time-frequency domain and the PFA works with a geometric k-space model, the ωK algorithm operates entirely in the 2D frequency domain. It begins with the raw data's 2D spectrum — obtained by Fourier transforming in both range and azimuth — and applies a coordinate transformation known as **Stolt interpolation** (or Stolt mapping) that converts the natural frequency variables of the radar (range frequency and azimuth frequency) into the spatial frequency variables of the scene (kx and ky) [CW, Ch. 8, Sec. 8.4, pp. 326–341].

Cumming and Wong show that this single interpolation step simultaneously accomplishes what the RDA does in three separate steps: range cell migration correction, secondary range compression, and azimuth compression [CW, Ch. 8, Sec. 8.5, pp. 341–349]. After the Stolt interpolation, a 2D inverse FFT directly produces the focused image. The elegance of this approach is that it is *exact* — it makes no approximations about the range equation, unlike the RDA which linearizes certain terms.

The connection to 3D is direct. The Stolt interpolation explicitly maps radar measurements into (kx, ky) spatial frequency space. In tomographic SAR, data from multiple passes at different elevation angles sample different (kx, ky, kz) planes in 3D spatial frequency space. The elevation spatial frequency is:

$$k_z = \frac{4\pi B_\perp}{\lambda R \sin\theta}$$

where B⊥ is the perpendicular baseline between passes, R is the slant range, and θ is the incidence angle. By stacking multiple passes with different baselines, you build up samples along the kz axis. Spectral estimation along this axis — whether by FFT, beamforming, or sparse reconstruction methods — then resolves targets in elevation, producing a 3D point cloud.

Cumming and Wong provide multiple interpretations of the Stolt mapping [CW, Ch. 8, Secs. 8.4.1–8.4.3, pp. 326–340]: via Fourier transform properties, via the region of support in the frequency domain, and via the sampling geometry. These complementary viewpoints deepen intuition about the relationship between radar measurements and scene spatial frequencies — intuition that is essential for understanding the 3D extension.

## 9. From Imaging to Elevation: Interferometric SAR

Everything developed so far — the signal model, the phase equation, the image formation algorithms, the understanding of phase errors and their correction — converges in interferometric SAR (InSAR), the most direct path from 2D SAR imagery to 3D scene reconstruction [CGM, Ch. 9, pp. 345–393].

InSAR uses two SAR images of the same scene collected from slightly different vantage points — separated by a *baseline* B. The two images are co-registered and their phases are differenced pixel by pixel. For a scatterer at height *h* above a reference surface, the interferometric phase is approximately:

$$\Delta\phi = \frac{4\pi B_\perp}{\lambda R \sin\theta} \cdot h$$

where B⊥ is the component of the baseline perpendicular to the line of sight [CGM, Ch. 9, Sec. 9.3, pp. 361–375]. This equation is the payoff of understanding the signal phase equation (Chapter 2) and phase error analysis (Chapter 5): the phase difference is directly proportional to height, with a sensitivity determined by the baseline, wavelength, range, and look angle.

The InSAR processing chain involves several steps beyond basic image formation:

**Image co-registration** aligns the two complex images to sub-pixel accuracy. Misregistration introduces phase noise that degrades height accuracy.

**Interferogram formation** multiplies one image by the complex conjugate of the other, producing a fringe pattern whose local frequency is proportional to the terrain slope.

**Flat-earth phase removal** subtracts the phase pattern expected from a flat reference surface, leaving only the topographic contribution.

**Phase unwrapping** resolves the inherent 2π ambiguity in the measured phase. The interferometric phase is measured modulo 2π, but the actual phase (and therefore height) may span many cycles. Phase unwrapping algorithms (branch-cut methods, least-squares methods, network flow methods) recover the absolute phase from the wrapped measurements. This is often the most challenging step in InSAR processing.

**Height estimation** converts the unwrapped phase to elevation using the interferometric phase-to-height equation above.

The result is a digital elevation model (DEM) — a 2.5D representation where each pixel has a single height value. This is not yet a true 3D point cloud, because layover (multiple scatterers at different heights mapping to the same range-azimuth pixel) cannot be resolved.

## 10. The Full 3D: Tomographic SAR

True 3D point cloud generation from SAR requires **tomographic SAR (TomoSAR)**, which extends InSAR from two passes to many. Where InSAR uses a single baseline to estimate a single height per pixel, TomoSAR uses *N* passes with different baselines to resolve the vertical distribution of scatterers within each pixel.

The conceptual framework is a direct extension of the wavenumber-domain picture developed through the PFA (Chapter 3 of Carrara) and the Omega-K algorithm (Chapter 8 of Cumming & Wong). Each pass at a different baseline contributes a measurement at a different kz. With *N* baselines, you have *N* samples along the kz axis for each range-azimuth pixel. Fourier transforming (or applying spectral estimation) along kz produces a reflectivity profile in elevation — revealing multiple scatterers at different heights within the same pixel.

The elevation resolution of TomoSAR is:

$$\delta_z = \frac{\lambda R \sin\theta}{2 \Delta B_\perp}$$

where ΔB⊥ is the total span of perpendicular baselines. Achieving meter-level elevation resolution typically requires baselines spanning tens to hundreds of meters, depending on wavelength and range.

In practice, the number of passes is limited (often 10–30 for airborne systems, fewer for spaceborne), and the baselines are non-uniformly distributed. Classical Fourier-based processing suffers from high sidelobes and limited resolution in this regime. Modern TomoSAR systems therefore use advanced spectral estimation methods:

- **Capon (minimum variance) beamforming** — adaptive spectral estimation that narrows the main lobe at the cost of reduced sidelobe suppression
- **MUSIC (Multiple Signal Classification)** — super-resolution method that can resolve closely spaced scatterers when the number of targets per pixel is known
- **Compressed sensing / L1 regularization** — sparse reconstruction methods that exploit the fact that most pixels contain only one or a few scatterers at discrete heights, enabling super-resolution from fewer passes

The output of TomoSAR processing is a set of 3D coordinates (range, azimuth, elevation) and associated reflectivities for every resolved scatterer — a true 3D point cloud. Unlike the 2.5D DEM from InSAR, this point cloud can represent complex structures: building facades, vegetation layers, and other scenarios where multiple scatterers coexist at the same ground location but different heights.

**The critical requirements** for TomoSAR all trace back to the fundamentals covered in earlier readings:
- **Phase preservation** in image formation (Chapters 5–6 of Cumming & Wong) — the image formation algorithm must not corrupt the phase that carries elevation information
- **Phase error correction** (Chapters 5–6 of Carrara) — both within-pass autofocus and between-pass phase calibration must achieve sub-wavelength accuracy
- **Geometric understanding** (Chapter 2 of Carrara, Chapter 8 of Cumming & Wong) — the mapping from phase measurements to 3D coordinates depends on precise knowledge of the collection geometry and the wavenumber-domain sampling pattern

---

## Summary of Sources

### Primary Textbook References

| Citation | Full Reference |
|----------|---------------|
| [CW] | I. G. Cumming and F. H. Wong, *Digital Processing of Synthetic Aperture Radar Data: Algorithms and Implementation*, Artech House, 2005. |
| [CGM] | W. G. Carrara, R. S. Goodman, and R. M. Majewski, *Spotlight Synthetic Aperture Radar: Signal Processing Algorithms*, Artech House, 1995. |

### Section-Level Citation Index

| Topic | Primary Source | Pages |
|-------|---------------|-------|
| SAR signal model and phase | [CW] Ch. 5, Secs. 5.1–5.3 | 169–180 |
| Range cell migration | [CW] Ch. 5, Sec. 5.4 | 181–188 |
| Signal phase equation | [CGM] Ch. 2, Sec. 2.6 | 46–55 |
| SAR geometry and ISAR | [CGM] Ch. 2, Secs. 2.7–2.8 | 56–72 |
| Range-Doppler algorithm | [CW] Ch. 6, Secs. 6.1–6.3 | 225–249 |
| RCMC and azimuth compression | [CW] Ch. 6, Secs. 6.3.4–6.3.5 | 237–243 |
| High squint and SRC | [CW] Ch. 6, Sec. 6.4 | 249–261 |
| Multilook processing | [CW] Ch. 6, Secs. 6.5–6.6 | 263–277 |
| Polar format algorithm theory | [CGM] Ch. 3, Secs. 3.1–3.5 | 79–107 |
| PFA geometric distortion and errors | [CGM] Ch. 3, Secs. 3.6–3.9 | 107–131 |
| Polar interpolation | [CGM] Ch. 4, Sec. 4.3 | 143–155 |
| Image scale and distortion correction | [CGM] Ch. 4, Secs. 4.5–4.6 | 159–171 |
| Subpatch processing | [CGM] Ch. 4, Sec. 4.8 | 181–193 |
| Phase error classification | [CGM] Ch. 5, Secs. 5.1–5.2 | 195–207 |
| Motion measurement errors | [CGM] Ch. 5, Sec. 5.3 | 207–217 |
| Moving target effects on phase | [CGM] Ch. 5, Sec. 5.5 | 225–231 |
| Mapdrift autofocus | [CGM] Ch. 6, Secs. 6.1–6.2 | 233–247 |
| Phase gradient autofocus | [CGM] Ch. 6, Sec. 6.4 | 255–271 |
| Prominent point processing | [CGM] Ch. 6, Sec. 6.5 | 271–281 |
| Omega-K algorithm derivation | [CW] Ch. 8, Secs. 8.1–8.3 | 313–326 |
| Stolt interpolation and interpretation | [CW] Ch. 8, Sec. 8.4 | 326–341 |
| Approximate ωK and relation to RDA/CSA | [CW] Ch. 8, Sec. 8.5 | 341–349 |
| Interferometric SAR | [CGM] Ch. 9, Sec. 9.3 | 361–375 |

### Supplementary References (with verification links)

| Topic | Reference | Link |
|-------|-----------|------|
| InSAR review | R. Bamler and P. Hartl, "Synthetic Aperture Radar Interferometry," *Inverse Problems*, vol. 14, no. 4, pp. R1–R54, 1998. | [Semantic Scholar](https://www.semanticscholar.org/paper/Synthetic-aperture-radar-interferometry-Bamler-Hartl/53aa38dfe08a032edb8691578cb96f19413d9ba0) |
| Foundational TomoSAR | A. Reigber and A. Moreira, "First Demonstration of Airborne SAR Tomography Using Multibaseline L-Band Data," *IEEE Trans. Geoscience and Remote Sensing*, vol. 38, no. 5, pp. 2142–2152, 2000. | [NASA PDF](https://cce.nasa.gov/veg3dbiomass/Reigber_Moreira_2000.pdf) |
| Sparse TomoSAR | X. X. Zhu and R. Bamler, "Tomographic SAR Inversion by L1-Norm Regularization — The Compressive Sensing Approach," *IEEE Trans. Geoscience and Remote Sensing*, vol. 48, no. 10, pp. 3839–3846, 2010. | [DLR PDF](https://elib.dlr.de/60935/1/Tomographic_SAR.pdf) |
| Stolt mapping origin | C. Cafforio, C. Prati, and F. Rocca, "SAR Data Focusing Using Seismic Migration Techniques," *IEEE Trans. Aerospace and Electronic Systems*, vol. 27, no. 2, pp. 194–207, 1991. | [IEEE Xplore](https://ieeexplore.ieee.org/document/78293/) |
| Phase gradient autofocus | D. E. Wahl, P. H. Eichel, D. C. Ghiglia, and C. V. Jakowatz, "Phase Gradient Autofocus — A Robust Tool for High Resolution SAR Phase Correction," *IEEE Trans. Aerospace and Electronic Systems*, vol. 30, no. 3, pp. 827–834, 1994. | [Semantic Scholar](https://www.semanticscholar.org/paper/Phase-gradient-autofocus-a-robust-tool-for-high-SAR-Wahl-Eichel/89eef8c1522c7c161ac7d68e51a049ed6b06883c) |
| Radar interferometry textbook | R. F. Hanssen, *Radar Interferometry: Data Interpretation and Error Analysis*, Kluwer Academic Publishers, 2001. | — |
