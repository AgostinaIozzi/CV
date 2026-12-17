# Agostina Iozzi Acosta – Reports and research projects

I am a physicist (BSc in Physics, Universitat de Barcelona, 2026) completing the MSc in Physics of Complex Systems and Biophysics at the Universitat de Barcelona. I am interested in disordered systems at the crossroads of experiments and statistical physics: intermittent, avalanche-like dynamics, fracture and flow in porous media, and the statistical analysis of noisy experimental signals.

This repository collects reports from my studies and research projects, most recent first.

## Contents

### Master's thesis (in progress)
**Listening to drying clay: acoustic emission for monitoring desiccation cracking** (provisional title)
Supervisor: Prof. Eduard Vives, Functional Materials and Phase Transitions Group, Universitat de Barcelona.
Acoustic emission and time-lapse photography of desiccation cracking in thin clay layers. The poster, the seminar slides, the analysis code (`dta_analysis.py` reads the raw acoustic-emission files and analyses the hits; `crack_deformation.py` registers the photographs and measures cracks, deformation and colour changes) and a sample of the experimental data are in a separate repository: [AgostinaIozzi/tfm](https://github.com/AgostinaIozzi/tfm), archived on Zenodo with DOI [10.5281/zenodo.25336282](https://doi.org/10.5281/zenodo.25336282).

### MSc course projects (2025)
Three course projects from the MSc in Physics of Complex Systems and Biophysics (Universitat de Barcelona).

**Complex Networks – Your Coauthors Have More Coauthors Than You — and So Do the Superspreaders: Correlations Dissolved by Reshuffling Links, and Epidemics Controlled by Hubs**
[Report and code](Report_ComplexNetworks_Iozzi_Acosta_Agostina.zip)
A from-scratch structural analysis of the arXiv High-Energy-Physics-Theory (CA-HepTh) co-authorship network, combined with exact Gillespie simulations of the SIS epidemic model on synthetic power-law networks of up to 10⁶ nodes. The giant component (N = 8638) is a small world with strong clustering, assortative mixing and a modular structure (Leiden, Q = 0.77). Comparison with 100 degree-preserving randomisations shows that these correlations are genuine. Finite-size scaling with the lifespan method gives a finite epidemic threshold for γ = 3.5 and a vanishing one for γ = 2.5. Python (core algorithms implemented from scratch).

**Analysis and Visualization of Big Data – A decade-long analysis of mental health drugs prescribed by Catalonia's public health system**
[Mini article](Article_BigData_Iozzi_Acosta_Agostina.pdf) · group project with G. Argany, I. Martínez, S. Gallego and V. Marković (I am the corresponding author)
An analysis of more than 7.5 million public prescription records (CatSalut open data, January 2016 – September 2025), focused on psycholeptics and psychoanaleptics (ATC N05 and N06): temporal trends, sex and age differences, and the split of costs between patients and the public health system. Visualised with concentric ring diagrams, heatmaps, a chord diagram, packed bubble charts and radar plots. Python (pandas, NumPy, Matplotlib, seaborn).

**Physics of Economic and Social Systems – Cooperation keeps time**
[Comment](Comment_Social_Iozzi_Acosta_Agostina.pdf)
A re-analysis of the decision times in the public dataset of a collective-risk dilemma played by 270 people from Catalonia's mental-health community (Cigarini et al., *Sci. Rep.* 8, 3794, 2018). The 2,625 decision times are log-normal rather than exponential (non-Poissonian); participants with a mental disorder deliberate about 40% longer than the rest; and mean contributions and deliberation times decline together over the rounds. Python (pandas, SciPy, Matplotlib).

### SURF@IFISC 2024 fellowship – proceedings paper
**Power grid stability in scenarios of large VRES penetration**
A. Iozzi Acosta, M. Martínez-Barbeito, P. Colet (2024), *Proceedings of the 2024 SURF@IFISC Fellowships*, IFISC (CSIC-UIB), pp. 44–57.
Network model of the Gran Canaria power grid with stochastic demand and battery-based frequency control. Summary, link to the PDF and citation: [SURF_Proceedings.md](SURF_Proceedings.md).

### Bachelor's thesis (2025)
**Visualizing chess: a multilayer network analysis**
[Thesis](TFG_Iozzi_Acosta_Agostina.pdf) · Supervisor: Prof. Marián Boguñá, Universitat de Barcelona.
I modelled chess as two six-layer multiplex networks (one layer per type of piece, one multiplex per colour) and related the network metrics of each layer to the movement rules of each piece. I then simulated 10⁶ games for each combination of strategies (moves biased towards a given type of piece), used survival analysis with Weibull fits to set the game-length cutoff, and visualised one of the simulated games as a dynamic multilayer network.

### High-school research project (2021)
[Report](TR_Iozzi_Acosta_Agostina.pdf)
SI/SIR epidemic models used to interpret COVID-19 data from seven territories.

## Licensing

Licensing is described in the LICENSE files:

* Reports and texts (`*.pdf`, `*.md` and the report inside `Report_ComplexNetworks_Iozzi_Acosta_Agostina.zip`): Creative Commons Attribution 4.0 International ([`LICENSE`](LICENSE))
* Python code inside `Report_ComplexNetworks_Iozzi_Acosta_Agostina.zip`: MIT License ([`CODE LICENSE`](CODE%20LICENSE))
* The SURF@IFISC proceedings paper is not hosted here; it is linked from its original source.

## Authorship and publication

* **Master's thesis:** A. Iozzi Acosta; supervisor E. Vives. In progress; code, example data and presentations in [AgostinaIozzi/tfm](https://github.com/AgostinaIozzi/tfm) (DOI [10.5281/zenodo.25336282](https://doi.org/10.5281/zenodo.25336282)).
* **Complex Networks report:** A. Iozzi Acosta. Unpublished course report (2025).
* **Big Data mini article:** A. Iozzi Acosta (corresponding author), G. Argany, I. Martínez, S. Gallego, V. Marković. Unpublished course project (2025).
* **Cooperation keeps time:** A. Iozzi Acosta. Unpublished course comment (2025).
* **SURF@IFISC proceedings paper:** A. Iozzi Acosta, M. Martínez-Barbeito, P. Colet. Published in *Proceedings of the 2024 SURF@IFISC Fellowships*, IFISC (CSIC-UIB), pp. 44–57 ([PDF](https://ifisc.uib-csic.es/documents/1580/SURF_Proceedings_2024.pdf)).
* **Bachelor's thesis:** A. Iozzi Acosta; supervisor M. Boguñá. Universitat de Barcelona (2025).
* **High-school research project:** A. Iozzi Acosta (2021).

If you use any of these works, please cite them with their authors.

## Contact

* Author: Agostina Iozzi Acosta
   * ORCID: [0009-0004-6370-8601](https://orcid.org/0009-0004-6370-8601)
   * GitHub: [@AgostinaIozzi](https://github.com/AgostinaIozzi)
