# 📡 Radar Tech: robótica, espacio, informática e IA

**ES** · Un radar diario y **verificable** de lo que se publica en robótica, espacio, informática e inteligencia artificial: artículos de investigación (arXiv, Hugging Face Papers), fuentes oficiales (NASA, ESA, Google DeepMind) y medios especializados (IEEE Spectrum, The Robot Report, Quanta). Además, una **edición editorial** con análisis crítico.

**EN** · A daily, **verifiable** radar of new work in robotics, space, computing and AI: research papers, official sources and specialised media, plus an **editorial issue** with critical analysis.

[![Radar diario](https://github.com/GuillermoRomoS/radar-tech/actions/workflows/radar.yml/badge.svg)](https://github.com/GuillermoRomoS/radar-tech/actions/workflows/radar.yml)
· 🌐 **[Web con buscador · Searchable site](https://guillermoromos.github.io/radar-tech/)** · 📰 [Ediciones editoriales · Editorials](editorial/) · 🗂️ [Archivo diario · Daily archive](digests/) · 🔔 [RSS](feed.xml)

## Principios · Principles

| | ES | EN |
|---|---|---|
| 🔗 | Cada elemento enlaza a su fuente original. | Every item links to its original source. |
| 🧾 | Los extractos del digest son **literales**: no se generan con IA. | Digest excerpts are **verbatim**, not AI-generated. |
| 🔍 | Las ediciones editoriales separan **hechos** de **análisis** y señalan las discrepancias entre fuentes. | Editorials separate **facts** from **analysis** and flag source discrepancies. |
| 🟢🟡 | Se distingue entre fuente primaria y medio especializado. | Primary vs. secondary sources are labelled. |
| 🛠️ | Solo Python estándar y GitHub Actions: coste 0 €. | Standard-library Python + GitHub Actions: zero cost. |

## Hoy en el radar · Today on the radar

<!-- RADAR:START -->

**Última edición · Latest issue: [2026-12-19](digests/2026/2026-12-19.md)** — 17 elementos/items

**🤖 Robótica · Robotics**
- [Boston Dynamics targets 2x speed improvement after Atlas pilot](https://www.therobotreport.com/boston-dynamics-targets-2x-speed-improvement-after-atlas-pilot/) — *The Robot Report*
- [CreateMe wants to use robots to change how we make clothes, starting with T-shirts](https://www.therobotreport.com/createme-wants-to-use-robots-to-change-how-we-make-clothes-starting-with-t-shirts/) — *The Robot Report*
- [Intel’s VP of robotics on how physical AI can move from demos to deployments](https://www.therobotreport.com/intel-on-physical-ai-interview-with-nagesh-puppala/) — *The Robot Report*

**🚀 Espacio · Space**
- [APOD: 2026 December 19 – Pinhole Panorama Solargraph](https://science.nasa.gov/image-article/apod-2026-december-19-pinhole-panorama-solargraph/) — *NASA · News Releases*
- [Tilt-Wing Test Rig Test 1 (TWTR1) Performance Data](https://www.nasa.gov/directorates/armd/aavp/armd-aavp-rvlt/tilt-wing-test-rig-test-1-twtr1-performance-data/) — *NASA · News Releases*
- [Space Technology Early Stage Innovations Smallsat Technology Partnerships Released](https://www.nasa.gov/directorates/stmd/small-spacecraft-technology-program/early-stage-innovations-smallsat-technology-partnerships/) — *NASA · News Releases*

**🧠 Inteligencia artificial · Artificial intelligence**
- [ARC-AGI-3D: Benchmarking Task Execution from Abstract Goals in Simulated 3D Environments](https://arxiv.org/abs/2612.28817) — *Hugging Face Daily Papers*
- [AutoCV-Bench: Can Frontier Models Autonomously Solve Computer Vision Problems?](https://arxiv.org/abs/2612.29408) — *Hugging Face Daily Papers*
- [FEAL: The First Exam for Agentic Laboratories](https://arxiv.org/abs/2612.25628) — *Hugging Face Daily Papers*

**Archivo reciente · Recent archive:** [2026-12-19](digests/2026/2026-12-19.md) · [2026-12-18](digests/2026/2026-12-18.md) · [2026-12-17](digests/2026/2026-12-17.md) · [2026-12-16](digests/2026/2026-12-16.md) · [2026-12-14](digests/2026/2026-12-14.md) · [2026-12-13](digests/2026/2026-12-13.md) · [2026-12-12](digests/2026/2026-12-12.md) · [2026-12-11](digests/2026/2026-12-11.md) · [2026-12-10](digests/2026/2026-12-10.md) · [2026-12-09](digests/2026/2026-12-09.md)

<!-- RADAR:END -->

## Cómo funciona · How it works

```
sources.json ──► radar.py ──► digests/AAAA/AAAA-MM-DD.md
 (12 feeds)      │  ├─ RSS 2.0 / Atom / API Hugging Face
                 │  ├─ ventana de 48 h + deduplicación (data/seen.json)
                 │  ├─ arXiv: solo envíos nuevos (announce_type = new)
                 │  └─ README.md (este bloque) + feed.xml + data/latest.json
digests/ + editorial/ ──► build_site.py ──► site/index.html (GitHub Pages, buscador)
GitHub Actions (cron diario 05:17 UTC) ──► commit automático + despliegue de la web
```

```bash
python radar.py --dry-run          # previsualizar sin escribir · preview only
python radar.py                    # generar la edición de hoy · build today's issue
python build_site.py               # web estática en site/ · static site in site/
python -m unittest discover -s tests   # tests
```

Para añadir una fuente basta con editar [`sources.json`](sources.json): nombre, URL, tipo (`rss`/`atom`/`hf_daily`), categoría (`robotica`/`espacio`/`informatica`/`ia`), naturaleza (`research`/`news`/`official`) y límite diario.

## Fuentes · Sources

| Área | Fuentes |
|---|---|
| 🤖 Robótica | arXiv cs.RO · IEEE Spectrum Robotics · The Robot Report |
| 🚀 Espacio | NASA · ESA · IEEE Spectrum Aerospace · arXiv astro-ph.IM |
| 💻 Informática | IEEE Spectrum Computing · Quanta Magazine CS |
| 🧠 IA | Hugging Face Daily Papers · Google DeepMind · IEEE Spectrum AI |

## Licencia · License

Código bajo MIT ([LICENSE](LICENSE)). Los textos editoriales propios se publican bajo CC BY 4.0. Los títulos y extractos citados pertenecen a sus autores y fuentes, y aquí solo se citan y enlazan.

Autor · Author: **Guillermo Romo Sánchez**, estudiante de Robótica e IA (UCJC). ¿Has visto un error? [Abre un issue](../../issues).
