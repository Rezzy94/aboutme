<h1 align="center">Prof. Ir. Rezzy Eko Caraka, M.Sc.(RES), Ph.D.</h1>

<p align="center">
  <b>Statistical ML · GeoAI · SDGs · Multidisciplinary · Public Policy</b><br>
  Researcher, National Research and Innovation Agency (BRIN), Indonesia ·
  Research Professor, Chaoyang University of Technology, Taiwan
</p>

<p align="center">
  <a href="https://rezzy94.github.io/aboutme/"><img src="https://img.shields.io/badge/Website-rezzy94.github.io%2Faboutme-1F3864?style=flat-square"></a>
  <a href="https://scholar.google.co.id/citations?user=b7jqYhoAAAAJ"><img src="https://img.shields.io/badge/Google%20Scholar-h--index%2035-4285F4?style=flat-square&logo=googlescholar&logoColor=white"></a>
  <a href="https://www.scopus.com/authid/detail.uri?authorId=57190489490"><img src="https://img.shields.io/badge/Scopus-h--index%2026-E9711C?style=flat-square&logo=elsevier&logoColor=white"></a>
  <a href="https://orcid.org/0000-0002-1812-7478"><img src="https://img.shields.io/badge/ORCID-0000--0002--1812--7478-A6CE39?style=flat-square&logo=orcid&logoColor=white"></a>
  <a href="https://rezzy94.github.io/aboutme/cv.pdf"><img src="https://img.shields.io/badge/CV-PDF-B31B1B?style=flat-square"></a>
</p>

---

Most of the data I work with was never collected for the model I want to fit. Household surveys, satellite composites, hospital event logs and solar-wind measurements each come with their own grouping, gaps and noise. I build learning methods that respect that structure, say honestly what they don't know, and still run fast enough to sit inside a tool that a planner or a scientist will actually open.

<p align="center"><img src="research-map.png" width="88%" alt="Research map: four lines of work toward trustworthy learning from structured, messy data"></p>

## What I work on

| | Line of work | Where it shows up |
|---|---|---|
| 🧩 | **Hierarchical & latent learning**: h-likelihood for SVMs and structural equation models, fast GLLVMs, HGLM + neural networks | `hsem`, `hsemx`, *IEEE Access* 2020, *BMC Med. Res. Methodol.* 2022, *Geomatica* 2026 |
| 🛰️ | **GeoAI under uncertainty**: spatial clustering, small-area estimation, Earth-observation embeddings, decision-support apps | `naspaclust`, `kinryuka`, *Sci. Rep.* 2023, *JAG* 2024 & 2025 |
| 📈 | **Sequential data & space weather**: moving-holiday forecasting, PM2.5 nowcasting, storm-time geomagnetic response (2024 storms, OMNI2 + Dst) | `kinryuTS`, *IEEE Access* 2023 & 2024, ionopath (in development) |
| ⚖️ | **Responsible deployment**: governance of retrieval-augmented legal AI, AI agents with bank-account access | *Int. J. Law and Management* 2026 |

## Open-source software

