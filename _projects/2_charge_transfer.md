---
layout: page
title: Photoinduced charge transfer and phase transitions
description: Prussian blue analogues, polarons and strain waves
importance: 2
category: research
related_publications: true
---

In Prussian blue analogues and related materials, light can move an electron from one metal ion to another. This changes
the magnetic and optical properties of the material. We study how these local charge-transfer events, which start as
small polarons, can grow into a cooperative and macroscopic phase transition
{% cite privault2024polarons azzolina2021mnfe zerdane2017prussian %}. Some of these transitions can be triggered by a
single laser shot {% cite azzolina2019single %}.

### Example: from small polarons to a macroscopic transition in RbMnFe

The Prussian blue analogue RbMn₀.₉₄Co₀.₀₆[Fe(CN)₆] switches from a low-temperature Mn³⁺–N–C–Fe²⁺ phase to a
high-temperature Mn²⁺–N–C–Fe³⁺ phase by intermetallic charge transfer. Its thermal hysteresis is 75 K wide and centred
at room temperature, so a single laser pulse can switch it permanently. Since every shot leaves a switched sample, we
used a streaming powder set-up: sub-micrometre crystals dispersed in ethanol flow through a liquid jet, and each
560 nm pump pulse meets fresh crystals in the low-temperature phase. A femtosecond infrared pulse probes the C≡N
stretching band around 2100 cm⁻¹, with a time resolution of about 140 fs {% cite privault2024polarons %}.

<div class="row justify-content-center mt-3">
  <div class="col-sm mt-3 mt-md-0" style="max-width: 70%; min-width: 300px; margin: 0 auto;">
    {% include figure.liquid path="assets/img/research/angew2024_fig1a.png" class="img-fluid rounded z-depth-1" zoomable=true alt="Streaming powder femtosecond infrared spectroscopy set-up with a 560 nm pump, an infrared probe and a liquid jet of RbMnFe crystals" %}
  </div>
</div>
<div class="caption">
  Figure 1. Streaming powder infrared spectroscopy: crystals in the low-temperature (LT) phase are pumped at 560 nm in a
  liquid jet and probed in the infrared. Inset: thermal hysteresis of χ<sub>M</sub>T between the LT and
  high-temperature (HT) phases. From ref. (a).
</div>

The C≡N vibration is a direct marker of the local charge state: the Mn³⁺–N–C–Fe²⁺ bridges of the low-temperature
phase give a broad band near 2100 cm⁻¹, while the Mn²⁺–N–C–Fe³⁺ bridges of the high-temperature phase give a narrow
band at 2157 cm⁻¹. One nanosecond after excitation, the photoinduced change has the same shape as the change between the
two thermal phases: the light has driven the phase transition. Following this band in time shows that the pump first
creates small, local charge-transfer polarons within about 250 fs. Above a threshold fluence, these polarons drive the
cooperative transition to the high-temperature phase within about 100 ps.

<div class="row justify-content-center mt-3">
  <div class="col-sm mt-3 mt-md-0" style="max-width: 50%; min-width: 280px; margin: 0 auto;">
    {% include figure.liquid path="assets/img/research/angew2024_fig1bc.png" class="img-fluid rounded z-depth-1" zoomable=true alt="Infrared absorption spectra of the LT and HT phases, and thermally induced versus photoinduced difference spectra" %}
  </div>
</div>
<div class="caption">
  Figure 2. (b) Infrared absorption of the LT (blue) and HT (red) phases in the C≡N stretching region. (c) Change in
  optical density for the full thermal LT→HT conversion (black) and photoinduced change 1 ns after excitation
  (orange, ×3). From ref. (a).
</div>

### Example: a strain wave carries a semiconductor-to-metal transition in Ti₃O₅

Ti₃O₅ nanocrystals switch between a semiconducting β phase and a metallic λ phase. The transition is strongly first
order and the metallic phase has a much larger unit cell (+6.4% in volume), so the lattice has to deform for the
transition to happen. Using femtosecond X-ray powder diffraction at SwissFEL (see the
[X-ray techniques page]({% link _pages/techniques-xray.md %})) we followed, in the same measurement, the atomic
positions, the unit-cell volumes and the fraction of each phase {% cite mariette2021strain %}.

Figure 3 sums up the picture that came out of this study. The laser pulse is absorbed in the first ≈ 65 nm below the
surface. Within a few hundred femtoseconds it weakens the Ti–Ti dimers that hold the semiconducting state: these local
distortions act as a sudden internal stress. The crystal cannot expand everywhere at once. It relaxes by sending a
strain wave from the surface into the bulk at the speed of sound, about 6.5 km/s (6.5 nm per picosecond). Behind this
front the lattice is expanded, and this is where the β crystallites turn metallic: **the phase front moves with the
acoustic front**. It stops after ≈ 16 ps, when it reaches ≈ 100 nm, the average size of the nanocrystals, while the
strain wave itself keeps travelling.

