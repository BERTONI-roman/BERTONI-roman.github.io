---
layout: page
title: ultrafast electron diffraction
permalink: /techniques/electron-diffraction/
description: Watching atoms move on the femtosecond time scale with a table-top electron source
nav: false
related_publications: true
---

## Principle

Femtosecond electron diffraction is a pump–probe technique. A laser pulse (the pump) excites a thin sample, and a
short bunch of electrons (the probe) diffracts through it at a controlled delay. Each diffraction pattern is a snapshot
of the atomic structure. Recording patterns at many delays gives a film of how the atoms respond to the excitation.

The positions of the Bragg peaks give the lattice spacing, so they show any strain or structural change. Their
intensities fall as the atoms vibrate more around their equilibrium positions (the Debye–Waller effect), so they
measure how fast the excited electrons heat the lattice. The diffuse signal between the peaks comes from electrons
scattered by phonons. It shows which phonons are excited, as a function of their wave vector.

## Why electrons?

**A very large scattering cross section.** Electrons interact through the Coulomb force with both the nuclei and the
electrons of the sample. They therefore scatter about four to five orders of magnitude more strongly than X-rays.
This has three advantages:

- A few thousand electrons per pulse are enough to record a usable diffraction pattern.
- Samples from a few atomic layers to about 100 nm thick give strong patterns, which suits thin films and
  two-dimensional materials.
- The whole experiment fits on a laboratory table, whereas femtosecond X-ray pulses need a free-electron laser.

There is a price: the samples must be thin and freestanding, because electrons only cross small thicknesses of matter.
At 100 keV, the electron wavelength is only 3.7 pm. The Ewald sphere is then almost flat, so many Bragg peaks are
recorded at once.

**Sub-picosecond time resolution.** The main difficulty is to keep the electron bunch short. Electrons repel each other
(space charge) and spread out in time as they travel. Our diffractometer solves this by making the path as short as
possible (Figure 1) {% cite waldecker2015diffractometer %}:

- **A 10-mm path.** Electrons are photoemitted from a thin gold film by a 30-fs pulse from a non-collinear optical
  parametric amplifier (NOPA). A static field of 12.5 MV/m accelerates them to 100 keV over only 8 mm. The sample sits
  2 mm behind the anode, so the electrons travel only about 10 mm from cathode to sample.
- **Focusing after the sample.** A magnetic lens placed behind the sample focuses the diffracted electrons on the
  camera. The bunch reaches the sample without passing through any focusing element that would stretch it.
- **No electronic synchronization.** Pump and probe come from the same laser pulse, so they are optically
  synchronized. The arrival-time jitter of the electrons is only about 1 fs, which removes the main limitation of setups
  that compress the bunch with radio-frequency cavities.

Particle-tracing simulations show that single-electron pulses last about 60 fs at the sample. A bunch of 1000 electrons
is broadened by only 10 %, and bunches of up to 5000 electrons stay shorter than 100 fs. This gives a time resolution
of about 100 fs with enough electrons per pulse to measure efficiently.

<div class="row mt-3 justify-content-center">
  <div class="mt-3 mt-md-0" style="width: 75%; min-width: 300px; margin: 0 auto;">
    {% include figure.liquid loading="eager" path="assets/img/research/jap2015_fig1.png" class="img-fluid rounded z-depth-1" zoomable=true alt="Schematic of the compact femtosecond electron diffractometer: laser, NOPA, delay stage, electron gun, sample, magnetic lens and electron camera" %}
  </div>
</div>
<div class="caption">
  <b>Figure 1</b> (Fig. 1 in the article). Layout of the compact femtosecond electron diffractometer. The Ti:sapphire
  laser output is split: one part pumps the sample after a delay stage, the other drives the NOPA that photoemits the
  electrons. The inset (*) shows the cathode–anode–sample assembly. A magnetic lens behind the sample focuses the
  diffracted electrons on the electron camera.
</div>

**A first test: the lattice heating of titanium.** To demonstrate the setup, we excited a 30-nm polycrystalline titanium
film and probed it with bunches of about 1000 electrons (Figure 2). Bragg peaks lose intensity with a time constant of
360 ± 31 fs, while the diffuse background rises in 315 ± 45 fs. The lattice reaches its new equilibrium within 1 ps.
The energy transfer from the excited electrons to the lattice is thus clearly resolved on the femtosecond time scale.

<div class="row mt-3 justify-content-center">
  <div class="mt-3 mt-md-0" style="width: 70%; min-width: 300px; margin: 0 auto;">
    {% include figure.liquid path="assets/img/research/jap2015_fig3.png" class="img-fluid rounded z-depth-1" zoomable=true alt="Diffraction pattern and radial average of titanium, and time evolution of Bragg peak and background intensities" %}
  </div>
</div>
<div class="caption">
  <b>Figure 2</b> (Fig. 3 in the article). (a) Diffraction image of a 30-nm titanium film (inset) and its radial average,
  after background subtraction. (b) Relative intensity of three Bragg peaks (squares, same colours as the markers in a)
  and of the diffuse background (circles) versus pump–probe delay. Lines are single-exponential fits.
</div>

## What we use it for

We used this diffractometer to measure electron–phonon coupling beyond the two-temperature model in aluminium,
coherent and incoherent motion in antimony, momentum-resolved coupling in WSe₂ through diffuse scattering, heat flow in
nanostructures, and the separation of optical and structural changes in phase-change materials. Large-area samples
also allow single-shot experiments on irreversible transformations. See the
[electron–phonon coupling]({% link _projects/4_electron_phonon.md %}) research page for details.
{% cite waldecker2015timedomain waldecker2016aluminium waldecker2017antimony waldecker2017wse2 vasileiadis2018heat %}

<p class="text-muted" style="font-size: 0.85rem">
  <b>Figure credits.</b> Figures 1 and 2 reproduced from L. Waldecker, R. Bertoni and R. Ernstorfer, <em>Journal of
  Applied Physics</em> <b>117</b>, 044903 (2015), <a href="https://doi.org/10.1063/1.4906786">doi:10.1063/1.4906786</a>,
  © 2015 AIP Publishing LLC.
</p>
