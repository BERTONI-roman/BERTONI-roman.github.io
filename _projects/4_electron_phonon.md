---
layout: page
title: Electron–phonon coupling
description: Femtosecond electron diffraction and photoemission
importance: 4
category: research
related_publications: true
---

When a femtosecond laser pulse hits a solid, it first excites the electrons. How, and how fast, do they then give their
energy to the crystal lattice? This question underlies heat and charge transport, laser processing and every
light-induced phase transition. Femtosecond electron diffraction answers it directly by watching the atoms. With our
compact 100-keV diffractometer {% cite waldecker2015diffractometer %}, we followed this energy flow in materials of
increasing complexity. We started with the average heating of a simple metal, then resolved it in momentum, and
finally followed it into a structural phase transformation.

## 1. A simple metal: how fast does the lattice heat up?

The usual description of this energy flow is the two-temperature model (TTM). Electrons and lattice each have one
temperature, and a single constant couples them. We tested it on aluminium, the textbook free-electron metal,
combining electron diffraction with ab initio (DFT) calculations {% cite waldecker2016aluminium %}.

After excitation of 30-nm freestanding films, the atoms vibrate more and the Bragg peaks lose intensity
(the Debye–Waller effect), while the diffuse background between them rises (Figure 1). The Bragg peaks give the
atomic mean-squared displacement, which rises in 350 ± 45 fs, faster than previously reported.

<div class="row mt-3 justify-content-center">
  <div class="mt-3 mt-md-0" style="width: 75%; min-width: 300px; margin: 0 auto;">
    {% include figure.liquid loading="eager" path="assets/img/research/prx2016_fig2.png" class="img-fluid rounded z-depth-1" zoomable=true alt="Electron diffraction pattern of polycrystalline aluminium and time evolution of Bragg peak intensities" %}
  </div>
</div>
<div class="caption">
  <b>Figure 1</b> (Fig. 2 in ref. a). (a) Diffraction image of a 30-nm polycrystalline aluminium film (inset) and its
  radial average. (b) Relative intensity of three Bragg peaks and of the diffuse background (BG) after excitation with an
  absorbed energy density of 440 J cm⁻³. Lines are a global fit.
</div>

The TTM reproduces these data, but only with a coupling constant about half of the DFT value. The electrons do not
heat all phonons equally: they couple most strongly to the high-frequency longitudinal acoustic (LA) phonons. For a
while, the lattice is in a nonthermal state that a single temperature cannot describe. We therefore introduced a
nonthermal lattice model, in which each of the three acoustic branches (LA, TA₁, TA₂) has its own temperature. With all
parameters from DFT except the phonon–phonon coupling, it reproduces every data set (Figure 2a). The LA branch heats
first and overshoots, and the branches only share a common temperature after about 2 ps (Figure 2b).

<div class="row mt-3 justify-content-center">
  <div class="mt-3 mt-md-0" style="width: 90%; min-width: 300px; margin: 0 auto;">
    {% include figure.liquid path="assets/img/research/prx2016_fig5.png" class="img-fluid rounded z-depth-1" zoomable=true alt="Measured mean-squared displacement compared with the nonthermal lattice model, and simulated temperatures of electrons and phonon branches" %}
  </div>
</div>
<div class="caption">
  <b>Figure 2</b> (Fig. 5 in ref. a, panels side by side). (a) Measured mean-squared displacement (circles) for three
  absorbed energy densities, and the prediction of the nonthermal lattice model (lines); residuals for the highest
  density below. (b) Temperatures of the three phonon branches and of the electrons (blue; full range in the inset) at
  680 J cm⁻³.
</div>

Even in the simplest metal, the TTM underestimates the rate of energy transfer by about a factor of two. The
experiment, however, only sees the average over all phonons, and the nonthermal state is inferred through a model.
To observe it directly, we need to know *which* phonons are excited.

## 2. Resolving the energy flow in momentum: diffuse scattering

