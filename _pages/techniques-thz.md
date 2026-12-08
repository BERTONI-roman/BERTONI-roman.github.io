---
layout: page
title: ultrafast THz science
permalink: /techniques/thz/
description: Probing and driving low-energy excitations with terahertz pulses
nav: false
related_publications: true
---

## Principle

Terahertz (THz) radiation lies between infrared light and microwaves. Its frequency, about 0.1 to 10 THz (photon
energies of a few meV), matches many low-energy excitations in solids: lattice vibrations (phonons), collective modes,
and the motion of free charge carriers.

- **THz time-domain spectroscopy:** a single-cycle THz pulse passes through the sample. Measuring its electric field
  directly in time gives both the amplitude and the phase of the response, and therefore the material's complex
  conductivity or dielectric function, without any modelling step.
- **Optical pump–THz probe:** a THz pulse probes the sample at a chosen delay after an optical excitation. This follows
  how carriers and low-frequency modes evolve on picosecond time scales.
- **Intense THz pump:** a strong THz field drives specific modes or carriers directly, without the heating that comes
  with excitation by visible light. This is a route towards selective control of phase transitions.

## Our intense THz source

Driving materials with THz light requires strong fields. Figure 1 shows the electric field of a THz pulse from our
setup, measured directly in the time domain. The pulse is nearly single-cycle, with its main lobe lasting less than
1 ps, and reaches a peak field of about 375 kV/cm. Fields of this size can drive lattice vibrations and charge carriers
directly, which is the starting point of our new THz research direction, supported by the IUF.

<div class="row mt-3 justify-content-center">
  <div class="mt-3 mt-md-0" style="width: 55%; min-width: 280px; margin: 0 auto;">
    {% include figure.liquid loading="eager" path="assets/img/research/thz_waveform.png" class="img-fluid rounded z-depth-1" zoomable=true alt="Measured electric field of an intense single-cycle THz pulse versus time, with a peak field of about 375 kV/cm" %}
  </div>
</div>
<div class="caption">
  <b>Figure 1.</b> Electric field E of an intense THz pulse versus time t, measured in the time domain. Peak field: about
  375 kV/cm.
</div>

## First results: THz-driven birefringence in SrTiO₃

We use these intense THz pulses to perturb materials and follow their response with time-resolved optical probes.
Figure 2 shows a first example in a SrTiO₃ thin film.

<div class="row mt-3 justify-content-center">
  <div class="mt-3 mt-md-0" style="width: 55%; min-width: 280px; margin: 0 auto;">
    {% include figure.liquid path="assets/img/research/thz_sto_birefringence.png" class="img-fluid rounded z-depth-1" zoomable=true alt="Time-resolved birefringence signal in a SrTiO3 thin film after intense THz excitation, for x and y components" %}
  </div>
</div>
<div class="caption">
  <b>Figure 2.</b> Time-resolved birefringence in a SrTiO₃ thin film photo-perturbed by an intense THz pump.
</div>

## What we use it for

We combine THz, infrared and Raman spectroscopies with calculations to identify the lattice phonon modes of
spin-crossover crystals. These are the modes that couple to the spin transition and take part in its ultrafast
dynamics.
{% cite collet2019phonons %}
