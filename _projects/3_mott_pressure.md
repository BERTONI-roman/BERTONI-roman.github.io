---
layout: page
title: Spectroscopy of coherent phonons under pressure
description: Ultrafast optical spectroscopy across pressure-driven phase transitions
importance: 3
category: research
related_publications: true
---

We combine ultrafast optical spectroscopy with hydrostatic pressure to follow how materials respond to light close to a
phase transition. An ultrashort pump pulse launches coherent phonons, the in-phase vibrations of the atoms, which appear
as oscillations in the transient optical signal. Tracking them as pressure tunes the material shows how the lattice and
the electronic dynamics change on approaching the transition.

## The setup: femtosecond spectroscopy in a helium gas pressure cell

Most studies of photo-induced phase transitions explore the phase diagram by changing the temperature only. Adding
hydrostatic pressure as a second, finely tunable parameter gives access to new regions of the phase diagram, in
particular the vicinity of transition lines and critical points. We therefore built a high-pressure helium gas cell
coupled to broadband femtosecond pump–probe spectroscopy {% cite privault2022v2o3 %}.

The sample sits inside the cell, surrounded by helium gas, behind a sapphire window (Figure 1). Pump and probe beams
pass through a holed parabolic mirror and reach the sample at quasi-normal incidence, so that both the reflected and
the transmitted light can be measured. The cell itself is compact (Figure 2).

<div style="display: flex; flex-wrap: wrap; gap: 1.5rem; justify-content: center; align-items: center; margin-top: 1rem;">
  <div style="flex: 0 1 55%; min-width: 280px;">
    {% include figure.liquid loading="eager" path="assets/img/research/prr2024_fig2.jpg" class="img-fluid rounded z-depth-1" zoomable=true alt="Scheme of the setup: sample in the pressure cell behind an optical window, with the 800 nm pump and supercontinuum probe beams" %}
  </div>
  <div style="flex: 0 1 30%; min-width: 200px;">
    {% include figure.liquid path="assets/img/research/epjst2023_fig16.png" class="img-fluid rounded z-depth-1" zoomable=true alt="Transverse cut of the pressure gas cell showing the two sapphire windows and the sample area" %}
  </div>
</div>
<div class="caption">
  <b>Figure 1</b> (left, Fig. 2 in ref. b). Scheme of the experiment: the sample is placed in the helium pressure cell
  (0–7 kbar) behind an optical window; the 800-nm, 65-fs pump and the supercontinuum probe pass through a holed
  parabolic mirror. <b>Figure 2</b> (right, Fig. 16 in ref. a). Transverse cut of the gas cell with its dimensions. The two
  sapphire windows are shown in blue and the sample area in red.
</div>

**Main specifications** {% cite privault2022v2o3 gauthier2024v2o3 %}:

- **Pressure range:** 1 bar to 7 kbar (0.7 GPa) of helium gas, a truly hydrostatic medium. A gas compressor first
  brings the whole system to 1 kbar, then a piston-based booster reaches 7 kbar. The gas reaches the cell through a
  metallic capillary.
- **Pressure accuracy:** the pressure is measured directly, during the experiment, with an accuracy of ± 10 bar at
  7 kbar. This is a major advantage over diamond anvil cells, which rely on indirect calibration such as ruby
  fluorescence.
- **Slow, controlled ramps:** electro-valves allow the pressure to be ramped up or released as slowly as a few bar per
  minute. This matters for first-order transitions with large volume changes, where the sample must accommodate the strain.
- **Temperature:** the cell fits into a home-made cryostat, with a temperature stability of ± 1 K.
- **Large samples:** the sample volume of 0.4 cm³ accepts thin films up to 5 × 5 mm².
- **Optical access:** two sapphire windows transmit from 0.25 to 5 eV (250–5000 nm) and allow measurements in both
  reflection and transmission.
- **Ultrafast spectroscopy:** 800-nm pump pulses of 60–65 fs; supercontinuum probe detected from 475 to 725 nm
  (2.6–1.7 eV); time resolution of about 100 fs; sensitivity down to 2 × 10⁻⁵ when averaging 10 000 spectra.

## First tests

The first measurements, on V₂O₃ thin films up to 6 kbar, validated the setup. Even this moderate pressure changes the
photo-induced thermoelastic response: the strain waves travel faster, as the material stiffens
{% cite privault2022v2o3 %}.

## Example 1: coherent phonons across the Mott transition of V₂O₃