The answer lies in the diffuse signal between the Bragg peaks, which we saw rising in aluminium. When a probe electron
scatters off a phonon of wave vector **q**, momentum conservation sends it to a reciprocal-lattice point plus **q**. The
diffuse intensity at a given point between the peaks therefore measures the population of phonons with that particular
wave vector. This requires single crystals, so we turned to the layered semiconductor WSe₂: 30-nm films exfoliated from
bulk crystals, probed with 95-keV electrons {% cite waldecker2017wse2 %}. We followed the diffuse intensity at points
along the high-symmetry lines of the Brillouin zone (Figure 3a).

<div class="row mt-3 justify-content-center">
  <div class="mt-3 mt-md-0" style="width: 85%; min-width: 300px; margin: 0 auto;">
    {% include figure.liquid path="assets/img/research/prl2017_fig3.png" class="img-fluid rounded z-depth-1" zoomable=true alt="Detail of the WSe2 diffraction pattern with Brillouin zones, and time evolution of diffuse intensity at several points of the Brillouin zone" %}
  </div>
</div>
<div class="caption">
  <b>Figure 3</b> (Fig. 3 in ref. b). (a) Detail of a WSe₂ diffraction pattern with the Brillouin zone boundaries.
  Coloured circles mark the analysed points between Γ, M and K. (b) Diffuse intensity at these points versus pump–probe
  delay (same colours). Lines are biexponential fits.
</div>

The nonthermal phonon population is now directly visible (Figure 3b). During the first 10 ps, the diffuse intensity
grows mostly near the edge of the Brillouin zone, as the electrons first emit zone-boundary phonons. Between 10 and
50 ps, the intensity moves away from the zone edge, until the lattice becomes thermal again after about 50 ps.

Fitting each curve gives the rate at which phonons of each wave vector are populated (Figure 4). Its momentum
dependence matches first-principles calculations of electron–phonon scattering: a plateau along Γ–K and a broad
maximum around M. The excited electrons relax at the bottom of the conduction band, in the Σ valleys, and hopping
between neighbouring Σ valleys requires exactly these zone-boundary phonons. The measured rates are 6 to 10 times slower
than the calculated single-scattering rates, as expected if each electron emits about ten phonons while it cools.
Time-resolved photoemission on the same material {% cite bertoni2016wse2 %} follows the electrons themselves. Diffuse
scattering shows where in momentum space their energy ends up.

<div class="row mt-3 justify-content-center">
  <div class="mt-3 mt-md-0" style="width: 50%; min-width: 280px; margin: 0 auto;">
    {% include figure.liquid path="assets/img/research/prl2017_fig4b.png" class="img-fluid rounded z-depth-1" zoomable=true alt="Measured momentum-dependent phonon population buildup rate compared with calculated phonon scattering rates" %}
  </div>
</div>
<div class="caption">
  <b>Figure 4</b> (Fig. 4b in ref. b). Measured rate of phonon population build-up along Γ–M–K–Γ (black circles, left
  axis) and calculated single-state phonon scattering rates for electronic temperatures from 400 to 3000 K (lines, right
  axis). Grey areas: q range not accessible in the experiment.
</div>

## 3. When the energy flow drives a phase transition: reversible versus irreversible

In aluminium and WSe₂, the lattice simply heats up and returns to its initial state. In a phase-change material, the
same energy flow can transform the structure permanently. Ge₂Sb₂Te₅ (GST) switches between an opaque, conducting
crystalline phase and an amorphous phase that absorbs much less light. This optical contrast, used for data storage, is
usually attributed to the change of structure. By measuring electron diffraction and the optical dielectric function on
the same films, we showed that the two can be separated in time {% cite waldecker2015timedomain %}. A single pulse
leaves the film unchanged below about 14 mJ cm⁻² and turns it amorphous above.

**Below threshold, the switching is reversible.** As in aluminium, the diffraction peaks give the lattice temperature,
which rises with a single 2.2-ps time constant at all fluences (Figure 5). The dielectric function, by contrast, drops
abruptly and recovers more slowly as the fluence increases. The optical change is therefore not simply set by the
lattice temperature. It comes from electrons removed from the resonant bonds, which are harder to re-form once the
lattice is hot. The optical properties can be modulated reversibly by up to 13 %.

