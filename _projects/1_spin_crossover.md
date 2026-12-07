---
layout: page
title: Photoswitching of spin-crossover materials
description: From the molecule to the material, femtosecond to microsecond
importance: 1
category: research
related_publications: true
---

Spin-crossover compounds can switch between a low-spin and a high-spin state when they absorb light. With femtosecond
optical and X-ray absorption spectroscopy we follow the first steps of this switching inside a single molecule
{% cite cammarata2014sequential bertoni2015accounts %}. We then follow how it spreads through the crystal. After the
light pulse, the lattice expands and a strain wave passes through the material. This elastic step can switch many more
molecules than the light did directly {% cite bertoni2016elastically bertoni2019temperature %}.

## Highlight: ultrafast photoswitching in the solid state

In the Fe(II) spin-crossover crystal [Fe(phen)₂(NCS)₂], light can switch each molecule from the diamagnetic low-spin
state (S = 0) to the paramagnetic high-spin state (S = 2). We followed this switching with femtosecond resolution,
combining X-ray absorption at an X-ray free-electron laser with optical pump–probe spectroscopy on single crystals.

The X-ray absorption signal at the Fe K-edge measures the length of the Fe–N bonds directly. These bonds lengthen in
only 170 ± 20 fs after light absorption (Figure 1). This is similar to the time scales reported for spin-crossover
molecules in solution: the crystal does not slow down the molecular switching.

<div class="row mt-3 justify-content-center">
  <div class="mt-3 mt-md-0" style="width: 57%; min-width: 300px; margin: 0 auto;">
    {% include figure.liquid loading="eager" path="assets/img/research/acr2015_fig5.png" class="img-fluid rounded z-depth-1" zoomable=true alt="Time-resolved X-ray absorption change at 7125 and 7148 eV after excitation" %}
  </div>
</div>
<div class="caption">
  <b>Figure 1</b> (Fig. 5 in the article). Change of X-ray absorption at two energies of the Fe K-edge after
  femtosecond excitation. The red lines are fits giving a time constant of 170 fs for the Fe–N bond elongation.
</div>

Optical spectroscopy gives a complementary, wavelength-selective view (Figure 2). At 760 nm, the absorption band of the
high-spin state appears in 140 ± 20 fs, matching the Fe–N elongation: this probe follows the expansion of the FeN₆
octahedron. The short-lived signal at 850 and 900 nm comes from the initially excited charge-transfer (¹MLCT) state,
which decays in less than 50 fs. The traces also oscillate: these are the vibrations of the molecules as they switch.

<div class="row mt-3 justify-content-center">
  <div class="mt-3 mt-md-0" style="width: 44%; min-width: 260px; margin: 0 auto;">
    {% include figure.liquid path="assets/img/research/acr2015_fig6.png" class="img-fluid rounded z-depth-1" zoomable=true alt="Time-resolved optical transmission and reflectivity traces at 760, 900, 550 and 850 nm" %}
  </div>
</div>
<div class="caption">
  <b>Figure 2</b> (Fig. 6 in the article). Time-resolved optical transmission (OT) and reflectivity (OR) at (a) 760 nm,
  (b) 900 and 550 nm and (c) 850 nm, with the probe polarised along the b axis. Red lines are fits.
</div>

The analysis of these oscillations gives the full sequence (Figure 3). The Fe–N elongation drives the molecule into the
high-spin potential and launches the molecular **breathing** mode (113 cm⁻¹), which is strongly damped within the first
picosecond. This damping traps the molecule in the high-spin state. The excess energy then flows into a **bending**
mode (85 cm⁻¹) that distorts the N–Fe–N angles. It appears only after about 500 fs and peaks around 1.2 ps. The
structure therefore settles in two steps, first breathing and then bending, through a coherent transfer of vibrational
energy {% cite cammarata2014sequential bertoni2015accounts %}.

<div class="row mt-3 justify-content-center">
  <div class="mt-3 mt-md-0" style="width: 67%; min-width: 300px; margin: 0 auto;">
    {% include figure.liquid path="assets/img/research/acr2015_fig9.png" class="img-fluid rounded z-depth-1" zoomable=true alt="Schematic of the photoswitching pathway along the breathing and bending coordinates" %}
  </div>
</div>
<div class="caption">
  <b>Figure 3</b> (Fig. 9 in the article). (a) Elongation and damping of the breathing mode along the Fe–N distance D.
  (b) Pathway in the (D, Σ) space: light excites the low-spin molecule (blue) to the MLCT state, the Fe–N bonds lengthen
  as it reaches the high-spin state (step 1), and the bending distortion Σ follows (step 2).