| Package | What it does | CRAN |
|---|---|---|
| [**hsemx**](https://github.com/Rezzy94/hsemx) | Hierarchical likelihood SEM with random effects, neural-network components, simulation and path visualisation (extends `hsem`) | [![CRAN](https://www.r-pkg.org/badges/version/hsemx)](https://cran.r-project.org/package=hsemx) [![downloads](https://cranlogs.r-pkg.org/badges/grand-total/hsemx)](https://cran.r-project.org/package=hsemx) |
| **hsem** | Hierarchical likelihood structural equation models | [![CRAN](https://www.r-pkg.org/badges/version/hsem)](https://cran.r-project.org/package=hsem) [![downloads](https://cranlogs.r-pkg.org/badges/grand-total/hsem)](https://cran.r-project.org/package=hsem) |
| **kinryuka** | GeoAI decision support for food security and spatial policy (from a Bank Indonesia research grant) | [![CRAN](https://www.r-pkg.org/badges/version/kinryuka)](https://cran.r-project.org/package=kinryuka) [![downloads](https://cranlogs.r-pkg.org/badges/grand-total/kinryuka)](https://cran.r-project.org/package=kinryuka) |
| **kinryuTS** | Time-series forecasting with explicit moving-holiday (Eid al-Fitr) effects; ARIMA/ARIMAX and neural nets | [![CRAN](https://www.r-pkg.org/badges/version/kinryuTS)](https://cran.r-project.org/package=kinryuTS) [![downloads](https://cranlogs.r-pkg.org/badges/grand-total/kinryuTS)](https://cran.r-project.org/package=kinryuTS) |
| **naspaclust** | Nature-inspired spatial fuzzy clustering | [![CRAN](https://www.r-pkg.org/badges/version/naspaclust)](https://cran.r-project.org/package=naspaclust) [![downloads](https://cranlogs.r-pkg.org/badges/grand-total/naspaclust)](https://cran.r-project.org/package=naspaclust) |
| **geoaicaraka** | GeoAI decision-support system for Yogyakarta | in preparation |

## Selected publications

- **Caraka, R.E.**, Wijaya, D.P. (2026). From chain-of-thought to case law: governing AI-powered lawyering in Indonesia. *International Journal of Law and Management*. [doi](https://doi.org/10.1108/IJLMA-08-2026-0425)
- **Caraka, R.E.**, Isnaniawardhani, V., Anggoro, Y., Sukiyah, E., Gio, P.U., Chen, R.-C. (2026). Groundwater vulnerability assessment using a GeoAI-based hierarchical likelihood–neural network integration approach for archipelagic environments. *Geomatica*, 78. [doi](https://doi.org/10.1016/j.geomat.2026.100132)
- **Caraka, R.E.**, et al. (2025). Bayesian Network analysis of spatial disparities in child nutrition status and health determinants across Indonesia. *Int. J. Applied Earth Observation and Geoinformation*, 144. [doi](https://doi.org/10.1016/j.jag.2025.104936)
- **Caraka, R.E.**, et al. (2025). Using Kolmogorov–Arnold network and ResNet for marine protein mapping. *Discover Sustainability*, 6. [doi](https://doi.org/10.1007/s43621-025-01880-9)
- Toharudin, T., **Caraka, R.E.**, et al. (2023). Boosting algorithm to handle unbalanced classification of PM2.5 concentration levels in Jakarta. *IEEE Access*, 11. [doi](https://doi.org/10.1109/ACCESS.2023.3265019)
- Sakti, A.D., …, **Caraka, R.E.**, et al. (2023). Spatial integration framework of solar, wind, and hydropower energy potential in Southeast Asia. *Scientific Reports*, 13. [doi](https://doi.org/10.1038/s41598-022-25570-y)
- **Caraka, R.E.**, et al. (2022). Big data ordination towards intensive care event count cases using fast computing GLLVMs. *BMC Medical Research Methodology*, 22. [doi](https://doi.org/10.1186/s12874-022-01538-4)
- **Caraka, R.E.**, Lee, Y., Han, J., Lee, H., Noh, M., et al. (2022). Albatross Analytics: a hands-on into practice. *Journal of Big Data*, 9. [doi](https://doi.org/10.1186/s40537-022-00626-y)
- **Caraka, R.E.**, Lee, Y., Chen, R.-C., Toharudin, T. (2020). Using hierarchical likelihood towards support vector machine: theory and its application. *IEEE Access*, 8. [doi](https://doi.org/10.1109/ACCESS.2020.3033796)

Full list: [Google Scholar](https://scholar.google.co.id/citations?user=b7jqYhoAAAAJ) · [CV (PDF)](https://rezzy94.github.io/aboutme/cv.pdf)

## Recognition

Top 2% most influential scientists, Stanford University / Elsevier (2022–2025) · PPI Young Researcher Award, Best Researcher of Indonesia (2025) · Best Researcher, PRSDI BRIN (2026) · Lifetime Research Performance Award, Chaoyang University of Technology (2026) · Nominee, ASEAN–ROK Award for Excellence in Science and Technology (2024)

## Now

- 🌍 Building an R package for storm-time space-weather modelling and a paper on the 2024 geomagnetic storms
- 🧠 Extending `hsemx` with neural-network estimators for real space-weather data
- 🤝 Open to collaboration on scalable inference for latent variable models, GeoAI and space weather

📫 rezzyekocaraka@gmail.com
