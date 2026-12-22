---
layout: page
title: ultrafast X-ray science
permalink: /techniques/x-ray/
description: Time-resolved X-ray diffraction and spectroscopy at synchrotrons and X-ray free-electron lasers
nav: false
related_publications: true
---

X-ray pulses from synchrotrons (about 100 picoseconds long) and X-ray free-electron lasers (XFELs, femtoseconds) let us
follow the atoms themselves after a laser excitation. In a pump–probe experiment, a laser pulse excites the sample and an
X-ray pulse probes it at a chosen delay. We use two complementary probes.

## Time-resolved X-ray diffraction

Diffraction measures the positions of atoms in a crystal.

- **Bragg peak positions** give the unit-cell volume and strain, so they show the elastic expansion and the strain
  waves that travel through the sample.
- **Peak intensities** follow changes inside the unit cell, such as molecular distortions or symmetry changes.
- **Single-crystal, powder and thin-film** experiments each have advantages. Powder diffraction can capture the whole
  transformation with a single shot.

This technique shows that the lattice responds separately from the electronic switching, and that strain waves can
carry a phase transition through a material. We have used it on spin-crossover crystals and films, and on
charge-transfer and semiconductor-to-metal materials.
{% cite collet2012pccp bertoni2016cooperative azzolina2019single mariette2021strain azzolina2021mnfe volte2022dynamical ridier2024temporal %}

### Example: femtosecond powder diffraction at an X-ray free-electron laser

Figure 1 shows the geometry we used at the Bernina station of SwissFEL to study Ti₃O₅ nanocrystals
{% cite mariette2021strain %}. The 6.6 keV X-ray pulses hit a pressed pellet of nanocrystals at a grazing angle of 0.5°,
so that they probe only the top ≈ 400 nm, close to the depth reached by the 1.55 eV pump (about 65 nm). Each X-ray
pulse gives a full set of Debye–Scherrer rings on a two-dimensional Jungfrau detector, and the time resolution is about
600 fs.

Subtracting the pattern without laser from the pattern with laser shows changes of up to 30% within a few picoseconds
(Figure 1b). Shifts of the Bragg peaks to lower angles show that the unit cell expands, and broadened peaks show an
inhomogeneous strain. The data are good enough for a full Rietveld refinement at every delay (Figure 1c–d): for both
phases present in the sample we get the cell parameters, the atomic positions and the phase fractions as a function of
time. This is how we could see the strain wave carrying the phase transition, described on the
[charge-transfer and phase-transition page]({% link _projects/2_charge_transfer.md %}).

<div class="row justify-content-center mt-3">
  <div class="col-sm mt-3 mt-md-0" style="max-width: 75%; min-width: 300px; margin: 0 auto;">
    {% include figure.liquid path="assets/img/research/natcommun2021_fig2.png" class="img-fluid rounded z-depth-1" zoomable=true alt="Grazing-incidence time-resolved powder X-ray diffraction set-up at SwissFEL, difference patterns and Rietveld refinements" %}
  </div>
</div>
<div class="caption">
  Figure 1. (a) Time-resolved powder diffraction at grazing incidence on a Ti₃O₅ pellet at SwissFEL. (b) Difference
  patterns (laser on minus laser off) from −4.5 to +30.5 ps. (c, d) Rietveld refinement of the pattern without laser and
  7.5 ps after excitation, with the contributions of the β (blue) and λ (orange) phases. From ref. (a).
</div>

## Time-resolved X-ray absorption spectroscopy

X-ray absorption near-edge spectroscopy (XANES) tunes the X-ray energy around an absorption edge of one element, for
example the iron K-edge. The shape and position of the edge depend on that atom's oxidation state, spin state and
the arrangement of its neighbours. Because it looks at one element at a time, it can show which steps happen in which
order: a change of bond length (molecular breathing), a change of bond angles (bending), or an electron moving between
metal ions.

We used it to show the sequence of molecular breathing and bending during spin-crossover photoswitching, and to follow
transient photoinduced charge transfer in Prussian blue analogues.
{% cite cammarata2014sequential bertoni2015accounts zerdane2017prussian %}

### Example: watching an electron jump between two metals

In the Prussian blue analogue CsCoFe, light can move an electron from an iron ion to a cobalt ion:
Co<sup>III</sup>(low spin)–Fe<sup>II</sup> becomes Co<sup>II</sup>(high spin)–Fe<sup>III</sup>. Because XANES looks at one
element at a time, we could follow both ends of this charge transfer separately, by tuning the X-rays to the Co K-edge
and then to the Fe K-edge {% cite zerdane2017prussian %}. The experiment was done at the ESRF beamline ID09 on 15 nm
nanocrystals dispersed in water and flowing through a capillary. They were excited at room temperature by a 650 nm
laser pulse and probed by 70 ps X-ray pulses, measuring the X-ray fluorescence.

Only about one metal site in a hundred is excited, so the spectra with and without laser look almost the same
(Figure 2, left and centre, black and red curves). Their difference shows the signal clearly. At the Co edge, the absorption increases
just below the edge and decreases just above it: the edge moves to lower energy, as expected when Co is reduced from
Co<sup>III</sup> to Co<sup>II</sup>. At the Fe edge, the change has the opposite sign: the edge moves to higher energy, as
expected when Fe is oxidized from Fe<sup>II</sup> to Fe<sup>III</sup>. These two opposite shifts are the fingerprint of the
electron transfer. The weaker oscillations above the Co edge come from the longer Co–N bonds of high-spin Co<sup>II</sup>.

Setting the X-ray energy at the largest changes and scanning the pump–probe delay (Figure 2, right) shows that both edges
change together, within the 100 ps time resolution. The charge-transfer state then lives for more than a nanosecond;
complementary optical measurements in our laboratory show that it relaxes within a few microseconds.

<div class="row justify-content-center mt-3">
  <div class="col-sm mt-3 mt-md-0" style="max-width: 100%; min-width: 300px; margin: 0 auto;">
    {% include figure.liquid path="assets/img/research/ejic2018_fig3_fig4.png" class="img-fluid rounded z-depth-1" zoomable=true alt="Time-resolved XANES of CsCoFe nanocrystals at the Co and Fe K-edges, with difference spectra and time scans" %}
  </div>
</div>
<div class="caption">
  Figure 2. Time-resolved XANES on CsCoFe nanocrystals. Left and centre: spectra at the Co and Fe K-edges without laser
  (black) and 500 ps after excitation (red), with the difference spectra below. Right: time scans of the absorption
  change at energies just below and above each edge (7725 and 7730 eV for Co, 7126 and 7129 eV for Fe). From ref. (b).
</div>

<p class="text-muted" style="font-size: 0.85rem">
  Figure credits: (a) C. Mariette <em>et al.</em>, <em>Nat. Commun.</em> <strong>12</strong>, 1239 (2021), Figure 2,
  reproduced under a <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a> licence (margins trimmed).
  <a href="https://doi.org/10.1038/s41467-021-21316-y">doi:10.1038/s41467-021-21316-y</a><br>
  (b) S. Zerdane <em>et al.</em>, <em>Eur. J. Inorg. Chem.</em> <strong>2018</strong>, 272–277, Figures 3 and 4, shown
  side by side. © 2018 Wiley-VCH Verlag GmbH &amp; Co. KGaA, Weinheim.
  <a href="https://doi.org/10.1002/ejic.201700657">doi:10.1002/ejic.201700657</a>
</p>