V₂O₃ is the textbook Mott material. Our ~200-nm thin film is a paramagnetic insulator at room temperature, and
hydrostatic pressure turns it into a paramagnetic correlated metal through an isostructural, first-order transition
with a large volume change. We followed its photoresponse along a single pressure ramp from 1 to 6200 bar
{% cite gauthier2024v2o3 %}.

After excitation at 800 nm, the transient reflectivity shows a strong signal around time zero, which comes from
nonlinear optical effects in the sapphire window. It is followed by a damped oscillation that lasts about one
picosecond (Figure 3). This oscillation is the coherent A₁g phonon of V₂O₃. Fitting it with a damped cosine gives its
frequency (7.14 ± 0.02 THz at 6200 bar) and its damping time (0.34 ps) at each pressure.

The frequency of this phonon is a sensitive marker of the phase (Figure 4). It decreases from about 7.5 THz at ambient
pressure to a minimum of about 7.0 THz around 3 kbar, a softening of about 7 %. Above 4.5 kbar it settles on a plateau
around 7.15 THz, which identifies the metallic phase. The dip around 3 kbar goes well below what a simple mixture of
the insulating and metallic phases would give (green area). It matches the anomaly predicted near first-order Mott
transitions, where the electrons soften the lattice. The coupling between electrons and lattice near the transition
line therefore shows up even far from equilibrium, in the coherent response. The damping time, by contrast, stays
between 0.3 and 0.5 ps at all pressures.

<div style="display: flex; flex-wrap: wrap; gap: 1.5rem; justify-content: center; align-items: center; margin-top: 1rem;">
  <div style="flex: 0 1 46%; min-width: 260px;">
    {% include figure.liquid path="assets/img/research/prr2024_fig4a.png" class="img-fluid rounded z-depth-1" zoomable=true alt="Transient reflectivity of V2O3 at 6200 bar around 675 nm, with a zoom on the coherent phonon oscillation" %}
  </div>
  <div style="flex: 0 1 48%; min-width: 260px;">
    {% include figure.liquid path="assets/img/research/prr2024_fig5.png" class="img-fluid rounded z-depth-1" zoomable=true alt="Coherent phonon frequency of V2O3 as a function of hydrostatic pressure" %}
  </div>
</div>
<div class="caption">
  <b>Figure 3</b> (left, Fig. 4a in ref. b). Transient reflectivity of the V₂O₃ film around 675 nm at 6200 bar. The inset
  zooms on the coherent phonon oscillation. <b>Figure 4</b> (right, Fig. 5 in ref. b). Frequency of the coherent A₁g
  phonon versus hydrostatic pressure. The dashed line is a linear fit above 4500 bar (metallic phase); the green area
  highlights the softening around the critical pressure.
</div>

## Example 2: a hidden phase in a molecular conductor, (EDO-TTF)₂SbF₆

Molecular conductors are soft, so a few kilobars are enough to move them across their phase diagram.
(EDO-TTF)₂SbF₆ is a quasi-one-dimensional conductor. At room temperature it is a metal with a uniform charge of
0.5 on each molecule. Below about 240 K, it becomes an insulator in which the charges order along the stacks (pattern
1-0-0-1). Earlier Raman studies suggested that pressure induces the same charge order at room temperature, and hinted
at another, unknown phase around 4 kbar (Figure 5). We followed the ultrafast response of single crystals under
pressure to identify these phases {% cite gauthier2025edotff %}.

<div style="display: flex; flex-wrap: wrap; gap: 1.5rem; justify-content: center; align-items: center; margin-top: 1rem;">
  <div style="flex: 0 1 50%; min-width: 280px;">
    {% include figure.liquid path="assets/img/research/prb2025_fig1.png" class="img-fluid rounded z-depth-1" zoomable=true alt="Schematic pressure–temperature phase diagram of (EDO-TTF)2SbF6 with charge patterns" %}
  </div>
</div>
<div class="caption">
  <b>Figure 5</b> (Fig. 1 in ref. c). Schematic phase diagram of (EDO-TTF)₂SbF₆. The metallic phase has a uniform charge
  distribution (0.5 per molecule), the charge-ordered insulating phase a 1-0-0-1 pattern. The purple area marks the
  unknown high-pressure phase.
</div>

At ambient pressure, in the metallic phase, the photoresponse is a simple relaxation, with time constants of 0.3 and
1.2 ps and no oscillation. The static reflectivity changes abruptly around 2.2 kbar, which marks the transition. At
3.1 kbar, the photoresponse becomes rich in coherent oscillations lasting several picoseconds (Figure 6), the hallmark
of the charge-ordered phase. Their Fourier transform reveals two modes at about 1 and 2.1 THz (Figure 7). These are the
frequencies of the Raman modes of the charge-ordered phase obtained by cooling, which confirms that pressure induces
the same charge order. The response is also anisotropic: depending on the light polarization and the probe
wavelength, only the 1-THz mode or both modes are seen.

