# From Radar Echoes to 3D Point Clouds: A SAR Primer

> A consolidated technical narrative drawing from Cumming & Wong [CW], Carrara, Goodman & Majewski [CGM], and supplementary sources. Intended for readers with a signal processing background but no prior SAR experience. Every concept and variable is introduced before it is used.

---

## 1. What a Radar Measures

Consider an aircraft flying over terrain. Mounted on the aircraft is a radar — a sensor that transmits pulses of electromagnetic energy and listens for the echoes that bounce back from the ground. The most basic quantity the radar measures is **time delay**: the elapsed time between transmitting a pulse and receiving its echo. If we call this delay $\tau_d$, and we know that electromagnetic waves travel at the speed of light $c \approx 3 \times 10^8$ m/s, then the distance to the reflecting object is:

$$R = \frac{c \cdot \tau_d}{2}$$

The factor of 2 appears because the wave travels *out* to the object and *back*. This distance $R$ is called the **slant range** — the straight-line distance from the radar to the object, measured along the radar's line of sight [CW, Ch. 5, Sec. 5.1, pp. 169–172].

But the radar doesn't just measure time delay. The transmitted pulse is an electromagnetic wave — it oscillates. The echo that returns is also an oscillating wave. Like any wave, it has an **amplitude** (how strong the echo is) and a **phase** (where the wave is in its oscillation cycle when it arrives back at the radar). The amplitude tells you how reflective the object is. The phase tells you something far more precise about the distance.

### Phase and Why It Matters

Let's define **phase** carefully. An electromagnetic wave oscillates at a frequency $f$, which means it completes $f$ full cycles per second. Equivalently, the wave has a **wavelength** $\lambda$, which is the physical distance between successive peaks of the wave. Frequency and wavelength are related by:

$$\lambda = \frac{c}{f}$$

For a typical SAR operating at X-band, $f \approx 10$ GHz (10 billion cycles per second), giving $\lambda \approx 0.03$ m, or about 3 centimeters.

Now, consider a wave traveling from the radar to an object at range $R$ and back — a total path length of $2R$. Along this path, the wave completes some number of full oscillation cycles. The number of cycles is:

$$\text{number of cycles} = \frac{2R}{\lambda}$$

Phase measures the *fractional* part of this count, expressed in radians (where one full cycle = $2\pi$ radians). The total accumulated phase over the round trip is:

$$\phi = -\frac{4\pi R}{\lambda}$$

The $4\pi$ comes from $2 \times 2\pi$: the factor of 2 for the round trip, and $2\pi$ for converting cycles to radians. The negative sign is a convention indicating that phase *decreases* (lags) as range *increases* [CW, Ch. 5, pp. 169–172; CGM, Ch. 2, Sec. 2.6, pp. 46–55].

This equation is fundamental to everything that follows, so let's understand what it means practically. At X-band ($\lambda = 3$ cm):

- A change in range of $\lambda/2 = 1.5$ cm produces a phase change of $2\pi$ radians (a full cycle). This means the phase measurement *wraps around* — you cannot distinguish a range change of 0 cm from 1.5 cm from 3.0 cm by phase alone.
- A change in range of just 1 mm produces a phase change of about 24 degrees — easily measurable by the radar.

So phase gives you *extremely precise* range information, but it is **ambiguous** — it repeats every half-wavelength. Time delay gives you *unambiguous* but coarser range information. SAR exploits both, but phase is the key to everything in 3D reconstruction.

## 2. The Transmitted Pulse: A Chirp

The radar does not transmit a simple sinusoidal burst. Instead, it transmits a **chirp** — a pulse whose instantaneous frequency sweeps linearly from a starting frequency $f_0$ to an ending frequency $f_0 + B$ over a pulse duration $T_p$. Here:

- $f_0$ is the **carrier frequency** (or starting frequency) of the chirp
- $B$ is the **bandwidth** — the total frequency range the chirp sweeps through
- $T_p$ is the **pulse duration** — how long the chirp lasts

The rate at which the frequency changes is called the **chirp rate**:

$$K_r = \frac{B}{T_p}$$

in units of Hz/s [CW, Ch. 5, Sec. 5.1, pp. 169–172].

Why a chirp instead of a simple pulse? Because of a fundamental tradeoff. A short pulse gives good range resolution (ability to distinguish objects at slightly different ranges), but a short pulse carries little energy and produces weak echoes. A long pulse carries more energy, but a simple long pulse gives poor range resolution. A chirp resolves this: it is long (carrying lots of energy) but sweeps through a wide bandwidth, and that bandwidth is what determines range resolution:

$$\delta_r = \frac{c}{2B}$$

where $\delta_r$ is the **range resolution** — the minimum separation in range at which two objects can be distinguished [CW, Ch. 5, Sec. 5.1, p. 170; CGM, Ch. 2, Sec. 2.3, pp. 20–26]. For a bandwidth of $B = 300$ MHz, the range resolution is $\delta_r = 0.5$ m. The chirp's energy and the chirp's resolution are decoupled — you can make the pulse as long as you need for energy, while keeping the bandwidth as wide as you need for resolution.

Recovering the fine range resolution from the long chirp pulse requires **matched filtering** (also called **pulse compression**) — correlating the received echo with a replica of the transmitted chirp. You already know this from general signal processing: the matched filter maximizes the output signal-to-noise ratio for a known waveform in noise. The result of matched filtering in range is that each point scatterer's echo, originally spread over the pulse duration $T_p$, is compressed into a narrow peak of width $\delta_r$.

## 3. The Two Dimensions of SAR Data

So far we have a radar on a moving platform, transmitting chirp pulses and recording echoes. Each echo is a 1D signal in time — call this the **fast time** dimension, denoted $\tau$. Fast time is "fast" because it operates at the radar's sampling rate (typically tens to hundreds of MHz). Each sample in fast time corresponds to a different range.

But the platform is moving. It transmits many pulses as it flies, typically hundreds or thousands per second. The pulse repetition frequency is called the **PRF**. Each pulse is transmitted at a different along-track position of the platform. We can index these pulses by a second time variable called **slow time**, denoted $t$ (or sometimes $\eta$). Slow time is "slow" because the PRF (typically 1–10 kHz) is much lower than the fast-time sampling rate.

The raw SAR data is therefore a **2D array** of complex samples, indexed by:
- $\tau$ (fast time) — encodes range
- $t$ (slow time) — encodes the platform's along-track position at the time each pulse was transmitted

Each entry in this 2D array is a complex number with an amplitude and a phase. The entire array is sometimes called the **phase history** of the scene [CW, Ch. 5, Sec. 5.1, pp. 169–175].

This 2D array is *not* an image. It does not look like the scene. Every scatterer on the ground contributes energy that is smeared across many samples in both dimensions — across fast time (because of the chirp) and across slow time (because the radar "sees" each scatterer for many pulses as it flies past). The process of converting this 2D array into a focused image is called **SAR image formation** or **SAR processing**.

## 4. How the Synthetic Aperture Creates Azimuth Resolution