<div class="row mt-3 justify-content-center">
  <div class="mt-3 mt-md-0" style="width: 85%; min-width: 300px; margin: 0 auto;">
    {% include figure.liquid path="assets/img/research/nmat4359_fig1def.png" class="img-fluid rounded z-depth-1" zoomable=true alt="Electron diffraction patterns of crystalline and amorphous GST, diffraction peak dynamics and fluence dependence of time constants" %}
  </div>
</div>
<div class="caption">
  <b>Figure 5</b> (Fig. 1d–f in ref. c). (d) Electron diffraction patterns of crystalline and amorphous GST. (e) Decrease
  of several diffraction peaks after excitation at 5.8 mJ cm⁻², and the lattice temperature extracted from them (black),
  rising with a 2.2-ps time constant. (f) Time constants versus fluence: the recovery of the dielectric function ε (blue)
  slows down with fluence, whereas the lattice heating (circles) does not.
</div>

**Above threshold, the switching is irreversible.** Each pulse now changes the sample for good, so every time delay was
measured on a fresh spot with a single electron bunch. Within 100 fs, the dielectric function falls by 30 % and reaches
the value of the amorphous phase. Yet the crystal structure survives for several picoseconds and only loses its
long-range order after 5–10 ps (Figure 6a). The decay of the (220) peak follows the same 2.2-ps heating profile as below
threshold, only larger (Figure 6b). The lattice temperature extrapolated to the threshold fluence matches the melting
point (Figure 6c). The permanent transformation is thermal melting, driven by the same electron–lattice energy flow,
and it comes long after the optical switching.

<div class="row mt-3 justify-content-center">
  <div class="mt-3 mt-md-0" style="width: 50%; min-width: 280px; margin: 0 auto;">
    {% include figure.liquid path="assets/img/research/nmat4359_fig3.png" class="img-fluid rounded z-depth-1" zoomable=true alt="Single-shot diffraction patterns during amorphization, (220) peak dynamics and lattice temperature versus fluence" %}
  </div>
</div>
<div class="caption">
  <b>Figure 6</b> (Fig. 3 in ref. c). (a) Single-shot diffraction patterns at 22 mJ cm⁻² for several delays, between the
  equilibrium crystalline (blue) and amorphous (black) patterns. (b) Intensity of the (220) peak for three fluences.
  (c) Lattice temperature versus fluence below threshold: its extrapolation reaches the melting temperature at the
  amorphization threshold F<sub>TH</sub>.
</div>

The rate at which electrons heat the lattice thus decides whether a material switches back or transforms for good.
Removing the energy before the lattice melts could make GST an ultrafast optical switch that avoids the structural
change, which limits device lifetime. The same approach has also been used to study structural dynamics in antimony
{% cite waldecker2017antimony %} and heat flow in nanostructures {% cite vasileiadis2018heat %}.

<p class="text-muted" style="font-size: 0.85rem">
  <b>Figure credits.</b>
  (a) Figures 1–2: L. Waldecker, R. Bertoni, R. Ernstorfer and J. Vorberger, <em>Phys. Rev. X</em> <b>6</b>, 021003
  (2016), <a href="https://doi.org/10.1103/PhysRevX.6.021003">doi:10.1103/PhysRevX.6.021003</a>, published under the
  <a href="https://creativecommons.org/licenses/by/3.0/">CC BY 3.0</a> licence; in Figure 2, panels (a) and (b) have been
  placed side by side.
  (b) Figures 3–4: L. Waldecker, R. Bertoni, H. Hübener, T. Brumme, T. Vasileiadis, D. Zahn, A. Rubio and R. Ernstorfer,
  <em>Phys. Rev. Lett.</em> <b>119</b>, 036803 (2017),
  <a href="https://doi.org/10.1103/PhysRevLett.119.036803">doi:10.1103/PhysRevLett.119.036803</a>, © 2017 American
  Physical Society.
  (c) Figures 5–6: L. Waldecker, T. A. Miller, M. Rudé, R. Bertoni, J. Osmond, V. Pruneri, R. E. Simpson, R. Ernstorfer
  and S. Wall, <em>Nature Materials</em> <b>14</b>, 991–995 (2015),
  <a href="https://doi.org/10.1038/nmat4359">doi:10.1038/nmat4359</a>, © 2015 Macmillan Publishers Limited.
</p>
