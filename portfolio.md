# Prateek Budhwar

Earth-observation software engineer and co-founder, with Himanshu Bhatia, of the now launched EO Agent JonaAI. I build open systems that turn plain-English questions into checkable satellite-data analysis.

CV (PDF): https://budprat.github.io/prateek-portfolio/Prateek_Budhwar_CV.pdf

## 1. Now launched EO Agent JonaAI (2025 – present)

JonaAI turns a plain-English question into a visible openEO process graph over public satellite data, such as Sentinel-2, and returns maps, charts and statistics. A language model reads the question into a typed specification, and code checks that specification before anything runs. On the analysis path, agents built with the Claude Agent SDK call domain tools through the Model Context Protocol (MCP) to build validated openEO process graphs, with no shell or free-form code. Code computes every reported number, and a grounding check flags any figure that no tool produced.

- **Demo video:** https://lnkd.in/p/gntHY9PG
- **Open-source framework (Apache-2.0):** https://github.com/budprat/JonaAI-OS
- **Hosted product:** https://jonaai.nu-ai.org/ (sign-in required)
- **Credits:** Prateek Budhwar and Himanshu Bhatia, co-founders.

## 2. openEO-RuSTAC: JonaAI's back end (2025 – present)

A Rust implementation of the openEO 1.3.0 API with 68 openEO processes, STAC-based Sentinel-2 discovery, Cloud-Optimized GeoTIFF streaming and block-parallel raster processing.

- **Code (MIT licence):** https://github.com/budprat/openEO-RuSTAC
- **Credits:** written by Prateek Budhwar.

## 3. Agent research in code (2025)

- **ReasoningBank:** a Python implementation of Google Cloud AI Research and UIUC's ReasoningBank agent-memory paper (arXiv 2509.25140). The agent retrieves past reasoning, acts, judges its own result, and stores strategies from successes and lessons from failures. MIT licence. https://github.com/budprat/ReasoningBank
- **Consumer_Intent_AI:** a re-implementation of a published method that predicts purchase intent from LLM-generated synthetic consumers. With the paper's configuration the reported agreement did not reproduce, and the repository documents why. MIT licence. https://github.com/budprat/Consumer_Intent_AI

## 4. EU Project openEO at EURAC Research, Italy (2018 – 2021)

openEO defines one open API so that the same Earth-observation analysis can run on different cloud back ends. I led back-end API development.

- **openEO WCPS driver, my 153 commits:** https://github.com/Open-EO/openeo-wcps-driver/commits?author=prateek.budhwar@eurac.edu
- **openEO Spring driver, my 100 commits:** https://github.com/Open-EO/openeo-spring-driver/commits?author=prateek.budhwar@eurac.edu
- **Credits:** the openEO consortium (EU Horizon 2020) and EURAC Research, Institute for Earth Observation. The commit histories show my part.

## 5. German Aerospace Center DLR, Munich (2021 – 2023)

As an Earth Observation Software Research Engineer, I engineered an openEO Python API that cut processing time by 40% across more than 15 TB of Sentinel-2 data, and I designed distributed computing for the Terrabyte high-performance data analytics platform.

## 6. Conference co-authorships

Co-authored conference talks and posters. I did not present them, and they are not peer-reviewed papers.

1. Jacob, A., et al., incl. Budhwar, P. "openEO: An API for Standardised Access to Big Earth Observation Data in a Landscape of a Growing Number of EO Cloud Providers." ESA Living Planet Symposium, Milan, May 2019.
2. Zellner, P., Jacob, A., Budhwar, P., et al. "The openEO R-client: a tool to analyze big Earth observation data in R." SFScon, Bolzano, November 2020.
3. Jacob, A., Vicente-Guijalba, F., Claus, M., et al., incl. Budhwar, P. "SAR2CUBE: A Data Cube Concept for Providing Both Interferometric and Intensity Based Products through an Open Source Framework." ESA EO Φ-Week, September 2020.

## Contact

GitHub: https://github.com/budprat

LinkedIn: https://www.linkedin.com/in/prateek-b-212a92314