Let's define a coordinate system. The direction the platform flies is called **azimuth** (or along-track, or cross-range). The direction perpendicular to the flight path, along the radar's line of sight to the ground, is called **range**. We already saw that range resolution comes from the chirp bandwidth. Where does azimuth resolution come from?

A real antenna of length $L_a$ (in the along-track direction) has an angular beamwidth of approximately:

$$\theta_{bw} \approx \frac{\lambda}{L_a}$$

At a slant range $R$, this beamwidth illuminates a ground patch of width:

$$W_{az} \approx R \cdot \theta_{bw} = \frac{R \lambda}{L_a}$$

For a small antenna ($L_a = 1$ m) at X-band ($\lambda = 0.03$ m) and a range of $R = 10$ km, this gives $W_{az} = 300$ m. That would be the azimuth resolution of a *non-synthetic* radar — completely inadequate for imaging.

The key insight of SAR is that the platform's motion **synthesizes** a much longer antenna [CW, Ch. 5, Sec. 5.1, pp. 169–172; CGM, Ch. 2, Sec. 2.4, pp. 26–36]. As the platform flies past a scatterer, it collects echoes from many positions along its flight path. Each echo is from a slightly different angle, and each carries phase information that encodes the precise range from that platform position to the scatterer. By coherently combining all of these echoes — accounting for the phase of each one — the radar achieves the same angular resolution as a physical antenna whose length equals the distance the platform traveled while the scatterer was within the beam. This distance is the **synthetic aperture length**, denoted $L_s$:

$$L_s \approx W_{az} = \frac{R \lambda}{L_a}$$

The resulting azimuth resolution is:

$$\delta_{az} = \frac{R \lambda}{2 L_s} = \frac{L_a}{2}$$

This is a remarkable result: the azimuth resolution of a SAR depends *only* on the physical antenna length, not on range or wavelength. A 1-meter antenna gives 0.5-meter azimuth resolution regardless of altitude. The "2" in the denominator comes from the two-way (transmit and receive) path [CGM, Ch. 2, Sec. 2.4, pp. 26–36].

But "coherently combining" the echoes is where all the complexity lives. The platform moves, the range to the scatterer changes, and the phase of each echo changes accordingly. To combine them correctly, you must model and account for these phase changes precisely. This is what SAR image formation algorithms do.

## 5. The Changing Range: Where Phase Gets Interesting

Let's look closely at what happens to the range as the platform flies past a scatterer. Define:

- $R_0$ = the **closest approach range** — the minimum slant range from the flight path to the scatterer
- $V$ = the platform velocity along the flight track
- $t$ = slow time, with $t = 0$ defined as the moment of closest approach

At slow time $t$, the platform has moved a distance $Vt$ from the closest approach point. By the Pythagorean theorem, the instantaneous slant range is:

$$R(t) = \sqrt{R_0^2 + V^2 t^2}$$

This is a **hyperbola** in the range-vs-time plane [CW, Ch. 5, Sec. 5.4, pp. 181–188]. At closest approach ($t = 0$), the range is $R_0$. As the platform moves away in either direction, the range increases.

Now recall the phase equation from Section 1:

$$\phi(t) = -\frac{4\pi}{\lambda} R(t) = -\frac{4\pi}{\lambda} \sqrt{R_0^2 + V^2 t^2}$$

This is the **phase history** of a single scatterer — the phase that the radar measures at each slow-time sample [CW, Ch. 5, Sec. 5.1, pp. 169–175]. It is the function that the SAR processor must "match" (via matched filtering in slow time) to compress the scatterer's energy into a single azimuth pixel.

The instantaneous frequency of this phase history is its time derivative:

$$f_D(t) = \frac{1}{2\pi} \frac{d\phi}{dt} = -\frac{2V^2 t}{\lambda \sqrt{R_0^2 + V^2 t^2}}$$

This is the **Doppler frequency** — the frequency shift caused by the relative motion between the radar and the scatterer [CW, Ch. 5, Sec. 5.1, pp. 172–175]. When the platform is approaching the scatterer ($t < 0$), the Doppler is positive (the echoes are shifted to higher frequency). At closest approach ($t = 0$), the Doppler is zero. As the platform recedes ($t > 0$), the Doppler is negative. The Doppler sweeps from positive to negative — it is itself a chirp-like function, which is why azimuth compression is analogous to range compression.

Near closest approach (where $Vt \ll R_0$), we can approximate:

$$R(t) \approx R_0 + \frac{V^2 t^2}{2R_0}$$

and the phase becomes approximately:

$$\phi(t) \approx -\frac{4\pi R_0}{\lambda} - \frac{2\pi V^2 t^2}{\lambda R_0}$$

The first term is a constant phase (encoding the closest-approach range). The second term is a **quadratic phase** — this is the "azimuth chirp" with chirp rate:

$$K_a = -\frac{2V^2}{\lambda R_0}$$

This quantity $K_a$ is called the **azimuth FM rate** [CW, Ch. 5, Sec. 5.1, pp. 172–175]. It determines how quickly the Doppler frequency changes with time, and it depends on both the platform velocity $V$ and the closest-approach range $R_0$. The azimuth matched filter is designed to match this chirp rate.

## 6. The 2D Signal Model

We can now write down the full 2D signal from a single point scatterer at closest-approach range $R_0$ and azimuth position $x_0$. After demodulation to baseband (removing the carrier frequency), the received signal is [CW, Ch. 5, Secs. 5.1–5.3, pp. 169–180]:

$$s(\tau, t) = A \cdot w_r\!\left(\tau - \frac{2R(t)}{c}\right) \cdot w_a(t - t_0) \cdot \exp\!\left[j\pi K_r\!\left(\tau - \frac{2R(t)}{c}\right)^{\!2}\right] \cdot \exp\!\left[-j\frac{4\pi f_0}{c} R(t)\right]$$

This looks dense, so let's define each piece:

- $A$ — the **amplitude**, determined by the scatterer's reflectivity and the radar equation
- $\tau$ — **fast time**, indexing within each pulse
- $t$ — **slow time**, indexing across pulses
- $R(t) = \sqrt{R_0^2 + V^2(t - t_0)^2}$ — the instantaneous slant range, where $t_0$ is the slow time at which the platform is closest to this particular scatterer
- $w_r(\cdot)$ — the **range envelope**, a window function that is nonzero only for the duration of the pulse (i.e., $|\tau - 2R(t)/c| \leq T_p/2$)
- $w_a(\cdot)$ — the **azimuth envelope**, determined by the antenna beam pattern — it is strongest when the scatterer is near the beam center and tapers off toward the edges
- $K_r$ — the **chirp rate** of the transmitted pulse (defined earlier as $B/T_p$)
- $f_0$ — the **carrier frequency** of the radar
- $c$ — the speed of light
- $j$ — the imaginary unit ($j = \sqrt{-1}$)

The first exponential is the **range chirp** — the frequency sweep within each pulse. The second exponential is the **azimuth phase** — the phase that changes from pulse to pulse as the range $R(t)$ changes. It is this second exponential that encodes the along-track position of the scatterer and that the SAR processor must handle to achieve azimuth resolution.

