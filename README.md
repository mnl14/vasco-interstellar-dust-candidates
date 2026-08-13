# VASCO Vanishing Stars — Interstellar Dust Extinction Analysis

Multi-wavelength characterization of 218 VASCO "vanishing star" candidates to assess interstellar dust extinction as an explanatory mechanism, using 2MASS cross-matching, dust distance mapping, and ISM phase classification.

<div align="center">
<img src="figures/Vecinas_%20151-153-156-158-160-162-165-166-168-169-170-172-176-177-180-196.png" width="750">

<p><em>Overlay of IR emission (2MASS) with the last known positions of the vanished sources, coinciding with the densest regions of the dust clouds. The largest cluster of neighboring vanished sources identified in the analysis is shown.</em></p>
</div>

## Overview

The [VASCO project](https://vasconsite.wordpress.com/) (Vanishing and Appearing Sources during a Century of Observations) identified 5,399 point sources present in 1950s POSS I photographic plates but absent from modern surveys (Gaia EDR3, Pan-STARRS DR2). This work investigates whether a subset of these "vanishing" events can be explained by **interstellar dust extinction** rather than genuine astrophysical disappearance, by cross-matching against 2MASS infrared photometry and characterizing the local ISM environment. Where the results was 218 candidates that can be explained by interstellar dust (this represents ~4% of these 5399 vanishing events).

## Methodology

Six independent analyses were run on 218 candidates showing infrared excess consistent with dust obscuration:

1. **Bayestar19 dust distance mapping** — 3D dust distance along line of sight
2. **Planck HFI modified blackbody fitting** (β = 1.8) — dust temperature
3. **WISE W3/W4 dust composition** — infrared color diagnostics
4. **CO/HI gas kinematics** — molecular/atomic gas association
5. **PGCC / Dobashi / Lynds cross-matching** — known dust cloud catalogs
6. **Regional homogeneity analysis** — spatial consistency check

## Results

- Planck-derived dust temperatures range **~9.7–16.4 K**
- ISM phase classification: **175 candidates** consistent with molecular dense clouds, **43** with translucent clouds
- Results detailed in `data/resultados_218_candidatos.csv`

## Repository Structure

```
vasco-project/
├── README.md
├── data/
│ ├──resultados_218_candidatos.csv
├── notebooks/
│ ├── Mapeo polvo estelar.ipynb
│ ├── Estrellas Desaparecidas.ipynb
├── figures/
└── requirements.txt
```

## Data Sources

- **Original catalog** (5,399 unsolved vanishing star candidates): Solano, Villarroel & Rodrigo (2022), available via [VO-compliant archive](http://svocats.cab.inta-csic.es/vanish/)
- **Paper**: Solano E., Villarroel B., Rodrigo C., 2022, *"Discovering vanishing objects in POSS I red images using the Virtual Observatory"*, MNRAS, 515, 1380. [DOI: 10.1093/mnras/stac1552](https://doi.org/10.1093/mnras/stac1552)

## Author

Manuel — Physics student (UBA), independent contribution to the VASCO project.