<div class="row justify-content-center mt-3">
  <div class="col-sm mt-3 mt-md-0" style="max-width: 85%; min-width: 300px; margin: 0 auto;">
    {% include figure.liquid path="assets/img/research/ti3o5_strainwave_scheme.png" class="img-fluid rounded z-depth-1" zoomable=true alt="Schematic of a strain wave travelling from the surface into Ti3O5 at four delays, with the metallic phase growing behind the front up to 100 nm" %}
  </div>
</div>
<div class="caption">
  Figure 3. Schematic of the strain-wave pathway. Each row is a snapshot at a given delay after the laser pulse: the
  black line is the strain η(z, t) calculated with the Thomsen model used in ref. (b) (laser penetration 65 nm, sound
  speed 6.5 km/s), and the strip below shows the crystal, blue where it is still semiconducting and orange where it has
  become metallic. Heights are exaggerated.
</div>

The experimental signature of this mechanism is in Figure 4. The volume of the metallic cell (a) and the metallic phase
fraction (c) both grow **linearly** in time up to ≈ 16 ps, then level off. A nucleation-and-growth process would give an
S-shaped (sigmoidal) curve instead. At the same 16 ps, the semiconducting β cell is at its most compressed: it is
squeezed by the expanding metallic layer next to it, and only then expands in turn. The bulk peak broadening
(microstrain, light orange in a) is also largest when the front reaches the end of the crystallites. The simple elastic
model (b, d) reproduces all these features, with the black vertical line marking the time the acoustic front needs to
cross 100 nm.

<div class="row justify-content-center mt-3">
  <div class="col-sm mt-3 mt-md-0" style="max-width: 75%; min-width: 300px; margin: 0 auto;">
    {% include figure.liquid path="assets/img/research/natcommun2021_fig4.png" class="img-fluid rounded z-depth-1" zoomable=true alt="Measured and calculated evolution of unit-cell volumes, microstrain and metallic phase fraction in Ti3O5 during the first 50 ps" %}
  </div>
</div>
<div class="caption">
  Figure 4. (a, c) Results of the Rietveld refinement: volume change and microstrain of the λ phase (a), volume change of
  the β phase and change of the λ phase fraction (c). (b, d) Same quantities calculated with the strain-wave model. The
  black line marks ≈ 16 ps, the time for the acoustic front to travel 100 nm. From ref. (b).
</div>

Figure 5 shows what happens next, from picoseconds to microseconds, by combining the SwissFEL data (grey triangles,
≈ 600 fs resolution) with measurements at the ESRF beamline ID09 (magenta squares, 100 ps resolution). Two very
different steps appear. The first, during the first ≈ 20 ps (left, linear time axis), is the elastic step described
above: it brings about a fifth of the final change. The second is much slower (right, logarithmic axis): the metallic
fraction keeps growing up to ≈ 100 ns, the time needed for heat to diffuse over ≈ 200 nm, and reaches about 30% of the
β crystallites in the probed volume. At this fluence the transformation is not permanent, and the sample returns to
equilibrium within about 10 µs. The strain-wave step is therefore several decades faster than the thermal one: it is
the coherent, ultrafast route to the macroscopic phase change.

<div class="row justify-content-center mt-3">
  <div class="col-sm mt-3 mt-md-0" style="max-width: 55%; min-width: 280px; margin: 0 auto;">
    {% include figure.liquid path="assets/img/research/natcommun2021_fig6.png" class="img-fluid rounded z-depth-1" zoomable=true alt="Normalized metallic phase fraction in Ti3O5 from picoseconds to microseconds, measured at SwissFEL and ESRF" %}
  </div>
</div>
<div class="caption">
  Figure 5. Change of the metallic λ phase fraction, normalized to its maximum, from −0.05 ns to the microsecond range.
  Grey triangles: SwissFEL (6.5 keV, grazing angle 0.50°); magenta squares: ESRF ID09 (11.5 keV, grazing angle 0.35°).
  The time axis is linear up to 0.1 ns and logarithmic beyond. From ref. (b).
</div>

### Theory

To describe these transformations, we developed a Landau theory that couples non-symmetry-breaking and
symmetry-breaking order parameters {% cite azzolina2020landau azzolina2021landau %}.

<p class="text-muted" style="font-size: 0.85rem">
  Figure credits: (a) G. Privault <em>et al.</em>, <em>Angew. Chem. Int. Ed.</em> <strong>63</strong>, e202408284 (2024),
  Figure 1, shown in two parts. © 2024 The Authors, published by Wiley-VCH under a
  <a href="https://creativecommons.org/licenses/by-nc-nd/4.0/">CC BY-NC-ND 4.0</a> licence.
  <a href="https://doi.org/10.1002/anie.202408284">doi:10.1002/anie.202408284</a><br>
  (b) C. Mariette <em>et al.</em>, <em>Nat. Commun.</em> <strong>12</strong>, 1239 (2021), Figures 4 and 6, reproduced
  under a <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a> licence (margins trimmed).
  <a href="https://doi.org/10.1038/s41467-021-21316-y">doi:10.1038/s41467-021-21316-y</a>. Figure 3 is an original
  schematic based on the model of ref. (b).
</p>