The total received signal from a scene with many scatterers is the sum of signals like this, one for each scatterer, all superimposed. The SAR processor's job is to undo this superposition — to separate the contributions from different scatterers and place each one at its correct range and azimuth position.

## 7. The Signal Phase Equation in Three Dimensions

Everything so far has assumed a flat earth and a side-looking geometry where elevation doesn't matter. To understand 3D reconstruction, we need to be more precise about the geometry.

Carrara, Goodman, and Majewski derive the full **signal phase equation** from a 3D collection geometry [CGM, Ch. 2, Sec. 2.6, pp. 46–55]. Define:

- $\mathbf{p}(t)$ — the **position vector** of the radar at slow time $t$, in 3D space (typically in an Earth-centered or local coordinate frame)
- $\mathbf{r}$ — the **position vector** of a scatterer on the ground, also in 3D space
- $|\cdot|$ — the Euclidean norm (length of a vector)

The instantaneous slant range from the radar to the scatterer is:

$$R(t) = |\mathbf{p}(t) - \mathbf{r}|$$

This is just the 3D distance between two points. The signal phase is then:

$$\phi(t) = -\frac{4\pi}{\lambda} |\mathbf{p}(t) - \mathbf{r}|$$

This is the same phase equation as before, but now $R(t)$ depends on all three coordinates of the scatterer ($r_x$, $r_y$, $r_z$) and all three coordinates of the radar ($p_x(t)$, $p_y(t)$, $p_z(t)$).

Carrara et al. expand this by defining a **scene center** $\mathbf{r}_c$ (a reference point in the middle of the area being imaged) and writing the scatterer position as an offset from scene center:

$$\mathbf{r} = \mathbf{r}_c + \Delta\mathbf{r}$$

where $\Delta\mathbf{r} = (\Delta x, \Delta y, \Delta z)$ is the scatterer's offset in three dimensions. The range can then be expanded as [CGM, Ch. 2, Sec. 2.6.6, pp. 53–55]:

$$R(t) = R_c(t) + \text{terms depending on } \Delta x, \Delta y, \Delta z$$

where $R_c(t) = |\mathbf{p}(t) - \mathbf{r}_c|$ is the range to scene center. The key observation is that **all three coordinates** $\Delta x$, $\Delta y$, $\Delta z$ appear in the phase equation. The radar's measurement is sensitive to all three dimensions.

So why can't a single SAR pass produce a 3D image? Because of the collection geometry. In a single pass, the radar flies along one direction and looks to the side. The angular diversity provided by the synthetic aperture resolves targets along the flight direction (azimuth). The pulse bandwidth resolves targets in the range direction. But targets at different elevations ($\Delta z$) that happen to be at the same range and azimuth produce *nearly identical* phase histories — their contributions to the range $R(t)$ differ by only a tiny amount that the single-pass geometry cannot resolve. This ambiguity between range and elevation is called **layover** [CGM, Ch. 2, Sec. 2.2, pp. 16–20].

To resolve the elevation dimension, you need measurements from a *second* vantage point — a second pass with a different cross-track position. The phase *difference* between the two passes isolates the elevation-dependent term. This is interferometric SAR, which we will develop in detail later. But first, we need to understand how a single SAR image is formed.

## 8. Image Formation: The Range-Doppler Algorithm

The raw SAR data is a 2D array of complex samples — it is not an image. Converting it into an image requires **SAR image formation** (or **SAR focusing**). The most widely used and most intuitive algorithm for this is the **Range-Doppler Algorithm (RDA)** [CW, Ch. 6, pp. 225–277].

The RDA processes the range and azimuth dimensions separately, in sequence. There are three main steps.

### Step 1: Range Compression

Each row of the raw data (one value of slow time $t$, all values of fast time $\tau$) is the echo from one transmitted pulse. That echo contains chirps — one chirp for each scatterer in the scene, each arriving at a different delay corresponding to the scatterer's range. These chirps overlap and are buried in noise.

**Range compression** applies a matched filter in fast time to each row independently [CW, Ch. 6, Sec. 6.3.2, p. 233]. The matched filter's impulse response is the time-reversed, conjugated replica of the transmitted chirp:

$$h(\tau) = \exp\left[-j\pi K_r \tau^2\right]$$

where $K_r$ is the chirp rate defined earlier. In practice, this is done in the frequency domain: take the FFT of each row, multiply by the FFT of the matched filter, and inverse FFT. The result is that each scatterer's chirp, originally spread over the pulse duration $T_p$, is compressed into a narrow peak of width:

$$\delta_r = \frac{c}{2B}$$

After range compression, each scatterer appears as a narrow peak in fast time (localized in range), but is still spread across many rows in slow time (not yet localized in azimuth).

### Step 2: Range Cell Migration Correction (RCMC)

Here is a subtlety that does not arise in 1D signal processing. Recall that the range to a scatterer changes as the platform moves:

$$R(t) = \sqrt{R_0^2 + V^2 t^2}$$

This means the scatterer's echo appears at a *different fast-time delay* in each pulse. After range compression, the scatterer's peak traces out a **curved trajectory** across the 2D data — it moves through different **range cells** (the discrete fast-time bins) as slow time progresses. This effect is called **range cell migration (RCM)**, and the trajectory is hyperbolic [CW, Ch. 5, Sec. 5.4, pp. 181–188].

If we do not correct for RCM, azimuth compression (the next step) will fail — it would try to coherently sum the energy from different range cells, but the energy has drifted to neighboring cells over the aperture.

The RDA corrects RCM by first transforming the data to the **range-Doppler domain** — this means taking a Fourier transform along the slow-time (azimuth) dimension of the range-compressed data. In this domain, each scatterer's energy concentrates along its Doppler frequency $f_D$, and the amount of range cell migration becomes a function of $f_D$ only (not of azimuth position). This makes the correction the same for all scatterers at the same Doppler frequency — it can be applied efficiently as an interpolation (shift) in the range direction, with the shift amount depending on the Doppler frequency column [CW, Ch. 6, Sec. 6.3.4, pp. 237–241].

After RCMC, each scatterer's energy lies entirely within a single range cell across all Doppler frequencies.

### Step 3: Azimuth Compression

Now each scatterer is localized in range but still spread across the Doppler (azimuth frequency) dimension. The spread is the azimuth chirp we derived in Section 5, with chirp rate $K_a$. **Azimuth compression** applies a matched filter in the azimuth direction, analogous to range compression [CW, Ch. 6, Sec. 6.3.5, pp. 241–243].

For each range cell (each column in the range-Doppler data), the azimuth matched filter has the form:

$$H_a(f_D) = \exp\left[j\pi \frac{f_D^2}{K_a}\right]$$

where $f_D$ is the Doppler frequency (the azimuth frequency variable) and $K_a$ is the azimuth FM rate. This filter is range-dependent (because $K_a$ depends on $R_0$), so it must be updated for each range cell.

After multiplying by this filter and inverse-transforming to the azimuth time domain, each scatterer's energy is compressed to a single pixel — the data is now a focused **single-look complex (SLC) image**. Each pixel is a complex number:

- Its **magnitude** represents the reflectivity of the scene at that location
- Its **phase** is the residual signal phase — it encodes the precise range to the scatterer modulo the wavelength

This phase is *not random noise*. It is a deterministic quantity set by the scatterer's geometry. Preserving it accurately through image formation is critical for all 3D techniques.

### Secondary Range Compression and High Squint

At this point we should define one more geometric quantity: the **squint angle** $\theta_{sq}$, which is the angle between the radar's line of sight and the zero-Doppler (broadside) direction — i.e., how far forward or backward the radar is looking relative to directly sideways.

When the squint angle is small (near zero — the radar looks approximately sideways), the three-step RDA described above works well. At larger squint angles, there is a coupling between range and azimuth that the basic RDA doesn't handle. This manifests as a range-dependent phase error called the **secondary range compression (SRC)** effect. Correcting it requires an additional filter applied in the 2D frequency domain [CW, Ch. 6, Sec. 6.4, pp. 249–261]. For our purposes (understanding 3D SAR), the low-squint case is sufficient, and we will not dwell on SRC.

### Multilook Processing

One more concept from the RDA chapter: **multilook processing** [CW, Ch. 6, Secs. 6.5–6.6, pp. 263–277]. The single-look complex image has full resolution but contains **speckle** — a granular noise pattern caused by the constructive and destructive interference of echoes from multiple small scatterers within each resolution cell. Speckle is a fundamental property of coherent imaging, not a system defect.

Multilook processing reduces speckle by splitting the azimuth bandwidth into $N_L$ sub-bands (called **looks**), forming $N_L$ independent lower-resolution images, and averaging their magnitudes. This reduces speckle variance by a factor of $N_L$ at the cost of degrading azimuth resolution by the same factor. For 3D applications, we typically work with the full-resolution single-look complex data (because we need the phase), so multilook processing is used only for visualization purposes.

## 9. A Different Perspective: The Polar Format Algorithm

The Range-Doppler Algorithm treats SAR processing as a sequence of 1D operations in range and azimuth. There is another way to think about SAR data that connects much more directly to 3D reconstruction. This is the **Polar Format Algorithm (PFA)**, and understanding it requires a new concept: **spatial frequency**.

### Spatial Frequency and k-Space

You already know temporal frequency: a signal $x(t)$ can be decomposed into sinusoidal components at different frequencies $f$ via the Fourier transform. Each frequency $f$ represents an oscillation rate in *time*.

**Spatial frequency** is the same concept applied to *space*. A 2D scene $g(x, y)$ — say, the reflectivity of the ground as a function of position — can be decomposed into sinusoidal components at different spatial frequencies via the 2D Fourier transform. We denote the spatial frequency variables as $k_x$ and $k_y$, where:

- $k_x$ is the spatial frequency in the $x$ (azimuth) direction, in radians per meter
- $k_y$ is the spatial frequency in the $y$ (range) direction, in radians per meter

The 2D Fourier transform of the scene is:

$$G(k_x, k_y) = \iint g(x, y) \, e^{-j(k_x x + k_y y)} \, dx \, dy$$

The space of all $(k_x, k_y)$ pairs is called **k-space** (or **wavenumber space**, since $k$ is the wavenumber — spatial frequency in radians per meter) [CGM, Ch. 3, Sec. 3.2, pp. 82–88].

### SAR as k-Space Sampling

The profound insight of the PFA is this: **each SAR measurement (one pulse, one frequency) is a sample of the scene's 2D Fourier transform** $G(k_x, k_y)$ at a specific point in k-space [CGM, Ch. 3, Sec. 3.2, pp. 82–88].

To see why, consider one transmitted pulse at a particular carrier frequency $f$ and from a particular look angle $\theta$ (the angle of the line of sight relative to some reference direction). The radar measures the round-trip response at that frequency and angle. This measurement is related to the Fourier component of the scene at the spatial frequency:

$$k_x = \frac{4\pi f}{c} \sin\theta, \quad k_y = \frac{4\pi f}{c} \cos\theta$$

The factor $4\pi/c$ converts temporal frequency to spatial wavenumber, accounting for the two-way path. The $\sin$ and $\cos$ project the wavenumber onto the azimuth and range axes based on the look angle.

As the radar sweeps through its bandwidth (varying $f$) at a fixed angle $\theta$, it samples points along a **radial line** in k-space (because the direction is fixed by $\theta$ while the distance from the origin is proportional to $f$). As the platform moves through the synthetic aperture (varying $\theta$), these radial lines fan out. The total collection of samples forms a **polar annulus** — a region in k-space shaped like a section of a ring [CGM, Ch. 3, Sec. 3.2, pp. 82–88].

### From Samples to Image

If SAR data are samples of $G(k_x, k_y)$ on a polar grid, then forming an image is, in principle, just an **inverse 2D Fourier transform**. But the FFT algorithm requires samples on a **rectangular** grid (uniformly spaced in $k_x$ and $k_y$). The PFA therefore has two main steps:

1. **Polar-to-rectangular interpolation**: resample the data from the polar grid onto a uniform rectangular grid in $(k_x, k_y)$. This is the computational bottleneck and must be done carefully to preserve phase accuracy [CGM, Ch. 4, Sec. 4.3, pp. 143–155].

2. **2D inverse FFT**: transform the resampled data from k-space back to the spatial domain $(x, y)$, producing the focused image.

### Why PFA Matters for 3D

Here is the critical connection. In 3D, the scene reflectivity is a function of three spatial coordinates: $g(x, y, z)$. Its 3D Fourier transform lives in a 3D k-space: $G(k_x, k_y, k_z)$.