</div>

<p class="text-muted" style="font-size: 0.85rem">
  Figures 1–3 reproduced from R. Bertoni, M. Cammarata, M. Lorenc, S. F. Matar, J.-F. Létard, H. T. Lemke and E. Collet,
  <em>Accounts of Chemical Research</em> <b>48</b>, 774–781 (2015), <a href="https://doi.org/10.1021/ar500444d">doi:10.1021/ar500444d</a>,
  © 2015 American Chemical Society; data adapted from M. Cammarata <em>et al.</em>, <em>Physical Review Letters</em>
  <b>113</b>, 227402 (2014), <a href="https://doi.org/10.1103/PhysRevLett.113.227402">doi:10.1103/PhysRevLett.113.227402</a>,
  © 2014 American Physical Society.
</p>

## Highlight: light-triggered elastic amplification

A femtosecond laser pulse switches only a few percent of the molecules of the Fe(III) spin-crossover crystal
[Fe(3-MeO-SalEen)₂]PF₆ from the low-spin to the high-spin state, in less than a picosecond. The crystal cannot
expand that fast. Its volume grows later, on the acoustic time scale, as strain waves cross the sample: after about
300 ps in nanocrystals, 1 ns in microcrystals and 20 ns in a single crystal (Figure 4). The time scale shrinks with the
size of the crystal.

<div class="row mt-3 justify-content-center">
  <div class="mt-3 mt-md-0" style="width: 67%; min-width: 300px; margin: 0 auto;">
    {% include figure.liquid path="assets/img/research/nmat4606_fig1.png" class="img-fluid rounded z-depth-1" zoomable=true alt="High-spin fraction versus time after laser excitation for nanocrystals, microcrystals and a single crystal" %}
  </div>
</div>
<div class="caption">
  <b>Figure 4</b> (Fig. 1 in the article). Fraction of high-spin molecules after femtosecond excitation, from femtoseconds to milliseconds.
  hν: photoswitching step; El: elastic step; Th: thermal step. The green arrow shows the elastic step moving to shorter
  times as the crystals get smaller.
</div>

This expansion competes with the relaxation of the switched molecules (Figure 5). At low excitation, the rigid
low-spin lattice pushes the few swollen high-spin molecules back to the low-spin state. Above a threshold of about
3.5 % excited molecules, the expanding lattice instead pulls neighbouring low-spin molecules into the high-spin state.
The more the volume grows, the more molecules switch, and the more the volume grows. The high-spin fraction increases by
up to a factor of five during this elastic step, so more than five molecules switch for each absorbed photon. This
happens four orders of magnitude faster than thermal effects. The mechanism should apply to many materials whose volume
changes at a phase transition {% cite bertoni2016elastically %}.

<div class="row mt-3 justify-content-center">
  <div class="mt-3 mt-md-0" style="width: 67%; min-width: 300px; margin: 0 auto;">
    {% include figure.liquid path="assets/img/research/nmat4606_fig4.jpg" class="img-fluid rounded z-depth-1" zoomable=true alt="Schematic of the pushing and pulling lattice mechanism at low and high excitation" %}
  </div>
</div>
<div class="caption">
  <b>Figure 5</b> (Fig. 4 in the article). Mechanism. (a) At low excitation, the lattice pushes the few photoswitched high-spin molecules (red)
  back to the low-spin state (blue). (b) At high excitation, the lattice expands and pulls low-spin molecules into the
  high-spin state: the response is amplified.
</div>

<p class="text-muted" style="font-size: 0.85rem">
  Figures 4 and 5 reproduced from R. Bertoni, M. Lorenc, H. Cailleau, A. Tissot, J. Laisney, M.-L. Boillot, L. Stoleriu,
  A. Stancu, C. Enachescu and E. Collet, <em>Nature Materials</em> <b>15</b>, 606–610 (2016),
  <a href="https://doi.org/10.1038/nmat4606">doi:10.1038/nmat4606</a>. © 2016 Macmillan Publishers Limited.
</p>

## Crystals, nanocrystals and thin films

We study these processes in crystals, nanocrystals and thin films {% cite bertoni2012nanocrystals ridier2019finite ridier2024temporal %}.
We use time-resolved X-ray diffraction to separate how the lattice responds from how the electrons change state
{% cite volte2022dynamical %}. We compare the measurements with thermoelastic and mechanoelastic models
{% cite enachescu2017theoretical stoleriu2023multiscale %}.