<div style="display: flex; flex-wrap: wrap; gap: 1.5rem; justify-content: center; align-items: center; margin-top: 1rem;">
  <div style="flex: 0 1 46%; min-width: 260px;">
    {% include figure.liquid path="assets/img/research/prb2025_fig7.jpg" class="img-fluid rounded z-depth-1" zoomable=true alt="Transient reflectivity map and traces of (EDO-TTF)2SbF6 at 3100 bar with 45 degree polarization" %}
  </div>
  <div style="flex: 0 1 40%; min-width: 260px;">
    {% include figure.liquid path="assets/img/research/prb2025_fig11.png" class="img-fluid rounded z-depth-1" zoomable=true alt="Fourier transforms of the oscillating signal at 540 and 652 nm, at 3100 bar" %}
  </div>
</div>
<div class="caption">
  <b>Figure 6</b> (left, Fig. 7 in ref. c). Transient reflectivity at 3100 bar, with pump and probe polarized at 45° to
  the stacking axis: (a) map versus wavelength and delay, (b) traces at 540 and 575 nm. <b>Figure 7</b> (right, Fig. 11
  in ref. c). Fourier transforms of the oscillating part of the signal at 540 nm (a) and 652 nm (b), showing modes at
  about 1 and 2.1 THz.
</div>

At 5.5 kbar, the picture changes again (Figure 8). The oscillations are still there, so the material remains strongly
coupled and nonmetallic. But they now contain a single mode at about 1.7 THz, which exists neither in the metallic
phase nor in the charge-ordered phase. Together with a different spectral response, this points to a second
pressure-induced transition, above about 4 kbar, into a new charge-ordered state. This hidden phase cannot be reached
by cooling. It is not a return to the metallic state, as previously proposed.

<div style="display: flex; flex-wrap: wrap; gap: 1.5rem; justify-content: center; align-items: center; margin-top: 1rem;">
  <div style="flex: 0 1 60%; min-width: 280px;">
    {% include figure.liquid path="assets/img/research/prb2025_fig14.png" class="img-fluid rounded z-depth-1" zoomable=true alt="Fourier transforms of coherent oscillations at 1, 3100 and 5500 bar with the associated charge patterns" %}
  </div>
</div>
<div class="caption">
  <b>Figure 8</b> (Fig. 14 in ref. c). Fourier transforms of the oscillating signal at 1 bar (red), 3100 bar (blue) and
  5500 bar (green), and the charge patterns of the three phases (right): uniform metal, charge-ordered phase, and possible
  patterns for the new high-pressure phase.
</div>

<p class="text-muted" style="font-size: 0.85rem">
  <b>Figure credits.</b>
  (a) Figure 2: G. Privault, G. Huitric, M. Hervé, E. Trzop, J. Tranchant, B. Corraze, Z. Khaldi, L. Cario, E. Janod,
  J.-C. Ameline, N. Godin and R. Bertoni, <em>Eur. Phys. J. Spec. Top.</em> <b>232</b>, 2195–2203 (2023),
  <a href="https://doi.org/10.1140/epjs/s11734-022-00680-w">doi:10.1140/epjs/s11734-022-00680-w</a>, © The Author(s),
  under exclusive licence to EDP Sciences, Springer-Verlag GmbH Germany, part of Springer Nature 2022.
  (b) Figure 1: T. Gauthier, N. Godin, G. Privault, R. Bertoni, E. Janod, D. Babich, B. Corraze, J. Tranchant and
  L. Cario, <em>Phys. Rev. Research</em> <b>6</b>, 043037 (2024),
  <a href="https://doi.org/10.1103/PhysRevResearch.6.043037">doi:10.1103/PhysRevResearch.6.043037</a>, published under
  the <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a> licence. Figures 3 and 4 come from the same
  article.
  (c) Figures 5–8: T. Gauthier, N. Godin, E. Trzop, R. Bertoni, X. Shao, M. Maesato, Y. Nakano and H. Yamochi,
  <em>Phys. Rev. B</em> <b>112</b>, 104323 (2025), <a href="https://doi.org/10.1103/pwjb-87c2">doi:10.1103/pwjb-87c2</a>,
  © 2025 American Physical Society.
</p>
