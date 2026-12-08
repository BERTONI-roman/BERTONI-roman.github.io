---
layout: page
title: ultrafast ARPES
permalink: /techniques/arpes/
description: Mapping excited electrons in energy and momentum with time- and angle-resolved photoemission
nav: false
related_publications: true
---

## Principle

Angle-resolved photoemission spectroscopy (ARPES) uses a photon to eject electrons from the surface of a material. It
then measures their kinetic energy and emission angle. Energy and momentum are conserved in this process, so ARPES
gives a direct picture of the electronic band structure: which states are occupied, at which energy and at which
momentum.

In time- and angle-resolved photoemission (tr-ARPES), a femtosecond pump pulse first excites the material. A short
extreme-ultraviolet (EUV) probe pulse, produced by high-harmonic generation in a gas, then photoemits electrons at a
chosen delay (Figure 1a). Because the EUV photon energy is high enough to reach the edge of the Brillouin zone, we can
watch electrons appear in normally empty bands, and follow where they go in energy and momentum, with femtosecond
resolution.

Photoemitted electrons of a few tens of eV escape only from the top few ångströms of the sample. The technique is
therefore extremely surface-sensitive. In a layered material, it probes essentially the topmost layer.

## Example: spin-, valley- and layer-polarized electrons in WSe₂

We used tr-ARPES at the ARTEMIS facility of the Central Laser Facility (Rutherford Appleton Laboratory, UK), with
23-eV EUV probe pulses, on bulk crystals of the semiconductor WSe₂ {% cite bertoni2016wse2 %}. A single WSe₂ layer
lacks inversion symmetry, so at the corners of its Brillouin zone (the K and K′ valleys) the bands are spin-polarized,
with opposite spins in K and K′. In the bulk, two neighbouring layers are mirror images of each other (Figure 1a): the
crystal as a whole is inversion-symmetric and the spin polarization cancels out.

We tuned the pump to the A exciton at 1.63 eV, which excites electrons from the upper valence band into the conduction
band at K (red arrow in Figure 1b). The photoemission maps show these electrons first appearing at K, and then
moving to the conduction-band minimum at Σ, about halfway between Γ and K (Figure 1c).

<div class="row mt-3 justify-content-center">
  <div class="mt-3 mt-md-0" style="width: 95%; min-width: 300px; margin: 0 auto;">
    {% include figure.liquid loading="eager" path="assets/img/research/prl2016_fig1.jpg" class="img-fluid rounded z-depth-1" zoomable=true alt="Sketch of the pump-probe photoemission experiment and band structure of WSe2, and photoemission maps at -400, 20 and 120 fs" %}
  </div>
</div>
<div class="caption">
  <b>Figure 1</b> (Fig. 1 in the article). (a) Pump–probe scheme and sketch of the spin-polarized K and K′ valleys of two
  neighbouring layers, which have opposite spin textures. (b) Calculated band structure of bilayer WSe₂: the red arrow
  shows the optical excitation at K, the grey area the region probed in the experiment. (c) Photoemission maps before
  (−400 fs) and after (20 fs, 120 fs) excitation, with the calculated bands overlaid. Electrons first appear in the
  conduction band at K, then at Σ.
</div>

**Choosing the valley, the spin and the layer with light.** With circularly polarized pump pulses, the number of
electrons excited at K strongly depends on the helicity of the light (Figure 2). σ⁻ light excites many more electrons
than σ⁺ light at K, and the opposite happens at K′. Because the photoemission only sees the top layer, this proves
that circularly polarized light creates electrons that are polarized in spin, valley *and* layer, even in a crystal
that is inversion-symmetric as a whole. This comes from the hidden, layer-by-layer spin texture of the material, as
confirmed by time-dependent density functional theory (TDDFT).

<div class="row mt-3 justify-content-center">
  <div class="mt-3 mt-md-0" style="width: 55%; min-width: 280px; margin: 0 auto;">
    {% include figure.liquid path="assets/img/research/prl2016_fig2a.png" class="img-fluid rounded z-depth-1" zoomable=true alt="Energy distribution curves of excited electrons at K and K' for circular and linear pump polarizations" %}
  </div>
</div>
<div class="caption">
  <b>Figure 2</b> (Fig. 2a in the article). Photoemission signal of the excited electrons at K (left) and K′ (right),
  15 fs after excitation with σ⁺ (red), linearly polarized (grey) and σ⁻ (blue) light. The opposite dichroism at K and K′
  shows valley-selective excitation.
</div>

**Following the electrons in time.** Following the signal at K and Σ with delay shows how fast this polarization is
lost (Figure 3). The population at K builds up during the pump pulse and decays within about 100 fs, while the
population at Σ rises and then lives for tens of picoseconds. A rate model gives scattering times of 70 ± 15 fs from K
to Σ and 60 ± 30 fs between K and K′. The population at Σ does not depend on the helicity of the pump: there, the
electronic states extend over neighbouring layers, so the layer polarization is lost (Figure 4). This fast scattering
between valleys explains the weak luminescence of multilayer WSe₂. It also suggests a route to extract spin-polarized
carriers through these interlayer states in heterostructures.

<div style="display: flex; flex-wrap: wrap; gap: 1.5rem; justify-content: center; align-items: center; margin-top: 1rem;">
  <div style="flex: 0 1 52%; min-width: 280px;">
    {% include figure.liquid path="assets/img/research/prl2016_fig3a.png" class="img-fluid rounded z-depth-1" zoomable=true alt="Time evolution of excited electron populations at K and Sigma for three pump polarizations" %}
  </div>
  <div style="flex: 0 1 38%; min-width: 240px;">
    {% include figure.liquid path="assets/img/research/prl2016_fig4.jpg" class="img-fluid rounded z-depth-1" zoomable=true alt="Sketch of valley- and layer-selective excitation and scattering to Sigma valleys, in reciprocal and real space" %}
  </div>
</div>
<div class="caption">
  <b>Figure 3</b> (left, Fig. 3a in the article). Excited-state signal at K (squares) and Σ (circles) versus delay, for σ⁺,
  linear and σ⁻ pump polarizations. Lines come from the scattering model. <b>Figure 4</b> (right, Fig. 4 in the article).
  Summary: σ⁻ light excites spin-polarized electrons at K in one layer (red arrows, top), which then scatter (dashed blue
  arrows) to Σ. Bottom: the calculated electron densities show states localized in one layer at K, but spread over both
  layers at Σ.
</div>

<p class="text-muted" style="font-size: 0.85rem">
  <b>Figure credits.</b> Figures 1–4 reproduced from R. Bertoni, C. W. Nicholson, L. Waldecker, H. Hübener, C. Monney,
  U. De Giovannini, M. Puppin, M. Hoesch, E. Springate, R. T. Chapman, C. Cacho, M. Wolf, A. Rubio and R. Ernstorfer,
  <em>Physical Review Letters</em> <b>117</b>, 277201 (2016),
  <a href="https://doi.org/10.1103/PhysRevLett.117.277201">doi:10.1103/PhysRevLett.117.277201</a>.
  © 2016 American Physical Society.
</p>
