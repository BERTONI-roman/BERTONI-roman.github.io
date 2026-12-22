---
layout: page
title: femtosecond optical spectroscopy
permalink: /techniques/optical/
description: Following electronic and structural changes with femtosecond light pulses
nav: false
related_publications: true
---

## Principle

A first ultrashort laser pulse, the **pump**, excites the material. A second, weaker pulse, the **probe**, arrives a
controlled time later and measures how the material's reflectivity or transmission has changed. Scanning the delay
between the two pulses with a motorised delay line records a film of the material's response, with a time resolution
set by the pulse duration (tens of femtoseconds).

- **Transient absorption and reflectivity** track how electronic states and spin states change. A broadband
  white-light probe records the full spectrum at each delay.
- **Coherent phonons:** an ultrashort pump sets the atoms vibrating in phase, so the probe signal oscillates. These
  oscillations show which structural modes take part in a transformation.
- **Long time scales:** combining femtosecond and nanosecond measurements follows the material from the first
  electronic step up to the thermal and elastic (strain) steps that come microseconds later.

We use this technique to follow the photoswitching of spin-crossover molecules and nanocrystals, photoinduced charge
transfer in Prussian blue analogues, and carrier dynamics in low-dimensional materials.
{% cite tissot2011cooperative bertoni2012nanocrystals collet2012pccp marino2013polyhedron bertoni2015fe3 bertoni2015ccr bertoni2016elastically bertoni2019temperature privault2024polarons saida2024heterostructures noyama2025carbon %}

### Example: femtosecond spin-state switching in nanocrystals

Spin-crossover molecules switch between a low-spin (LS) and a high-spin (HS) state, and change colour when they do.
We studied nanocrystals of the Fe<sup>III</sup> complex [Fe(3-MeO-SalEen)₂]PF₆, about 34 × 330 × 920 nm in size and
embedded in a thin polymer film {% cite bertoni2012nanocrystals %}. The experiment has two steps, shown in Figure 1.

**First, measure the fingerprint of each state at equilibrium.** On heating, the film switches gradually from LS to HS
around 156 K. White-light spectra recorded as a function of temperature (Figure 1c) and the difference between the pure
HS and pure LS states (Figure 1d) give the spectral signature of the switch: the HS state absorbs more in the visible
and less in the near infrared.

**Then, pump and probe.** At 90 K, where all molecules are LS, a femtosecond pulse at 850 nm excites the film and a
probe pulse measures the change in optical density at each delay, with a time resolution of about 140 fs. The
time–wavelength map (Figure 1e) shows two steps:

- During the first ≈ 200 fs, a strong and broad absorption (yellow) appears across the whole visible range. Its
  spectrum (green curve in Figure 1f) matches neither the LS nor the HS state: it comes from short-lived intermediate
  states, starting with a ligand-to-metal charge-transfer (LMCT) state.
- In less than 1 ps, the signal settles on a plateau with the HS fingerprint, positive in the visible and negative in
  the near infrared (red curve in Figure 1f, at 15 ps). It has the same shape as the thermal difference in Figure 1d:
  the molecules have switched to the HS state.

The kinetic traces (right column) separate the two steps. At 625 nm the LS and HS contributions cancel on the plateau,
so this wavelength sees only the intermediate states: they decay in τ₁ = 200 ± 20 fs. At other wavelengths
(Figure 1a–b, right), the HS state appears with this same τ₁ and then cools down vibrationally within τ₂ ≈ 0.5–0.8 ps.
Comparing the size of the photoinduced change with the full thermal change gives the fraction of switched molecules:
about 10%, fifty times more than in large crystals, because light penetrates the small nanocrystals much better.

<div class="row justify-content-center mt-3">
  <div class="col-sm mt-3 mt-md-0" style="max-width: 85%; min-width: 300px; margin: 0 auto;">
    {% include figure.liquid path="assets/img/research/anie2012_fig2_fig3.jpg" class="img-fluid rounded z-depth-1" zoomable=true alt="Thermal and femtosecond transient absorption spectra and kinetic traces of spin-crossover nanocrystals" %}
  </div>
</div>
<div class="caption">
  Figure 1. Left, spectra: (c) change in optical density with temperature during the thermal LS→HS conversion;
  (d) difference between the HS (230 K) and LS (90 K) states; (e) time–wavelength map after femtosecond excitation at
  90 K; (f) transient spectra at time zero (green, intermediate LMCT states) and at 15 ps (red, photoinduced HS state).
  Right, kinetics: (a) time traces at 550, 625 and 700 nm with fits; (b) trace at 600 nm split into the decay of the
  intermediate states (dashed) and the rise of the HS state (solid), with a sketch of the switching pathway. From
  ref. (a).
</div>

## Under pressure and near critical points

Pressure changes the distance between atoms and molecules. This tunes electronic interactions continuously and can
move a material across a phase transition, for example from an insulator to a metal. We place the sample in a
hydrostatic pressure cell with optical windows and run pump–probe experiments through these windows, while scanning
both pressure and temperature.

Near a critical point the material reacts most strongly to small changes, so a light pulse can produce a large,
collective response. Following the transient optical response and the coherent phonons as a function of pressure shows
how the dynamics change as the material approaches its transition. We use this approach on the Mott
insulator-to-metal transition in V₂O₃ and on molecular conductors. It is the core of the ANR project
[CRITICLAS](/grants/).
{% cite privault2022v2o3 gauthier2024v2o3 gauthier2025edotff %}

<p class="text-muted" style="font-size: 0.85rem">
  Figure credits: (a) R. Bertoni <em>et al.</em>, <em>Angew. Chem. Int. Ed.</em> <strong>51</strong>, 7485–7489 (2012),
  Figure 2c–f and Figure 3, combined. © 2012 Wiley-VCH Verlag GmbH &amp; Co. KGaA, Weinheim.
  <a href="https://doi.org/10.1002/anie.201202215">doi:10.1002/anie.201202215</a>
</p>
