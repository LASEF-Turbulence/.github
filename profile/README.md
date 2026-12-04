<p align="center">
  <img src="assets/banner.jpg" alt="LASEF – Turbulence research at Instituto Superior Técnico" width="100%">
</p>

<p align="center">
  <a href="https://fenix.tecnico.ulisboa.pt/homepage/ist30274"><img alt="Scientific lead" src="https://img.shields.io/badge/Lead-Prof.%20Carlos%20B.%20da%20Silva-0b3d91?style=flat-square"></a>
  <a href="https://tecnico.ulisboa.pt"><img alt="Instituto Superior Técnico" src="https://img.shields.io/badge/Instituto%20Superior%20T%C3%A9cnico-Lisbon-009de0?style=flat-square"></a>
  <a href="https://www.idmec.tecnico.ulisboa.pt"><img alt="IDMEC" src="https://img.shields.io/badge/IDMEC-LAETA-555?style=flat-square"></a>
  <img alt="Fortran · MPI" src="https://img.shields.io/badge/Fortran%20%C2%B7%20MPI-HPC-734f96?style=flat-square">
</p>

## 👋 About us

**LASEF** is the turbulence research group led by
[**Prof. Carlos B. da Silva**](https://fenix.tecnico.ulisboa.pt/homepage/ist30274)
at the Department of Mechanical Engineering of **Instituto Superior Técnico (University of Lisbon)**, within **IDMEC / LAETA**.

We study the physics of turbulence with **Direct Numerical Simulations (DNS)**, resolving every scale of motion with no
turbulence model, on European supercomputers. Our simulations use billions of grid points and produce large
databases that we analyse with in-house post-processing tools.

## 🎬 In motion

<p align="center">
  <img src="assets/jet-loop.gif" alt="DNS of a turbulent jet: passive scalar field" width="100%"><br>
  <sub><b>Turbulent jet</b>: passive scalar field from a direct numerical simulation</sub>
</p>

<table>
  <tr>
    <td width="50%"><img src="assets/tnti-story.gif" alt="From the turbulent jet to the turbulent/non-turbulent interface and entrainment"><br><sub><b>From jet to interface</b>: zooming into the turbulent/non-turbulent interface where entrainment happens</sub></td>
    <td width="50%"><img src="assets/spatial-vs-temporal.gif" alt="Spatially and temporally developing simulations"><br><sub><b>Spatial vs temporal</b>: spatially developing and temporally evolving simulations</sub></td>
  </tr>
</table>

## 🔬 Research topics

- **Turbulent/non-turbulent interfaces and entrainment**: the thin layer at the edge of turbulent flows, its viscous
  super-layer and turbulent sub-layer, how its thickness scales with Reynolds number, and how surrounding fluid is
  drawn into the turbulence. This also covers turbulent/turbulent interfaces and shearless turbulent merging.
- **Free shear flows**: planar and round jets, coaxial jets, wakes and mixing layers, including transition and
  vortex control of jets
- **Small-scale turbulence**: velocity-gradient invariants, intense vorticity structures, enstrophy and
  energy-dissipation dynamics in isotropic turbulence, and how universal they are
- **Viscoelastic (polymer) turbulence**: DNS of FENE-P fluids, the polymer-modified energy cascade,
  elasto-inertial turbulence, and viscoelastic jets and wakes
- **Large-eddy simulation**: subgrid-scale models, tested against DNS
- **Scalar mixing and turbulence–radiation interaction**: transport of passive scalars and the coupling between turbulent
  fluctuations and radiative heat transfer
- **Numerical methods**: pseudo-spectral solvers, including their combination with immersed-boundary methods

<table>
  <tr>
    <td width="50%"><img src="assets/wake-irrotational-boundary.jpg" alt="Irrotational boundary of a planar wake"><br><sub><b>Planar wake</b>: iso-surface of vorticity magnitude marking the irrotational boundary</sub></td>
    <td width="50%"><img src="assets/interface-envelope.jpg" alt="Irrotational boundary and interface envelope"><br><sub><b>Irrotational boundary</b> and its envelope at the edge of a turbulent region</sub></td>
  </tr>
  <tr>
    <td><img src="assets/vortex-structures.jpg" alt="Intense vorticity structures in a DNS"><br><sub><b>Intense vorticity structures</b> and low-pressure regions in a large DNS</sub></td>
    <td><img src="assets/planar-jet-vorticity.jpg" alt="Vorticity magnitude in a planar jet DNS"><br><sub><b>Planar jet</b>: vorticity magnitude, the field used to locate the interface</sub></td>
  </tr>
</table>

## 🖥️ Computational tools

Our simulations run on an in-house **pseudo-spectral DNS code in Fortran with MPI parallelisation**, built on the
[2DECOMP&FFT](https://github.com/2decomp-fft/2decomp-fft) library.

## 📚 Publications

**Most cited**

1. C. B. da Silva, J. C. R. Hunt, I. Eames & J. Westerweel (2014). [Interfacial layers between regions of different turbulence intensity](https://scholar.google.com/citations?view_op=view_citation&hl=en&user=IVkd2-EAAAAJ&citation_for_view=IVkd2-EAAAAJ:hFOr9nPyWt4C). *Annual Review of Fluid Mechanics* 46, 567–590.
2. C. B. da Silva & J. C. F. Pereira (2008). [Invariants of the velocity-gradient, rate-of-strain, and rate-of-rotation tensors across the turbulent/nonturbulent interface in jets](https://scholar.google.com/citations?view_op=view_citation&hl=en&user=IVkd2-EAAAAJ&citation_for_view=IVkd2-EAAAAJ:d1gkVwhDpl0C). *Physics of Fluids* 20 (5).
3. C. B. da Silva & O. Métais (2002). [Vortex control of bifurcating jets: a numerical study](https://scholar.google.com/citations?view_op=view_citation&hl=en&user=IVkd2-EAAAAJ&citation_for_view=IVkd2-EAAAAJ:u5HHmVD_uO8C). *Physics of Fluids* 14 (11), 3798–3819.
4. C. B. da Silva & R. R. Taveira (2010). [The thickness of the turbulent/nonturbulent interface is equal to the radius of the large vorticity structures near the edge of the shear layer](https://scholar.google.com/citations?view_op=view_citation&hl=en&user=IVkd2-EAAAAJ&citation_for_view=IVkd2-EAAAAJ:IjCSPb-OGe4C). *Physics of Fluids* 22 (12).
5. C. B. da Silva, R. J. N. dos Reis & J. C. F. Pereira (2011). [The intense vorticity structures near the turbulent/non-turbulent interface in a jet](https://scholar.google.com/citations?view_op=view_citation&hl=en&user=IVkd2-EAAAAJ&citation_for_view=IVkd2-EAAAAJ:ufrVoPGSRksC). *Journal of Fluid Mechanics* 685, 165–190.

**Latest**

1. G. Boga, C. B. da Silva, S. Chibbaro & A. Cimarelli (2026). [Two-point enstrophy dynamics in homogeneous isotropic turbulence](https://scholar.google.com/citations?view_op=view_citation&hl=en&user=IVkd2-EAAAAJ&citation_for_view=IVkd2-EAAAAJ:anf4URPfarAC). *Physical Review Fluids* 11 (11), 114601.
2. P. Alves, O. Buxton & C. B. da Silva. [Inhomogeneity and anisotropy of the straining motions near turbulent interfaces](https://scholar.google.com/citations?view_op=view_citation&hl=en&user=IVkd2-EAAAAJ&citation_for_view=IVkd2-EAAAAJ:LhH-TYMQEocC). Cambridge University Press.
3. A. A. Ghira, G. E. Elsinga & C. B. da Silva (2026). [Non-dimensional dissipation at strong unsteady transitions in isotropic turbulence](https://scholar.google.com/citations?view_op=view_citation&hl=en&user=IVkd2-EAAAAJ&citation_for_view=IVkd2-EAAAAJ:SpbeaW3--B0C). *Journal of Fluid Mechanics* 1028, A46.
4. F. A. Branco, A. Cimarelli & C. B. da Silva (2025). [Structure of shearless turbulent merging](https://scholar.google.com/citations?view_op=view_citation&hl=en&user=IVkd2-EAAAAJ&citation_for_view=IVkd2-EAAAAJ:lmc2jWPfTJgC). *Journal of Fluid Mechanics* 1024, A61.
5. P. D. Alves, M. Zecchetto, O. Buxton & C. B. da Silva (2025). [Dynamics of spatially developing turbulent/turbulent interfaces in the absence of mean shear](https://scholar.google.com/citations?view_op=view_citation&hl=en&user=IVkd2-EAAAAJ&citation_for_view=IVkd2-EAAAAJ:4MWp96NkSFoC). *Journal of Fluid Mechanics* 1022, A9.

➡️ Full list on [Google Scholar](https://scholar.google.com/citations?user=IVkd2-EAAAAJ&hl=en)

## 📊 Open data

- [Velocity time series of grid turbulence (wind-tunnel data)](https://fenix.tecnico.ulisboa.pt/homepage/ist30274/velocity-signal)

## 🤝 Join us

We welcome MSc and PhD students and postdocs interested in turbulence, numerical methods and high-performance computing.
Contact **Prof. Carlos B. da Silva**: [carlos.silva@tecnico.ulisboa.pt](mailto:carlos.silva@tecnico.ulisboa.pt)

---

<p align="center">
  <sub>Instituto Superior Técnico · IDMEC · LAETA · Funded by Fundação para a Ciência e a Tecnologia (FCT)</sub>
</p>