A single SAR pass, at a fixed elevation angle, samples a **2D slice** of this 3D k-space. The orientation of the slice depends on the elevation angle — specifically, the incidence angle $\theta_i$ (the angle between the radar's line of sight and the vertical). Different elevation angles produce different slices, and **each slice is a 2D polar annulus** like the one described above [CGM, Ch. 3, Sec. 3.8, pp. 117–121].

If you collect multiple passes at different elevation angles (or equivalently, with the platform at different cross-track offsets, creating different **baselines**), each pass contributes a 2D slice at a different angle through 3D k-space. Together, these slices sample a 3D volume. A **3D inverse Fourier transform** then yields the 3D reflectivity function $g(x, y, z)$ — a 3D image of the scene, or equivalently, a **point cloud**.

This is the conceptual foundation of tomographic SAR. The PFA's k-space interpretation makes this extension natural and rigorous.

### PFA Limitations and Subpatch Processing

The PFA assumes that the wavefront from the radar is **planar** (flat) across the scene. This is a good approximation for small scenes at long range, but breaks down for large scenes or short ranges. When the assumption fails, scatterers at the edges of the scene are defocused [CGM, Ch. 3, Sec. 3.5, pp. 97–107].

The solution is **subpatch processing** [CGM, Ch. 4, Sec. 4.8, pp. 181–193]: divide the scene into smaller patches, each small enough that the planar wavefront assumption holds. Process each patch independently with the PFA, then mosaic the sub-images together. This preserves phase accuracy across the full scene.

## 10. Implementing the Polar Format: Practical Details

The theoretical elegance of the PFA meets practical friction in several areas, all addressed in detail by Carrara et al. [CGM, Ch. 4, pp. 133–193].

### Sampling Rate Conversion and Polyphase Filters

The data as collected has non-uniform spacing in k-space (because the polar grid has different sample densities at different angles). Before the polar-to-rectangular interpolation, the data must be resampled to a uniform spacing along each radial line. This is a **sampling rate conversion** problem, and Carrara et al. address it using **polyphase filters** — a computationally efficient structure for fractional resampling [CGM, Ch. 4, Secs. 4.1–4.2, pp. 133–143].

A **polyphase filter** is a set of sub-filters, each computing one output sample from a different fractional offset of the input. If you need to convert a sampling rate by a rational factor $P/Q$, the polyphase structure computes only the output samples you need, avoiding the wasteful approach of upsampling by $P$, filtering, and downsampling by $Q$.

### Polar Interpolation

The core resampling step — converting from polar to rectangular k-space coordinates — is a 2D interpolation problem [CGM, Ch. 4, Sec. 4.3, pp. 143–155]. The accuracy of this interpolation directly affects image quality, particularly the **sidelobe levels** of the point target response and the **phase accuracy** of the output image.

Carrara et al. discuss several interpolation kernels. The ideal kernel is the 2D **sinc function** (the Fourier transform of a rectangle), but it has infinite support and is impractical. Practical alternatives include truncated sinc kernels with window functions, and nearest-neighbor or bilinear interpolation (which are fast but introduce larger errors). The choice is a tradeoff between computational cost and image quality.

For 3D applications, phase accuracy is paramount — interpolation errors in k-space translate directly to phase errors in the image, which become height errors in interferometric or tomographic processing.

### Image Scale Factors and Distortion Correction

The PFA naturally produces an image in **slant-plane coordinates** — the coordinate system defined by the radar's line of sight, not by the ground surface. The image scale (meters per pixel) may differ in range and azimuth, and the image may have geometric distortions relative to a ground-plane map [CGM, Ch. 4, Secs. 4.5–4.6, pp. 159–171].

These distortions must be characterized and corrected if the image will be registered with other images (as required for interferometric or tomographic processing). The correction depends on the collection geometry — the radar's position, velocity, and look angle — which must be known precisely.

### Signal History Projections

When the 3D collection geometry is projected onto the 2D processing plane, the third dimension (elevation) is collapsed. **Signal history projections** describe exactly how this collapse happens [CGM, Ch. 4, Sec. 4.6, pp. 165–171]. Understanding the projection is essential for later *un*-collapsing the third dimension through multi-pass techniques. Specifically, it tells you how a scatterer's elevation offset maps to a range-azimuth shift in the 2D image — the very relationship that InSAR exploits.

## 11. The Enemy of 3D: Phase Errors

We have established that phase is the carrier of all geometric information in SAR — range, azimuth, and (through multi-pass techniques) elevation. Any corruption of the phase corrupts the geometry. Carrara et al. dedicate a full chapter to phase errors [CGM, Ch. 5, pp. 195–231].

### What Is a Phase Error?

A **phase error** is the difference between the phase the SAR processor *assumes* for a given measurement and the phase that was *actually* recorded. The processor's model says the phase should be $\phi_{model}(t)$; the actual phase is $\phi_{actual}(t)$. The error is:

$$\phi_{err}(t) = \phi_{actual}(t) - \phi_{model}(t)$$

This error can vary with slow time $t$ (across the aperture), with fast time $\tau$ (across range), and with position in the scene.

### Sources of Phase Error

**Platform motion measurement errors** [CGM, Ch. 5, Sec. 5.3, pp. 207–217]: The SAR processor needs to know the radar's position $\mathbf{p}(t)$ at every pulse time. This comes from navigation sensors — typically a combination of **GPS** (Global Positioning System, providing absolute position accurate to centimeters with differential corrections) and **INS** (Inertial Navigation System, providing high-rate relative position changes by integrating accelerometer and gyroscope measurements). Any error in $\mathbf{p}(t)$ creates a phase error:

$$\phi_{err}(t) = -\frac{4\pi}{\lambda} \Delta R(t)$$

where $\Delta R(t)$ is the position error projected along the line of sight to the scatterer. At X-band ($\lambda = 3$ cm), a position error of just 1 mm produces a phase error of about 24 degrees.

**Propagation effects** [CGM, Ch. 5, Sec. 5.1, pp. 195–201]: The electromagnetic wave passes through the atmosphere — both the **troposphere** (the lower atmosphere, where weather occurs) and the **ionosphere** (the upper atmosphere, where solar radiation ionizes gas molecules). Both layers introduce delays that vary with time and position. For a single SAR image, these delays are mostly constant across the aperture and cancel out during processing. But for interferometric or tomographic SAR, where two or more images are compared, the atmosphere was different for each pass. The *differential* delay becomes a phase error that directly corrupts height estimates.

**Moving targets** [CGM, Ch. 5, Sec. 5.5, pp. 225–231]: The SAR processor assumes all scatterers are stationary. A scatterer moving with velocity $v_r$ along the radar's line of sight has an additional range change of $v_r \cdot t$, producing an additional linear phase term. This causes the scatterer to appear **shifted in azimuth** (displaced from its true position) and, if the motion is non-constant, **defocused**. For 3D reconstruction, moving scatterers are problematic because their phase is inconsistent between passes collected at different times.

### How Phase Errors Affect the Image

Carrara et al. classify phase errors by their polynomial order [CGM, Ch. 5, Sec. 5.1, pp. 195–201]:

- **Constant phase error** ($\phi_{err} = a_0$): shifts the phase of the focused pixel but does not affect the image magnitude. Invisible in a single image, but critical for interferometry where phase differences are measured.
- **Linear phase error** ($\phi_{err} = a_1 t$): shifts the scatterer's apparent position in azimuth. The shift is proportional to $a_1$.
- **Quadratic phase error** ($\phi_{err} = a_2 t^2$): defocuses the image — the point target response broadens and its peak drops. This is the most visually obvious degradation.
- **Higher-order errors**: produce asymmetric sidelobes, paired echoes (ghost images), and other artifacts.

For 2D imaging, the tolerance for phase errors is relatively generous — quadratic errors up to $\pi/2$ radians (90 degrees) cause only mild degradation. For 3D reconstruction, the requirements are far more stringent. A constant phase error of $\pi/4$ radians (45 degrees) across an interferometric pair translates to a height error of potentially several meters, depending on the baseline geometry.

## 12. Fixing Phase from the Data Itself: Autofocus

When navigation sensors cannot provide sufficient phase accuracy — as is often the case, especially for airborne platforms with turbulence — **autofocus** algorithms estimate and correct the residual phase errors directly from the SAR data [CGM, Ch. 6, pp. 233–287].

### Mapdrift Autofocus

The simplest autofocus technique is **mapdrift** [CGM, Ch. 6, Sec. 6.1, pp. 233–239]. The idea:

1. Divide the synthetic aperture into two equal halves (two **sub-apertures**)
2. Process each sub-aperture independently into a low-resolution image
3. Cross-correlate the two images to measure their relative shift

If there are no phase errors, the two images are identical (except for resolution). If there is a quadratic phase error, the two sub-aperture images will be shifted relative to each other in azimuth — because a quadratic phase error looks like a different linear phase (i.e., a different azimuth shift) in each half of the aperture. The measured shift is converted to a quadratic phase correction and applied.

Mapdrift corrects only the quadratic (defocus) term. It cannot estimate higher-order phase errors.

### Multiple Aperture Mapdrift

**Multiple aperture mapdrift** extends mapdrift by dividing the aperture into many sub-apertures instead of just two [CGM, Ch. 6, Sec. 6.2, pp. 239–247]. Each pair of adjacent sub-apertures gives one shift measurement, and the collection of shifts traces out the phase error as a function of time. This can capture higher-order phase variations, at the cost of reduced estimation accuracy per measurement (because each sub-aperture is shorter and produces a noisier image).

### Phase Gradient Autofocus (PGA)

**Phase gradient autofocus** is the most powerful and widely used technique [CGM, Ch. 6, Sec. 6.4, pp. 255–271; Wahl et al. 1994]. It can estimate **arbitrary** (non-parametric) phase errors. The algorithm has four steps, applied iteratively:

1. **Select strong scatterers**: in the current image, identify the brightest pixels — these are point-like scatterers with high signal-to-noise ratio whose phase history is most sensitive to phase errors.

2. **Window and circularly shift**: for each selected scatterer, extract its azimuth phase history (from the range-compressed, range-aligned data). Circularly shift the history so the scatterer's peak is centered. Apply a window to isolate the scatterer from its neighbors.

3. **Estimate the phase error**: the windowed, shifted phase histories of all selected scatterers should be identical (up to noise) if there are no phase errors. Any deviation is the phase error. Average the phase gradients (derivatives) of the histories across all selected scatterers to estimate the common phase error gradient. Integrate the gradient to get the phase error function.

4. **Correct and iterate**: apply the estimated phase error correction to the data and re-form the image. Repeat from step 1 until the estimated correction is negligible.

PGA converges in 3–5 iterations and works well even on scenes without strong isolated scatterers, because it averages over many scatterers. It is effective because it treats the phase error as a function of slow time only (space-invariant across the scene).

### Prominent Point Processing

**Prominent point processing** [CGM, Ch. 6, Sec. 6.5, pp. 271–281] extends autofocus to handle **space-variant** phase errors — errors that differ for different parts of the scene. It uses isolated bright scatterers (prominent points) as phase references at known locations throughout the image. The phase error at each prominent point is estimated independently, and the errors are interpolated across the scene.

This is particularly important for 3D applications, where multi-pass data may have spatially varying phase errors due to atmospheric turbulence or inaccurate motion compensation at large scene extents.

## 13. The Wavenumber Domain: The Omega-K Algorithm

We have now seen two SAR image formation algorithms: the Range-Doppler Algorithm (Section 8) and the Polar Format Algorithm (Section 9). There is a third algorithm that provides yet another perspective — one that makes the spatial frequency interpretation explicit throughout the entire processing chain. This is the **Omega-K algorithm** (also called the **wavenumber domain algorithm** or $\omega$-$k$ algorithm) [CW, Ch. 8, pp. 313–357].

### The Name: What Are Omega and k?

The name comes from the two frequency variables:
- $\omega$ (omega) — **temporal angular frequency**, related to the radar's operating frequency. Specifically, $\omega = 2\pi f$ where $f$ is the frequency. In the SAR context, $\omega$ varies across the radar bandwidth.
- $k$ — **wavenumber** (spatial angular frequency), related to position. Specifically, $k = 2\pi / \lambda = \omega / c$ for free-space propagation. The wavenumber $k$ describes how rapidly the wave oscillates in space.

The Omega-K algorithm transforms the SAR data from the $(\omega, k_{azimuth})$ domain (the radar's natural frequency coordinates) into the $(k_x, k_y)$ domain (the scene's spatial frequency coordinates).

### The Algorithm

The Omega-K algorithm proceeds as follows [CW, Ch. 8, Secs. 8.1–8.5, pp. 313–349]:

1. **2D FFT**: transform the raw SAR data from the $(\tau, t)$ domain (fast time, slow time) to the 2D frequency domain — range frequency $f_\tau$ and azimuth frequency $f_D$ (Doppler frequency). The result is the data's 2D spectrum $S(f_\tau, f_D)$.

2. **Reference function multiply**: multiply $S(f_\tau, f_D)$ by a reference function that removes the phase history of a scatterer at a reference range $R_{ref}$. This is analogous to matched filtering but done in 2D. After this step, the phase of each scatterer depends only on its *offset* from the reference position.

3. **Stolt interpolation**: this is the key step. The data is currently sampled on a grid of $(f_\tau, f_D)$ — the radar's natural frequency variables. But the scene's spatial frequencies are $(k_x, k_y)$, which are related to $(f_\tau, f_D)$ by a *nonlinear* mapping:

$$k_y = \sqrt{\left(\frac{4\pi (f_0 + f_\tau)}{c}\right)^2 - \left(\frac{2\pi f_D}{V}\right)^2}$$

$$k_x = \frac{2\pi f_D}{V}$$

where $f_0$ is the carrier frequency, $f_\tau$ is the range frequency offset from carrier, $f_D$ is the Doppler frequency, $V$ is the platform velocity, and $c$ is the speed of light.

The $k_x$ mapping is linear (a simple scaling), but the $k_y$ mapping involves a square root — it is nonlinear. **Stolt interpolation** (named after seismologist R. H. Stolt, who developed the analogous technique for seismic migration) resamples the data from the $(f_\tau, f_D)$ grid to a uniform $(k_x, k_y)$ grid [CW, Ch. 8, Sec. 8.4, pp. 326–341; Cafforio et al. 1991].

4. **2D inverse FFT**: transform from $(k_x, k_y)$ back to $(x, y)$, producing the focused image.

### Why Stolt Interpolation Is Remarkable

Cumming and Wong show that this single interpolation step simultaneously accomplishes *everything* the Range-Doppler Algorithm does in three separate steps [CW, Ch. 8, Sec. 8.5, pp. 341–349]:

- **Range cell migration correction** — the nonlinear mapping in $k_y$ accounts for the curved trajectory of each scatterer's energy in the range-azimuth data
- **Secondary range compression** — the range-dependent phase coupling between range and azimuth is handled exactly
- **Azimuth compression** — the azimuth phase history is compressed to a point

The Omega-K algorithm makes no approximations (in its exact form). The Range-Doppler Algorithm approximates the range equation when performing RCMC and neglects SRC in the low-squint case; the Omega-K algorithm handles both effects exactly through the Stolt mapping.

### Multiple Interpretations

Cumming and Wong provide three complementary interpretations of the Stolt mapping [CW, Ch. 8, Secs. 8.4.1–8.4.3, pp. 326–340]:

1. **Via Fourier transform properties**: the Stolt mapping is a change of variable in the 2D Fourier integral that converts the radar's natural frequency coordinates to the scene's spatial frequency coordinates.

2. **Via the region of support**: in the $(f_\tau, f_D)$ domain, the data occupies a rectangular region. After Stolt mapping to $(k_x, k_y)$, it occupies a *warped* region — a "bowtie" shape. This warping is precisely what removes range cell migration.

3. **Via sampling geometry**: each $(f_\tau, f_D)$ pair corresponds to a specific $(k_x, k_y)$ point in the scene's k-space. The Stolt mapping explicitly computes where in k-space each radar measurement belongs.

All three interpretations reinforce the same insight: SAR data are samples of the scene's spatial frequency content, and image formation is the process of placing those samples on the correct k-space grid and inverse-transforming.

### Connection to 3D

This is where the Omega-K perspective pays off for 3D reconstruction. The Stolt mapping places SAR data into 2D k-space $(k_x, k_y)$. But as we discussed in the PFA section, a single pass samples a 2D *slice* of 3D k-space $(k_x, k_y, k_z)$.

When you have multiple passes at different elevation angles (different baselines), each pass contributes data at a different value of $k_z$. The elevation spatial frequency is [Reigber & Moreira, 2000]:

$$k_z = \frac{4\pi B_\perp}{\lambda R \sin\theta}$$

Let's define each variable carefully:
- $k_z$ — the **elevation spatial frequency**, in radians per meter. It represents the rate at which the interferometric phase changes with elevation.
- $B_\perp$ — the **perpendicular baseline**, in meters. This is the component of the distance between two passes that is perpendicular to the line of sight. A larger baseline gives a higher $k_z$ (finer elevation sampling).
- $\lambda$ — the radar wavelength
- $R$ — the slant range from the radar to the scene
- $\theta$ — the **incidence angle** — the angle between the radar's line of sight and the local vertical (nadir direction)

Each pass with a different $B_\perp$ contributes a measurement at a different $k_z$. Collecting $N$ passes gives $N$ samples along the $k_z$ axis for each $(k_x, k_y)$ point. This builds up a 3D k-space dataset.

## 14. From Imaging to Elevation: Interferometric SAR

Everything developed so far — the signal model, the phase equation, the image formation algorithms, the understanding of phase errors and their correction — converges in **interferometric SAR (InSAR)** [CGM, Ch. 9, pp. 345–393; Bamler & Hartl, 1998].

### The Setup

InSAR requires two SAR images of the same scene, collected from slightly different vantage points. The separation between the two vantage points is called the **baseline**, denoted $B$. This is a vector with both magnitude and direction. Two components matter:

- $B_\parallel$ — the **parallel baseline**: the component of $B$ along the line of sight. This affects the relative range to the scene and causes a spectral shift.
- $B_\perp$ — the **perpendicular baseline**: the component of $B$ perpendicular to the line of sight. This is what creates sensitivity to elevation.

The two images can come from:
- **Single-pass InSAR**: two antennas mounted on the same platform, physically separated (e.g., the Space Shuttle Radar Topography Mission / SRTM). The baseline is fixed and known precisely. Atmospheric effects are common to both images and cancel.
- **Repeat-pass InSAR**: the same radar revisits the scene on a different orbit or flight path. The baseline varies naturally. Atmospheric effects differ between passes and introduce errors.

### The Interferometric Phase

Each image is a 2D array of complex numbers — magnitude and phase at each pixel. After carefully **co-registering** the two images (aligning them to sub-pixel accuracy so that corresponding pixels overlap), we form the **interferogram** by multiplying one image by the complex conjugate of the other, pixel by pixel:

$$I(x, y) = s_1(x, y) \cdot s_2^*(x, y)$$

where $s_1$ and $s_2$ are the two complex images and $^*$ denotes complex conjugation.

The phase of each pixel in the interferogram is the **interferometric phase**:

$$\Delta\phi(x, y) = \angle I(x, y) = \phi_1(x, y) - \phi_2(x, y)$$

This is the phase *difference* between the two images at each pixel. It depends on several things:

1. **Flat-earth phase**: even for a perfectly flat scene, the two different vantage points produce different ranges to each point, creating a phase difference that varies systematically across the scene.
2. **Topographic phase**: the part that encodes elevation — the quantity we want to extract.
3. **Atmospheric phase**: differential atmospheric delay between the two passes.
4. **Noise**: decorrelation due to thermal noise, baseline decorrelation, or temporal changes in the scene between passes.

### From Phase Difference to Height

After removing the flat-earth phase (which can be computed from the known orbit geometry), the remaining phase is approximately [CGM, Ch. 9, Sec. 9.3, pp. 361–375]:

$$\Delta\phi = \frac{4\pi B_\perp}{\lambda R \sin\theta} \cdot h$$

where:
- $\Delta\phi$ — the **topographic interferometric phase**, in radians
- $B_\perp$ — the perpendicular baseline
- $\lambda$ — the radar wavelength
- $R$ — the slant range
- $\theta$ — the incidence angle
- $h$ — the **height** of the scatterer above the reference surface

This is the central equation of InSAR. It says that the phase difference is *directly proportional to height*, with a proportionality constant that depends on the geometry (baseline, range, angle, wavelength).

The **height sensitivity** — how much the phase changes per meter of height — is:

$$\frac{\partial \Delta\phi}{\partial h} = \frac{4\pi B_\perp}{\lambda R \sin\theta}$$

A larger perpendicular baseline $B_\perp$ gives higher sensitivity (more phase change per meter of height), which means better height precision. But too large a baseline causes **baseline decorrelation** — the two images see slightly different scattering geometries, reducing the correlation between them.

The maximum unambiguous height — the height change that produces a full $2\pi$ phase cycle — is called the **height of ambiguity**:

$$h_a = \frac{\lambda R \sin\theta}{2 B_\perp}$$

Heights larger than $h_a$ cause the phase to wrap around past $2\pi$, creating ambiguity that must be resolved.

### Phase Unwrapping

The interferometric phase is measured **modulo $2\pi$** — the radar can only measure the fractional part of the phase cycle. If the terrain height spans more than one height of ambiguity $h_a$, the measured phase wraps around multiple times, creating a pattern of **fringes** (bands where the phase cycles through $-\pi$ to $\pi$).

**Phase unwrapping** is the process of recovering the absolute (unwrapped) phase from the wrapped measurements. This is one of the most challenging problems in InSAR processing. Methods include:

- **Branch-cut methods**: identify locations where the phase is inconsistent (residues) and connect them with branch cuts that the unwrapping path must not cross
- **Least-squares methods**: minimize the difference between the gradient of the unwrapped phase and the gradient of the wrapped phase
- **Network flow methods**: formulate unwrapping as a minimum-cost flow problem on a network

Each method has tradeoffs in accuracy, computational cost, and robustness to noise.

### The InSAR Processing Chain

Putting it all together, the InSAR processing chain is:

1. **Form two SLC images** using any SAR image formation algorithm (RDA, PFA, Omega-K), preserving phase
2. **Co-register** the images to sub-pixel accuracy
3. **Form the interferogram** by complex multiplication
4. **Remove flat-earth phase** using the known geometry
5. **Filter** the interferogram to reduce noise (optional but common)
6. **Unwrap** the phase
7. **Convert** unwrapped phase to height using the phase-to-height equation
8. **Geocode** — map the result from radar coordinates (range, azimuth) to geographic coordinates (latitude, longitude, elevation)

The output is a **digital elevation model (DEM)** — a 2.5D representation where each pixel has one height value. It is "2.5D" because it can only assign one height per pixel — if multiple scatterers exist at different heights above the same ground location (e.g., the top and bottom of a building), they are superimposed in the same pixel and InSAR reports only a blended height. Resolving this requires tomographic SAR.

## 15. The Full 3D: Tomographic SAR

**Tomographic SAR (TomoSAR)** extends InSAR from two passes to many, resolving the elevation dimension explicitly [Reigber & Moreira, 2000; Zhu & Bamler, 2010].

### The Concept

In InSAR, two passes provide one phase difference per pixel, which yields one height estimate. In TomoSAR, $N$ passes (with $N$ different baselines) provide $N$ complex measurements per pixel. Each measurement samples the scene's reflectivity at a different elevation spatial frequency $k_z$:

$$k_z^{(n)} = \frac{4\pi B_\perp^{(n)}}{\lambda R \sin\theta}$$

where $B_\perp^{(n)}$ is the perpendicular baseline of the $n$-th pass.

For a given range-azimuth pixel, the $N$ measurements form a 1D signal sampled at $N$ different $k_z$ values. This signal is the **elevation spectrum** — the Fourier transform of the scene's reflectivity profile in the elevation direction. By inverting this transform (spectral estimation along $k_z$), we recover the reflectivity as a function of height $z$ — revealing how many scatterers are present and at what heights.

### Elevation Resolution

The ability to resolve scatterers at different heights depends on how finely we sample the $k_z$ axis. The elevation resolution is [Reigber & Moreira, 2000]:

$$\delta_z = \frac{\lambda R \sin\theta}{2 \Delta B_\perp}$$

where $\Delta B_\perp$ is the **total perpendicular baseline span** — the difference between the largest and smallest baselines. This is analogous to the range resolution $\delta_r = c/(2B)$, where bandwidth determines resolution.

For example, at X-band ($\lambda = 0.03$ m), $R = 10$ km, $\theta = 45°$, and $\Delta B_\perp = 100$ m:

$$\delta_z = \frac{0.03 \times 10000 \times 0.707}{2 \times 100} \approx 1.06 \text{ m}$$

So with 100 meters of total baseline span, you can resolve scatterers separated by about 1 meter in elevation.

### Spectral Estimation Methods

The simplest approach is a **discrete Fourier transform** (DFT) along the $k_z$ samples — this is the direct analog of azimuth compression, but in the elevation direction. However, in practice, the number of passes $N$ is small (often 5–30) and the baselines are non-uniformly distributed. The DFT produces high sidelobes and limited resolution in this regime.

Modern TomoSAR systems use more sophisticated spectral estimation methods:

**Capon beamforming** (also called the **minimum variance distortionless response** or **MVDR** estimator): an adaptive method that forms a narrow spectral peak at each $k_z$ by minimizing the output power subject to a unity-gain constraint at the frequency of interest. It provides better resolution than the DFT but requires estimating the data covariance matrix, which is noisy when $N$ is small.

**MUSIC** (Multiple Signal Classification): a subspace-based super-resolution method. It decomposes the data covariance matrix into signal and noise subspaces and identifies the $k_z$ values where the signal subspace has energy. It can resolve scatterers closer together than the Fourier resolution limit, but requires knowing the number of scatterers per pixel in advance.

**Compressed sensing / L1 regularization** [Zhu & Bamler, 2010]: exploits the fact that most pixels contain only one or a few discrete scatterers — the elevation profile is **sparse**. By minimizing the L1 norm (sum of absolute values) of the elevation profile subject to data consistency, these methods achieve super-resolution from fewer passes than the DFT would require. This is the most modern approach and has been demonstrated successfully on spaceborne data (TerraSAR-X).

### The Output: A 3D Point Cloud

The output of TomoSAR processing is, for each range-azimuth pixel, a set of detected scatterers at specific heights with associated reflectivities. Collecting these across all pixels produces a set of 3D coordinates $(x, y, z)$ and reflectivities — a **3D point cloud**.

Unlike the 2.5D DEM from InSAR, this point cloud can represent:
- **Building facades**: vertical surfaces produce scatterers at the same ground location but different heights
- **Vegetation layers**: the canopy top and the ground underneath appear at different elevations
- **Infrastructure under canopies**: bridges, roads, and structures hidden by tree cover

### What It All Requires

The entire TomoSAR pipeline rests on the foundations we built in earlier sections:

- **Phase preservation in image formation** (Sections 8–10): the image formation algorithm — whether RDA, PFA, or Omega-K — must produce complex images whose phase is the true signal phase, not an artifact of processing approximations
- **Phase error correction** (Sections 11–12): autofocus must achieve sub-wavelength accuracy within each pass, and inter-pass phase calibration must account for atmospheric and orbital/trajectory errors between passes
- **Geometric understanding** (Sections 7, 9, 13): the mapping from phase measurements to 3D coordinates depends on knowing the collection geometry (platform positions, baselines, look angles) precisely, and understanding how the k-space sampling pattern (PFA, Omega-K) extends to three dimensions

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
| Pulse compression and range resolution | [CGM] Ch. 2, Sec. 2.3 | 20–26 |
| Synthetic aperture and azimuth resolution | [CGM] Ch. 2, Sec. 2.4 | 26–36 |
| SAR coherence requirements | [CGM] Ch. 2, Sec. 2.5 | 36–46 |
| Range-Doppler algorithm | [CW] Ch. 6, Secs. 6.1–6.3 | 225–249 |
| Range compression | [CW] Ch. 6, Sec. 6.3.2 | 233 |
| RCMC | [CW] Ch. 6, Sec. 6.3.4 | 237–241 |
| Azimuth compression | [CW] Ch. 6, Sec. 6.3.5 | 241–243 |
| High squint and SRC | [CW] Ch. 6, Sec. 6.4 | 249–261 |
| Multilook processing | [CW] Ch. 6, Secs. 6.5–6.6 | 263–277 |
| k-space / polar format concept | [CGM] Ch. 3, Sec. 3.2 | 82–88 |
| Polar format algorithm theory | [CGM] Ch. 3, Secs. 3.1–3.5 | 79–107 |
| PFA 3D extension | [CGM] Ch. 3, Sec. 3.8 | 117–121 |
| PFA geometric distortion and errors | [CGM] Ch. 3, Secs. 3.6–3.9 | 107–131 |
| Polar interpolation | [CGM] Ch. 4, Sec. 4.3 | 143–155 |
| Sampling rate conversion / polyphase filters | [CGM] Ch. 4, Secs. 4.1–4.2 | 133–143 |
| Image scale and distortion correction | [CGM] Ch. 4, Secs. 4.5–4.6 | 159–171 |
| Signal history projections | [CGM] Ch. 4, Sec. 4.6 | 165–171 |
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
